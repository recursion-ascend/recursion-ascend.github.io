> **Abstract**　When GPU B sees a ready flag, can it safely read the data GPU A just wrote? We examine NVSHMEM synchronization primitives and GPUDirect RDMA through three questions. Which operations must occur in order? What does the API require for completion? Which observers can see the update?

## 1. Introduction

Large-scale AI training and high-performance computing increasingly rely on GPUs to initiate communication directly. In a traditional CPU-driven system, the CPU starts transfers, manages their progress, and coordinates completion while the GPU computes.

That division of labor is changing. A GPU kernel can now issue remote memory operations through a communication library, exchange data with other GPUs over an RDMA network, and overlap transfers with computation. To reason about what a kernel can read, we need to account for the interactions among direct memory access (DMA) by the network interface controller (NIC), GPU memory and caches, and the CUDA execution model.

Consider a remote write between two GPUs. GPU A runs the following pseudocode.

```cpp
put(remote_data, local_data, size);
signal(remote_flag, 1);
```

GPU B runs the corresponding consumer code.

```cpp
wait(remote_flag, 1);
consume(remote_data);
```

GPU A intends to write the payload before updating the flag. GPU B waits for the flag and then reads the payload. This short exchange raises three distinct questions.

- **Ordering.** What guarantees that the payload write precedes the flag update?
- **Completion.** Which condition must the remote write satisfy before it counts as complete?
- **Visibility.** Once GPU B observes the flag, is it guaranteed to read the value GPU A just wrote?

These questions give us three dimensions of GPU communication semantics. We will develop a formal model for reasoning about them, then apply it to NVSHMEM, the CUDA memory model, and GPUDirect RDMA.

> **Key point**　Ordering, completion, and visibility describe distinct properties. A particular protocol can link them, but treating them as three successive stages of a transfer obscures which guarantees the protocol actually provides.

### 1.1 The architecture of GPU communication

Start by identifying the agents involved and the paths they use to access memory.

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig1.svg"><img src="posts/gpu-memory-semantics/fig1.svg" alt="GPU Communication Architecture"></a>

**Figure 1. GPU Communication Architecture**

A GPU kernel can issue a communication operation, a communication engine can carry out the transfer, and a NIC can access remote GPU memory over RDMA. The communication engine in Figure 1 represents a logical role. Implementations can divide that work among hardware and software components in different ways.

The challenge is to coordinate these agents so that a GPU reading memory sees the intended result of the transfer.

---

## 2. Ordering between communication operations

### 2.1 Why issue order is insufficient

GPU communication is highly asynchronous. Operations issued by the same GPU may travel through different queues, network paths, and hardware units. A remote observer may therefore see updates in a different order from the one in which the program issued them.

Consider two remote writes.

$$
W_1=\operatorname{put}(R_1,v_1)
$$

$$
W_2=\operatorname{put}(R_2,v_2)
$$

GPU A issues them in program order.

$$
\operatorname{Issue}(W_1)<\operatorname{Issue}(W_2)
$$

This tells us only that GPU A issued $W_1$ before $W_2$. It does not by itself establish completion order,

$$
\operatorname{Complete}(W_1)<\operatorname{Complete}(W_2)
$$

or the order in which the updates become visible to a particular observer.

$$
\operatorname{Visible}(W_1)<\operatorname{Visible}(W_2)
$$

If the transfers progress concurrently, $W_2$ may reach the destination first. That can be perfectly acceptable for independent writes. When one write depends on the other, the program needs an explicit ordering guarantee.

### 2.2 A formal definition of ordering

Let the set of operations be

$$
\mathcal{O}=\{O_1,O_2,\ldots,O_n\}
$$

and define a relation on that set.

$$
\preceq_O\subseteq\mathcal{O}\times\mathcal{O}
$$

We write $O_i\preceq_O O_j$ when the system guarantees that $O_i$ occurs no later than $O_j$ under the specified ordering semantics. We model this relation as a partial order with three properties.

**Reflexivity**

$$
O_i\preceq_O O_i
$$

**Antisymmetry**

$$
O_i\preceq_O O_j
\land
O_j\preceq_O O_i
\Rightarrow O_i=O_j
$$

**Transitivity**

$$
O_i\preceq_O O_j
\land
O_j\preceq_O O_k
\Rightarrow O_i\preceq_O O_k
$$

A partial order lets us express dependencies without imposing a single global order on all operations. For example, $W_1\prec_O W_2$ and $W_3\parallel W_1$ can both hold. The symbol $\parallel$ means that the relation specifies no order between the two operations. The system can preserve the required dependency while allowing unrelated work to proceed concurrently.

### 2.3 The happens-before relation

To reason about events across threads and GPUs, we introduce a happens-before relation

$$
\mathrm{HB}\subseteq\mathcal{E}\times\mathcal{E}
$$

where $\mathcal{E}$ is the set of events in the system. Writing $e_i\mathrel{\mathrm{HB}}e_j$ means that $e_i$ logically precedes $e_j$.

Program order alone does not establish a remote ordering guarantee for every asynchronous operation. The memory model or communication API must specify how the order extends across agents.

**An ordering guarantee must identify the operations it orders, the agents that can observe that order, and the scope over which it applies.**

### 2.4 Program order and remote observation

Figure 2 traces two writes from issue to application at the destination.

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig2.svg"><img src="posts/gpu-memory-semantics/fig2.svg" alt="Program Order vs. Remote Observation Order"></a>

**Figure 2. Program Order vs. Remote Observation Order**

Read the diagram from top to bottom. Arrow lengths do not represent elapsed time. GPU A issues $W_1$ and then $W_2$, but the communication engine and network can advance both transfers concurrently. Without an applicable ordering guarantee, the destination may apply the second write first.

We must therefore distinguish three statements.

$$
\operatorname{Issue}(W_1)<\operatorname{Issue}(W_2)
$$

$$
\operatorname{Complete}(W_1)<\operatorname{Complete}(W_2)
$$

$$
\operatorname{Visible}(W_1)<\operatorname{Visible}(W_2)
$$

They describe different events and are not equivalent.

---

## 3. Completion of a communication operation

### 3.1 From issue to completion

When a GPU issues an asynchronous remote write $W=\operatorname{put}(R,v)$, the API may return as soon as the communication engine accepts the request. At that point $\operatorname{Issued}(W)=\mathrm{true}$, while $\operatorname{Completed}(W)$ may still be false.

The request could be waiting in a queue, or its data could still be moving through a NIC, PCIe link, or another interconnect. The return from the call tells us only what the API promises at that point.

### 3.2 Local and remote completion

A remote write has at least two relevant completion conditions.

**Local completion** means that the operation has met its requirements at the issuing agent. For example, the transfer may no longer need the source buffer, allowing the caller to reuse it under the API’s rules.

**Remote completion** means that the operation has met its requirements at the destination. For a remote write, this often involves delivery to the target memory. The precise guarantee depends on the API.

Let $\mathrm{LC}$ and $\mathrm{RC}$ denote local and remote completion, respectively.

$$
\mathrm{LC}(W)\not\Rightarrow\mathrm{RC}(W)
$$

The caller may be free to reuse the source buffer while the operation is still pending at the destination. Conversely, a remote completion notification alone does not establish that every local resource is reusable. The API determines the lifetime of each resource.

### 3.3 Operation completion

To compare APIs, let $\mathrm{OC}(W)$ mean that operation $W$ has met all the completion conditions its API specifies. Those conditions vary by operation.

- A **put** may require delivery to the remote destination.
- A **get** may require the retrieved data to be present in the local destination buffer.
- An **atomic operation** may require the update to have taken effect at the specified scope.

Operation completion is a predicate defined by the operation and the API. Modeling it as a separate hardware stage would imply a fixed relationship to local and remote completion that need not exist.

$$
\mathrm{OC}(W)=\Phi_W(\mathrm{LC}(W),\mathrm{RC}(W),D(W))
$$

The terms have the following meanings.

- $\mathrm{LC}(W)$ denotes local completion.
- $\mathrm{RC}(W)$ denotes remote completion.
- $D(W)$ captures any operation-specific conditions.
- $\Phi_W$ specifies how the API combines those conditions.

### 3.4 The scope of completion

A completion statement also needs a scope. In this model we can distinguish $C_{\mathrm{thread}}$, $C_{\mathrm{device}}$, $C_{\mathrm{communication}}$, and $C_{\mathrm{remote}}$. These are analytical categories. Individual APIs need not expose all four as standard completion levels.

For example, a thread may know it submitted a request while other communication on the GPU remains outstanding. Similarly, a local communication engine can report completion without establishing that every remote observer can read the latest data.

> **Key point**　Specify the operation, the completion condition, and the scope whenever you say that an operation has completed.

### 3.5 How completion can unfold

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig3.svg"><img src="posts/gpu-memory-semantics/fig3.svg" alt="Local Completion and Remote Completion"></a>

**Figure 3. Local Completion and Remote Completion**

For an asynchronous transfer, the source buffer may become reusable before the destination meets its completion condition. Figure 3 illustrates one possible execution. The branching structure distinguishes two conditions without prescribing a hardware schedule for every API.

---

## 4. Visibility of memory updates

### 4.1 What can a running kernel read?

Consider a remote write.

$$
W=\operatorname{put}(R,v)
$$

Suppose the NIC has completed a DMA write to GPU memory. Can a kernel already running on the GPU now read the new value? The DMA completion alone does not settle the question.

Several agents can reach the same memory through different paths.

- A GPU kernel accesses device memory through loads and stores.
- A NIC can reach it through PCIe DMA.
- A CPU can manage it through the CUDA Runtime or Driver API.

Each path can have its own ordering and visibility rules. When the NIC and GPU access the same region concurrently, we need to know which consistency guarantees apply to each observer.

### 4.2 A formal definition of visibility

Let $W(R,v)$ denote a write of value $v$ to region $R$. Let the set of observers be $\mathcal{Q}=\{\mathrm{GPU},\mathrm{CPU},\mathrm{NIC},\ldots\}$.

> **Definition**　For any $Q\in\mathcal{Q}$, $V(W,Q)$ means that the effect of write $W$ is visible to observer $Q$ under the applicable memory model.

One GPU may see an update before another does. Likewise, knowing that the NIC can see an update is insufficient to conclude that the GPU can see it.

$$
\begin{aligned}
V(W,\mathrm{GPU}_0)&\not\Rightarrow V(W,\mathrm{GPU}_1)\\
V(W,\mathrm{NIC})&\not\Rightarrow V(W,\mathrm{GPU})
\end{aligned}
$$

A visibility claim should answer three questions.

- Which agent observes the data?
- Which access path does it use?
- What synchronization must take place first?

### 4.3 Visibility and cache coherence

In a cache-coherent CPU system, coherence provides a baseline for reasoning about how cores observe shared memory. Carrying those assumptions over to GPUs and NICs can lead to incorrect conclusions.

GPUDirect RDMA allows a NIC to access GPU memory directly. That capability alone does not make NIC DMA a participant in every coherence and ordering mechanism inside the GPU.

NVIDIA’s GPUDirect RDMA guide discusses how third-party DMA interacts with the GPU’s relaxed memory model. Even when PCIe transactions have completed, a concurrently executing kernel may still fail to observe the intended updates. The hardware, driver, and synchronization API all matter.

### 4.4 Visibility and synchronization

A common way to establish visibility is to order a read after a write through synchronization.

$$
W\rightarrow \operatorname{Sync}\rightarrow \operatorname{Read}
$$

Here $\operatorname{Sync}$ represents whatever synchronization the access path requires. It need not correspond to a single cache flush. Depending on the API, it may involve stream synchronization, a kernel launch, a memory fence, a communication-library primitive, or a combination of these mechanisms.

The relevant question is whether the memory model allows the intended observer to read the updated value correctly. Knowing that the bytes reached physical memory answers only part of that question.

### 4.5 Visibility across observers

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig4.svg"><img src="posts/gpu-memory-semantics/fig4.svg" alt="Observer-Dependent Memory Visibility"></a>

**Figure 4. Observer-Dependent Memory Visibility**

GPUs, CPUs, and NICs access GPU memory through different paths, with different synchronization requirements. We retain the observer explicitly in the predicate

$$
V(W,Q)
$$

where $Q$ identifies the agent making the observation.

---

## 5. A unified semantic model

We can now describe ordering, completion, and visibility within a single model.

### 5.1 Events associated with an operation

For a communication operation $O$, define the event set

$$
E(O)=\{I_O,T_O,A_O,C_O,V_O\}
$$

with the following interpretation.

| Symbol | Meaning |
|---|---|
| $I_O$ | Issue. The initiating agent submits the operation. |
| $T_O$ | Transfer. The communication system moves the data. |
| $A_O$ | Apply. The update takes effect at the target. |
| $C_O$ | Completion. The operation meets its specified completion condition. |
| $V_O$ | Visibility. The specified observer can see the update. |

These events are logical abstractions. Multiple DMA operations can progress concurrently, and phases of a single operation can overlap. The model captures the constraints an implementation must satisfy without assuming a particular hardware pipeline.

### 5.2 Three semantic properties

First, the ordering relation

$$
\mathcal{R}_O\subseteq E\times E
$$

specifies which events must precede others. Second, $C(O,s)$ means that operation $O$ has completed at scope $s$. Third, $V(W,Q)$ means that observer $Q$ can see the effect of write $W$.

Together these properties describe a communication operation.

$$
M(O)=
\left(
\mathcal{R}_O,
C(O,s),
V(O,Q)
\right)
$$

Each component tells us something different about the same operation or its relationship to other operations. The order of the components in the tuple carries no temporal meaning.

### 5.3 What can we infer from each guarantee?

Can we derive any one of these properties from another? In general, we cannot. Consider three possible inferences.

**Does ordering imply completion?**

$$
\mathrm{Ordering}\not\Rightarrow \mathrm{Completion}
$$

Two operations may be subject to a strict ordering constraint while both remain in flight.

**Does completion imply visibility?**

$$
\mathrm{Completion}\not\Rightarrow \mathrm{Visibility}
$$

An operation can satisfy a completion condition without making its effects visible to every observer. An API may, however, define remote completion to include visibility to a particular observer. In that case the inference holds within the scope of that API’s guarantee.

**Does visibility imply ordering?**

$$
\mathrm{Visibility}\not\Rightarrow \mathrm{Ordering}
$$

Observing one update tells us nothing by itself about the required order between other independent operations.

The distinction underlying the model is therefore

$$
\boxed{
\mathrm{Ordering}\neq \mathrm{Completion}\neq \mathrm{Visibility}
}
$$

### 5.4 A unified view

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig5.svg"><img src="posts/gpu-memory-semantics/fig5.svg" alt="Unified GPU Communication Memory Semantics"></a>

**Figure 5. Unified GPU Communication Memory Semantics**

The three vertices represent distinct but related properties. A single API call may provide guarantees along several dimensions. To reason about correctness, we still need to identify each guarantee separately.

---

## 6. Synchronization primitives and their guarantees

The model gives us a way to examine synchronization primitives. First identify the abstract property a protocol needs. Then check which guarantees the API actually provides. A familiar primitive name alone cannot settle that question.

### 6.1 Fence and ordering

A fence typically constrains the order of memory operations. Abstractly, we can express the intended relationship as

$$
\operatorname{Fence}(W_1,W_2)
\Rightarrow
W_1\prec_O W_2
$$

Whether a fence also waits for completion or establishes remote visibility depends on the API. For example, an NVSHMEM fence orders certain point-to-point operations within a specified scope. Substituting a fence for quiet can change the guarantees a program relies on.

### 6.2 Quiet, completion, and ordering

In NVSHMEM, quiet completes the applicable outstanding operations previously issued by the calling processing element (PE). Compared with fence, quiet provides stronger guarantees, covering completion as well as a broader set of ordering requirements.

This is an example of a single primitive providing several semantic guarantees. Other systems may define operations called quiet or drain differently.

### 6.3 Synchronization through signal and wait

Return to the producer and consumer from the introduction. The producer issues $W_1,W_2,\ldots,W_n$ and then executes $\operatorname{Signal}(F)$. The consumer executes $\operatorname{Wait}(F)$ before $\operatorname{Read}(R)$.

For each write that the producer publishes, a correct release–acquire protocol should establish the following chain.

$$
W_i
\ \mathrm{HB}
\operatorname{Signal}
\ \mathrm{HB}
\operatorname{Wait}
\ \mathrm{HB}
\operatorname{Read}
$$

The release publishes the producer’s preceding operations. Once the consumer observes the publication, the acquire constrains its subsequent reads. Together they allow the producer’s writes to reach the consumer through the synchronization relationship.

Whether signal and wait provide the full release–acquire guarantees depends on their specification. For example, NVSHMEM’s put-with-signal defines how the payload write is ordered relative to the signal update. The corresponding signal wait specifies when it can return. These guarantees belong to that API and cannot automatically be assumed for other communication systems.

### 6.4 How the primitives interact

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig6.svg"><img src="posts/gpu-memory-semantics/fig6.svg" alt="Synchronization Primitives and Producer-Consumer Ordering"></a>

**Figure 6. Synchronization Primitives and Producer-Consumer Ordering**

The API determines which operations quiet waits for and whether the consumer needs an additional acquire after wait returns.

In this example, fence constrains operation order, quiet addresses completion, and the signal–wait pair coordinates the producer and consumer. Each step has a different role in the protocol.

---

## 7. GPU-initiated communication

The agent that initiates the transfer changes the synchronization problem. A traditional CPU-driven path might look like this.

<div class="flow-steps"><span>CPU</span><span>Communication API</span><span>NIC</span><span>Remote GPU</span></div>

In a GPU-initiated design, the GPU can submit and manage communication operations directly.

<div class="flow-steps"><span>GPU</span><span>Communication Engine</span><span>Network</span><span>Remote GPU</span></div>

Reducing CPU involvement makes the interaction between the GPU memory model and the communication API more important.

### 7.1 What changes when the GPU initiates a transfer?

When the CPU issues a transfer, it can use driver and runtime APIs to manage that work. When the GPU issues the transfer itself, the design must answer four questions.

- How does the operation order with respect to ordinary GPU loads and stores?
- When can the issuing GPU consider the operation complete?
- When can the remote GPU safely read the transferred data?
- How do the communication engine and the kernel synchronize?

The transport protocol alone cannot answer these questions. Correctness depends on how the GPU execution model, the communication API, and the memory model fit together.

### 7.2 An abstract execution model

One possible execution path on the issuing GPU is

<div class="flow-steps"><span>GPU Thread</span><span>Issue</span><span>Communication Engine</span><span>Remote Apply</span><span>Completion</span></div>

Meanwhile, the remote GPU follows its own path.

<div class="flow-steps"><span>Wait</span><span>Read</span><span>Compute</span></div>

The protocol must connect these paths through synchronization across devices. Moving initiation onto the GPU changes which agents need to coordinate and how they establish memory dependencies.

---

## 8. RDMA and GPU memory visibility

GPUDirect RDMA lets third-party PCIe devices such as NICs access GPU memory directly. This can eliminate staging through host memory and reduce copying. A NIC using DMA and a GPU kernel using ordinary loads and stores can still have different consistency guarantees.

### 8.1 Independent access paths

Consider a NIC writing a buffer through DMA.

$$
\mathrm{NIC}\xrightarrow{\mathrm{DMA}}\mathrm{GPU}\ \mathrm{Memory}
$$

At the same time, a kernel may be reading the same buffer.

$$
\mathrm{GPU}\ \mathrm{Kernel}\xrightarrow{\mathrm{Load}}\mathrm{GPU}\ \mathrm{Memory}
$$

Both paths lead to the same memory, but the NIC’s completion notification describes only the write side of the exchange. A kernel reading the buffer while the NIC updates it can see stale values, a partial update, or writes in an unexpected order.

How can we ensure that the kernel reads the complete payload? In the host-coordinated example in [NVIDIA’s GPUDirect RDMA guide](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html#synchronization-and-memory-ordering), the CPU first establishes that the NIC’s writes have reached the GPU’s mapped memory. It then submits the kernel that will consume the data. This gives the program a point at which CUDA can order the dependent work after the writes. A kernel already reading the buffer has no such boundary.

### 8.2 The role of CUDA synchronization

CUDA uses a weakly ordered memory model. Programs need appropriate synchronization to constrain memory accesses across GPU threads and between the CPU and GPU. A simple dependency looks like this.

<div class="flow-steps"><span>GPU Write</span><span>Memory Synchronization</span><span>GPU Read</span></div>

With GPUDirect RDMA, the program must also coordinate NIC DMA with CUDA. The ordering established by the relevant CUDA work submission or synchronization call is what connects the device performing the write with the work that consumes it.

### 8.3 Two distinct guarantees

$$
\begin{aligned}&\text{NIC DMA completion}\\&\quad\neq\text{GPU memory visibility}\end{aligned}
$$

A DMA completion by itself generally does not establish that a running kernel can observe the update. A particular platform or synchronization API may supply the missing guarantee, provided the program satisfies its conditions.

To analyze a GPUDirect RDMA path, separate the questions by system layer.

- When does the NIC consider the DMA complete?
- When does the CUDA execution model allow the kernel to observe the update?
- What role does CPU-initiated CUDA synchronization play in establishing that order?

### 8.4 Memory access paths in GPUDirect RDMA

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig7.svg"><img src="posts/gpu-memory-semantics/fig7.svg" alt="GPUDirect RDMA and GPU Memory Visibility"></a>

**Figure 7. GPUDirect RDMA and GPU Memory Visibility**

Figure 7 shows where the NIC and the kernel reach the same memory through separate execution paths. Even with direct access, the program must follow the CUDA and GPUDirect RDMA synchronization rules to establish the order required by the reader.

---

## 9. Conclusion

GPU-initiated communication and RDMA bring communication and computation closer together. A CPU, GPU, NIC, and communication engine can all interact with the same memory through different paths. Knowing that the sender transmitted the bytes leaves an important part of the correctness argument open.

**Ordering** specifies which operations must precede others.

**Completion** identifies the condition an operation must satisfy at a given scope.

**Visibility** identifies when a particular observer can correctly read an update.

We can summarize the model as

$$
\boxed{\mathcal M=(\mathcal R_O,C,V)}
$$

where $\mathcal R_O$ is the ordering relation, $C$ is the completion predicate, and $V$ is the visibility predicate.

This framework lets us compare communication APIs and reason about consistency in GPU-initiated communication and GPUDirect RDMA. Alongside bandwidth and latency, a system designer needs to ask which operations the system orders, what a completion notification certifies, and when a remote GPU can safely consume the data.

For the flag in our opening example, the answer depends on whether the protocol connects the payload write to the consumer’s read through the required ordering and visibility guarantees.

**Performance determines how quickly data arrives. Memory semantics determine when a program can safely use it.**

---

## References

1. NVIDIA, *CUDA C++ Programming Guide*, CUDA Memory Model and Memory Fence Functions.
2. NVIDIA, *NVSHMEM Programming Guide*, Fence, Quiet, Signal and Wait Operations.
3. NVIDIA, *GPUDirect RDMA Documentation*, Synchronization and Memory Ordering.
4. ISO/IEC 14882, *Programming Languages — C++*, Memory Model and Synchronization.
5. OpenSHMEM Specification, *OpenSHMEM Application Programming Interface*.

<!-- lang:zh -->

> **摘要**　GPU B 读到就绪标志时，能否安全读取 GPU A 刚写入的数据？本文从这一问题出发，用操作间的顺序、API 规定的完成条件和特定观察者的可见性三个维度，分析 NVSHMEM 同步原语和 GPUDirect RDMA 的内存访问路径。

## 1. Introduction

随着 GPU 在大规模 AI 训练和 HPC 中的应用不断深入，GPU 之间的数据交换正在从传统的 CPU 主导式通信逐渐转向 GPU-Initiated Communication。

在传统通信模型中，CPU 通常负责发起通信、管理数据传输以及协调通信完成。GPU 主要承担计算任务，通信与计算之间存在相对明确的职责划分。

然而，在现代 GPU 通信系统中，这种边界正在发生变化。

GPU 可以通过通信库直接发起远端内存访问，通过 RDMA 网络与其他 GPU 交换数据，也可以利用通信引擎实现通信与计算的重叠。

与此同时，NIC DMA、GPU Memory、CUDA Execution Model 和 GPU Cache Hierarchy 之间的交互，使数据传输与内存访问之间的关系变得更加复杂。

例如，考虑两个 GPU 之间的远端内存写入。

GPU A 执行：

```cpp
put(remote_data, local_data, size);
signal(remote_flag, 1);
```

GPU B 执行：

```cpp
wait(remote_flag, 1);
consume(remote_data);
```

从程序逻辑来看，GPU A 希望先完成数据写入，再更新同步标志。GPU B 观察到标志更新之后，开始读取远端数据。

这个过程看起来非常简单，但实际上涉及三个不同的问题。

首先，数据写入和标志更新之间是否存在明确的先后关系？

其次，远端写操作在什么条件下才算真正完成？

最后，当 GPU B 观察到同步标志时，是否一定能够读取到 GPU A 写入的最新数据？

这三个问题分别对应：

- Ordering：操作之间的顺序约束。
- Completion：操作达到规定完成条件的状态。
- Visibility：操作产生的数据更新对观察主体的可见性。

它们构成了 GPU 通信系统内存语义的三个基础维度。

本文尝试建立一个统一的形式化模型，解释三种语义的定义、相互关系及其在 GPU-Initiated Communication 中的作用，并结合 NVSHMEM、CUDA Memory Model 和 GPUDirect RDMA 讨论具体实现。

> **要点**　Ordering、Completion 和 Visibility 是三个相互独立但存在约束关系的语义维度。它们不能被简单地理解为通信过程中的三个连续阶段，也不能相互替代。

### 1.1 GPU 通信系统的整体架构

首先，从系统架构角度理解 GPU 通信涉及的不同执行主体。

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig1.svg"><img src="posts/gpu-memory-semantics/fig1.svg" alt="GPU Communication Architecture"></a>

**Figure 1. GPU Communication Architecture**

GPU 通信涉及多个独立执行主体和内存访问路径。GPU Kernel 可以发起通信操作，通信引擎负责执行数据传输，而 NIC 通过 RDMA 访问远端 GPU Memory。

需要注意，图中 Communication Engine 是一个逻辑抽象，不代表所有 GPU 通信系统都具有完全相同的硬件模块划分。

数据传输与 GPU 内存访问之间需要明确的同步和可见性保证。

---

## 2. Ordering：通信操作之间的顺序关系

### 2.1 为什么需要 Ordering？

GPU 通信系统通常具有高度异步的执行特征。

当 GPU 发起多个通信操作时，这些操作可能经过不同的通信队列、网络路径和硬件执行单元。

因此，程序中的发起顺序并不必然等于远端观察到的顺序。

考虑两个远端写操作：

$$
W_1=\operatorname{put}(R_1,v_1)
$$

$$
W_2=\operatorname{put}(R_2,v_2)
$$

GPU A 按照程序顺序执行：

$$
\operatorname{Issue}(W_1)<\operatorname{Issue}(W_2)
$$

这只说明 $W_1$ 比 $W_2$ 更早被发起。

但它并不自动保证：

$$
\operatorname{Complete}(W_1)<\operatorname{Complete}(W_2)
$$

也不自动保证：

$$
\operatorname{Visible}(W_1)<\operatorname{Visible}(W_2)
$$

如果底层通信系统允许操作并发执行，那么 $W_2$ 完全可能先于 $W_1$ 到达远端。

对于没有数据依赖的独立通信操作，这种行为通常是允许的。

但是，如果 $W_1$ 和 $W_2$ 存在逻辑依赖，就必须建立明确的顺序约束。

### 2.2 Ordering 的形式化定义

定义系统中的操作集合：

$$
\mathcal{O}=\{O_1,O_2,\ldots,O_n\}
$$

定义一个关系：

$$
\preceq_O\subseteq\mathcal{O}\times\mathcal{O}
$$

关系 $O_i\preceq_O O_j$ 表示系统保证 $O_i$ 在规定的顺序语义下不晚于 $O_j$。

该关系满足偏序关系的基本性质。

自反性：

$$
O_i\preceq_O O_i
$$

反对称性：

$$
O_i\preceq_O O_j
\land
O_j\preceq_O O_i
\Rightarrow O_i=O_j
$$

传递性：

$$
O_i\preceq_O O_j
\land
O_j\preceq_O O_k
\Rightarrow O_i\preceq_O O_k
$$

采用偏序而不是全序，是因为 GPU 通信系统不需要对所有操作建立统一的全局顺序。

例如，$W_1\prec_O W_2$ 与 $W_3\parallel W_1$ 可以同时成立。符号 $\parallel$ 表示两个操作之间没有规定的先后关系。

这意味着系统可以在保证必要顺序的同时，保留其他通信操作的并发执行能力。

### 2.3 Happens-Before 关系

为了描述跨线程、跨 GPU 的操作顺序，可以进一步引入 Happens-Before 关系。

定义：

$$
\mathrm{HB}\subseteq\mathcal{E}\times\mathcal{E}
$$

其中 $\mathcal{E}$ 表示系统中的事件集合。

若 $e_i\mathrel{\mathrm{HB}}e_j$，则事件 $e_i$ 在逻辑上先于事件 $e_j$。

但需要注意：

程序顺序并不自动意味着所有异步通信操作都具有远端顺序保证。

必须由具体的内存模型或通信 API 定义这种关系。

因此，Ordering 的本质是：

**定义哪些操作之间必须存在可观察的先后关系，以及这种关系适用于什么执行主体和通信范围。**

### 2.4 程序顺序与远端执行顺序

下面通过一个时序图说明这一问题。

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig2.svg"><img src="posts/gpu-memory-semantics/fig2.svg" alt="Program Order vs. Remote Observation Order"></a>

**Figure 2. Program Order vs. Remote Observation Order**

两次传输可以并发推进。图中从上到下表示事件顺序，箭头长度不表示耗时。

GPU A 按照程序顺序发起 $W_1$ 和 $W_2$，但通信引擎和网络可能并发处理两个操作。

如果 API 没有提供相应的 Ordering 保证，远端观察到的更新顺序可能与程序发起顺序不同。

因此，需要严格区分：

$$
\operatorname{Issue}(W_1)<\operatorname{Issue}(W_2)
$$

$$
\operatorname{Complete}(W_1)<\operatorname{Complete}(W_2)
$$

$$
\operatorname{Visible}(W_1)<\operatorname{Visible}(W_2)
$$

它们不是等价关系。

---

## 3. Completion：通信操作何时真正完成？

### 3.1 Issue 不等于 Completion

在 GPU 通信系统中，通信操作通常是异步执行的。

GPU 发起远端写操作 $W=\operatorname{put}(R,v)$ 后，API 返回可能仅表示操作已提交到通信引擎。此时 $\operatorname{Issued}(W)=\mathrm{true}$，但 $\operatorname{Completed}(W)$ 未必为真。

操作可能仍然处于传输队列中，也可能正在通过 NIC、PCIe 或其他互联传输数据。

因此，必须明确区分操作发起与操作完成。

### 3.2 Local Completion 与 Remote Completion

对于远端写操作，至少需要区分两个重要概念。

**Local Completion**

表示本地执行主体已经满足该操作的本地完成条件。

例如，通信系统已经不再依赖本地源缓冲区，或者相关本地资源已经可以按照 API 规定安全复用。

**Remote Completion**

表示远端已经满足该操作所定义的远端完成条件。

对于远端写操作，这通常涉及数据已经被交付到远端目标内存，但具体保证必须以 API 的定义为准。

符号 $\mathrm{LC}$ 和 $\mathrm{RC}$ 分别表示本地完成和远端完成。

$$
\mathrm{LC}(W)\not\Rightarrow\mathrm{RC}(W)
$$

本地源缓冲区可以已经安全复用，但远端数据可能尚未达到 API 所定义的完成状态。

反过来，也不能仅凭某个远端完成通知，就推断所有本地资源都可以复用。具体资源生命周期仍然取决于 API 合同。

### 3.3 Operation Completion

为了统一描述不同 API，可以进一步定义 Operation Completion。

用 $\mathrm{OC}(W)$ 表示操作 $W$ 满足 API 规定的全部完成条件。

对于不同操作，这个条件可能不同。

例如：

对于 Put 操作，可能要求远端数据已经完成交付。

对于 Get 操作，可能要求本地目标缓冲区已经包含获取的数据。

对于 Atomic 操作，可能要求原子更新已经按照规定的作用域完成。

因此，Operation Completion 不应被理解为一个独立于 Local Completion 和 Remote Completion 的固定硬件阶段。

它是一个需要结合具体操作类型和 API 语义定义的完成谓词。

可以写为：

$$
\mathrm{OC}(W)=\Phi_W(\mathrm{LC}(W),\mathrm{RC}(W),D(W))
$$

其中：

- $\mathrm{LC}(W)$：Local Completion。
- $\mathrm{RC}(W)$：Remote Completion。
- $D(W)$：该操作特有的完成条件。
- $\Phi_W$：由 API 定义的完成条件组合。

### 3.4 Completion 的作用域

Completion 还需要明确作用域。

例如，一个操作可能在以下层次完成：

$C_{\mathrm{thread}}$、$C_{\mathrm{device}}$、$C_{\mathrm{communication}}$ 和 $C_{\mathrm{remote}}$。

这些符号是分析模型中的抽象作用域，不代表所有 GPU 通信 API 都定义了对应的标准完成级别。

不同作用域意味着不同的完成保证。

例如，GPU 线程观察到某个操作已经提交，不代表整个 GPU 的相关通信操作已经完成。

类似地，本地通信引擎报告操作完成，也不能在没有额外定义的情况下直接推断所有远端观察主体都已经能够读取最新数据。

> **要点**　Completion 必须与操作类型、完成条件以及完成作用域绑定。

### 3.5 Completion 的执行过程

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig3.svg"><img src="posts/gpu-memory-semantics/fig3.svg" alt="Local Completion and Remote Completion"></a>

**Figure 3. Local Completion and Remote Completion**

Local Completion 和 Remote Completion 描述不同的完成条件。

对于异步通信操作，本地源缓冲区可能已经满足安全复用条件，但远端目标内存尚未达到 API 定义的完成状态。

注意：这是一个概念性执行模型，不代表所有通信 API 都采用这一固定的硬件执行顺序。

---

## 4. Visibility：内存更新何时能够被观察？

### 4.1 数据传输完成不等于数据可见

Visibility 是 GPU 通信内存语义中尤其重要的一个维度。

考虑一个远端写操作：

$$
W=\operatorname{put}(R,v)
$$

假设 NIC 已经完成对 GPU 显存的 DMA 写入。

这是否意味着正在运行的 GPU Kernel 一定能够读取到最新值？

不能直接得出这个结论。

原因在于，GPU 通信系统中存在多条不同的内存访问路径。

GPU Kernel 可以通过 GPU Load/Store 访问显存。

NIC 可以通过 PCIe DMA 路径访问 GPU 显存。

CPU 可以通过 CUDA Runtime 或 Driver API 管理 GPU 内存。

这些访问路径可能具有不同的排序和可见性规则。

特别是在 GPU 和 NIC 并发访问同一内存区域时，必须明确不同观察主体之间的数据一致性条件。

### 4.2 Visibility 的形式化定义

用 $W(R,v)$ 表示向内存区域 $R$ 写入值 $v$。设观察主体集合为 $\mathcal{Q}=\{\mathrm{GPU},\mathrm{CPU},\mathrm{NIC},\ldots\}$。

> **定义**　对于任意 $Q\in\mathcal{Q}$，$V(W,Q)$ 表示按照内存模型的规定，观察主体 $Q$ 已能看到写操作 $W$ 的效果。

可见性取决于观察主体。例如，一个 GPU 能够看到更新，并不能保证另一个 GPU 也能看到。同样，NIC 能看到更新，也不能单凭这一点推断 GPU 能看到更新。

$$
\begin{aligned}
V(W,\mathrm{GPU}_0)&\not\Rightarrow V(W,\mathrm{GPU}_1)\\
V(W,\mathrm{NIC})&\not\Rightarrow V(W,\mathrm{GPU})
\end{aligned}
$$

因此，讨论 Visibility 时必须明确三个问题：

- 数据对谁可见？
- 通过什么访问路径可见？
- 需要满足什么同步条件？

### 4.3 Visibility 与 Cache Coherence

在传统 CPU 一致性内存模型中，Cache Coherence 为不同处理器核心观察共享内存提供了一定的基础保证。

但不能直接将 CPU Cache Coherence 的假设套用到 GPU、NIC 和 GPU Memory 之间。

特别是在 GPUDirect RDMA 中，NIC 可以直接访问 GPU 显存，而这种访问路径并不意味着 NIC DMA 自动参与 GPU 内部的所有一致性和排序机制。

NVIDIA 的 GPUDirect RDMA 文档专门讨论了第三方设备 DMA 与 GPU Relaxed Memory Model 之间的交互，并明确指出，仅仅完成 PCIe 事务，并不足以保证并发运行的 GPU Kernel 按预期观察到这些更新。

因此，GPU Memory Visibility 必须结合具体硬件、驱动和同步 API 分析。

### 4.4 Visibility 与 Synchronization

Visibility 通常需要通过明确的同步机制建立。

例如：

$$
W\rightarrow \operatorname{Sync}\rightarrow \operatorname{Read}
$$

其中 Sync 表示建立数据可见性所需的同步操作。

需要注意，Sync 并不一定是一个单独的 Cache Flush 指令。

它可能是 CUDA Stream Synchronization、Kernel Launch、Memory Fence、通信库同步操作，或者多个机制的组合。

具体实现取决于内存访问路径和 API 定义。

因此，Visibility 的核心不是简单地要求数据已经写入物理内存，而是要求观察主体按照内存模型的规则能够正确读取到该更新。

### 4.5 不同观察主体的可见性

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig4.svg"><img src="posts/gpu-memory-semantics/fig4.svg" alt="Observer-Dependent Memory Visibility"></a>

**Figure 4. Observer-Dependent Memory Visibility**

GPU Memory 可以通过不同访问路径被 GPU、CPU 和 NIC 访问。

不同观察主体具有不同的内存访问和同步条件。因此，Visibility 应当明确指定观察主体，而不能被理解为一个无作用域的全局属性。

形式化表示：

$$
V(W,Q)
$$

其中 Q 表示具体的观察主体。

---

## 5. Unified Semantic Model：统一形式化模型

前面分别定义了 Ordering、Completion 和 Visibility。

现在可以建立一个统一模型。

### 5.1 定义操作事件

对于任意通信操作 O，定义事件集合：

$$
E(O)=\{I_O,T_O,A_O,C_O,V_O\}
$$

其中：

| 符号 | 含义 |
|---|---|
| $I_O$ | Issue：操作发起 |
| $T_O$ | Transfer：数据传输 |
| $A_O$ | Apply：目标端更新生效 |
| $C_O$ | Completion：达到规定完成条件 |
| $V_O$ | Visibility：对指定观察主体可见 |

需要强调，这些事件属于逻辑抽象，不要求底层硬件按照严格串行顺序执行。

例如，多个 DMA 操作可以并发执行。

一个操作的不同阶段也可能重叠。

模型的目标是描述系统必须满足的语义约束，而不是复现具体硬件流水线。

### 5.2 定义三个语义关系

首先，定义 Ordering：

$$
\mathcal{R}_O\subseteq E\times E
$$

它描述事件之间的顺序约束。

其次，$C(O,s)$ 表示操作 $O$ 在作用域 $s$ 下已经完成。

最后，$V(W,Q)$ 表示写操作 $W$ 对观察主体 $Q$ 已经可见。

于是，一个 GPU 通信操作可以通过三个维度描述：

$$
M(O)=
\left(
\mathcal{R}_O,
C(O,s),
V(O,Q)
\right)
$$

这里的三个维度不是三个依次执行的阶段，而是描述同一个操作及其与其他操作之间关系的不同属性。

### 5.3 三种语义之间的关系

一个关键问题是：

Ordering、Completion 和 Visibility 是否可以相互推导？

一般情况下，答案是否定的。

首先：

$$
\mathrm{Ordering}\not\Rightarrow \mathrm{Completion}
$$

两个操作可以具有明确的顺序约束，但它们仍然可能处于执行过程中。

其次：

$$
\mathrm{Completion}\not\Rightarrow \mathrm{Visibility}
$$

一个操作达到某个完成条件，并不自动意味着所有观察主体都能够读取到更新。

尤其需要注意，如果某个 API 将 Remote Completion 明确定义为对特定观察主体的数据可见，那么在该 API 的作用域内，这种关系当然可以成立。

因此，这里否定的是一般性推导，而不是具体 API 可以提供的复合保证。

最后：

$$
\mathrm{Visibility}\not\Rightarrow \mathrm{Ordering}
$$

一个数据更新已经对某个观察主体可见，并不意味着其他独立操作之间已经建立了规定的先后关系。

因此：

$$
\boxed{
\mathrm{Ordering}\neq \mathrm{Completion}\neq \mathrm{Visibility}
}
$$

这也是整个形式化模型最重要的出发点。

### 5.4 三种语义的统一视图

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig5.svg"><img src="posts/gpu-memory-semantics/fig5.svg" alt="Unified GPU Communication Memory Semantics"></a>

**Figure 5. Unified GPU Communication Memory Semantics**

Ordering、Completion 和 Visibility 是三个独立但相互关联的语义维度。

具体通信 API 可以同时提供多个维度的保证，但它们在形式化定义上不能相互替代。

---

## 6. Synchronization Primitives：同步原语如何实现这些语义？

理解三个基础语义之后，就可以重新分析 GPU 通信系统中的同步原语。

这里需要区分两个层次：

抽象语义描述一个原语提供什么保证。

API 规范描述某个具体原语实际提供什么保证。

不能仅凭原语名称推断其语义。

### 6.1 Fence：Ordering

Fence 通常用于建立内存操作之间的顺序约束。

抽象表示：

$$
\operatorname{Fence}(W_1,W_2)
\Rightarrow
W_1\prec_O W_2
$$

但 Fence 是否等待通信完成，是否保证远端数据已经可见，需要根据具体 API 定义。

例如，NVSHMEM 的 Fence 提供特定范围内的点对点通信顺序保证。

它不能简单等同于 Quiet。

### 6.2 Quiet：Completion 与 Ordering

NVSHMEM 中的 Quiet 用于完成调用 PE 之前发起的相关通信操作。

与 Fence 相比，Quiet 提供更强的保证。

它不仅涉及通信操作完成，也涉及更广范围的 Ordering 保证。

因此，Quiet 是一个很好的例子，说明具体 API 可以同时覆盖多个语义维度。

但不能据此认为所有系统中的 Quiet 或 Drain 都具有相同的语义。

### 6.3 Signal/Wait：跨执行主体同步

Signal/Wait 可以构建生产者—消费者通信协议。

生产者依次发出 $W_1,W_2,\ldots,W_n$，然后执行 $\operatorname{Signal}(F)$。

消费者执行 $\operatorname{Wait}(F)$，再执行 $\operatorname{Read}(R)$。

一个正确的发布—获取协议应当保证：

$$
W_i
\ \mathrm{HB}
\operatorname{Signal}
\ \mathrm{HB}
\operatorname{Wait}
\ \mathrm{HB}
\operatorname{Read}
$$

这样，生产者在 Signal 之前完成发布的数据，才能通过同步关系传递给消费者。

从内存模型角度看，这与 Release/Acquire 语义密切相关。

Release 用于发布之前的操作。

Acquire 用于在观察到发布事件后，建立后续读取的同步约束。

但是，Signal/Wait 是否具备完整的 Release/Acquire 保证，仍然需要查看具体通信 API 的定义。

例如，NVSHMEM 的 Put-with-Signal 对数据写入和 Signal 更新之间的顺序有明确规定；Signal Wait 也对返回条件有相应的完成要求。

这些保证应当作为具体 API 的语义实例，而不是直接推广到所有 GPU 通信系统。

### 6.4 同步原语的执行关系

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig6.svg"><img src="posts/gpu-memory-semantics/fig6.svg" alt="Synchronization Primitives and Producer-Consumer Ordering"></a>

**Figure 6. Synchronization Primitives and Producer-Consumer Ordering**

图中 Quiet 等待哪些操作完成、消费者在 Wait 返回后是否还需要额外的获取操作，均取决于具体 API 的约定。

Fence、Quiet 和 Signal/Wait 在通信系统中承担不同的同步职责。

Fence 主要涉及操作顺序，Quiet 涉及相关通信操作的完成，而 Signal/Wait 可以建立跨执行主体的同步关系。

具体保证取决于 API 定义。

---

## 7. GPU-Initiated Communication：GPU 直接发起通信

GPU-Initiated Communication 改变了传统通信系统中的执行主体。

在传统模型中：

<div class="flow-steps"><span>CPU</span><span>Communication API</span><span>NIC</span><span>Remote GPU</span></div>

而在 GPU-Initiated Communication 中，GPU 可以直接参与通信操作的发起和管理：

<div class="flow-steps"><span>GPU</span><span>Communication Engine</span><span>Network</span><span>Remote GPU</span></div>

这一变化不仅减少了 CPU 参与，也使 GPU 内存模型与通信内存模型之间的关系变得更加重要。

### 7.1 执行主体变化带来的问题

当 CPU 发起通信时，CPU 可以通过驱动和 Runtime API 管理通信操作。

但当 GPU 自己发起通信时，必须明确：

GPU 发起的操作与普通 GPU Load/Store 之间具有怎样的 Ordering？

GPU 发起通信后，何时可以认为通信操作完成？

远端 GPU 何时能够安全地读取通信数据？

通信引擎和 GPU Kernel 之间如何建立同步关系？

这些问题不能仅通过网络传输协议解决。

它们需要 GPU Execution Model、Communication API 和 Memory Model 共同提供保证。

### 7.2 GPU-Initiated Communication 的抽象执行模型

可以将一个 GPU 发起的通信操作抽象为：

<div class="flow-steps"><span>GPU Thread</span><span>Issue</span><span>Communication Engine</span><span>Remote Apply</span><span>Completion</span></div>

与此同时，远端 GPU 执行：

<div class="flow-steps"><span>Wait</span><span>Read</span><span>Compute</span></div>

为了保证正确性，需要建立跨设备的同步关系。

这意味着 GPU-Initiated Communication 不只是一个通信发起路径的优化问题。

它实际上涉及执行主体之间的内存语义协同。

---

## 8. RDMA and GPU Memory：NIC DMA 与 GPU 内存可见性

GPUDirect RDMA 是研究 GPU 通信内存语义的重要实例。

它允许第三方 PCIe 设备，例如 NIC，直接访问 GPU 显存，从而减少传统 CPU 中转和数据复制。

但直接访问 GPU 显存，并不意味着 NIC DMA 自动获得了与 GPU Kernel 相同的内存一致性保证。

### 8.1 独立的数据访问路径

考虑：

$$
\mathrm{NIC}\xrightarrow{\mathrm{DMA}}\mathrm{GPU}\ \mathrm{Memory}
$$

与此同时：

$$
\mathrm{GPU}\ \mathrm{Kernel}\xrightarrow{\mathrm{Load}}\mathrm{GPU}\ \mathrm{Memory}
$$

两条路径访问的是同一块显存。网卡报告写入完成时，正在运行的内核可能已经读过其中一部分数据。如果读取和写入并发进行，内核就可能读到旧值、只看到部分更新，或以不同于预期的顺序观察到这些更新。

那么，怎样才能让内核读到完整的数据？以 [NVIDIA 的 GPUDirect RDMA 指南](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html#synchronization-and-memory-ordering)中由主机协调的场景为例，CPU 先确认网卡已将数据写入映射的 GPU 显存，再提交负责读取这批数据的内核。这样，程序就能借助这次 CUDA 工作提交，把后续读取排在网卡写入之后。对于已经在读取这块缓冲区的内核，仅凭网卡的完成通知无法建立这样的先后关系。

### 8.2 CUDA Synchronization 的作用

CUDA Memory Model 采用弱顺序模型。

因此，GPU 线程之间、CPU 与 GPU 之间的内存访问顺序，需要通过适当的同步机制建立。

例如：

<div class="flow-steps"><span>GPU Write</span><span>Memory Synchronization</span><span>GPU Read</span></div>

在 GPUDirect RDMA 场景中，写入方是网卡。程序需要把网卡的 DMA 写入与后续的 CUDA 工作协调起来，通过适用的 CUDA 工作提交或同步调用建立所需的内存顺序。

这说明 GPU Memory Visibility 不是简单的 DMA 完成问题，而是一个跨设备内存访问和同步问题。

### 8.3 一个重要区别

需要明确：

$$
\begin{aligned}&\text{NIC DMA completion}\\&\quad\neq\text{GPU memory visibility}\end{aligned}
$$

这里表达的是一般情况下不能仅凭 NIC 的 DMA Completion 推断 GPU Kernel 已经能够观察到数据。

如果具体平台和同步 API 提供了相应的可见性保证，那么可以在满足这些条件后建立推论。

因此，分析 GPUDirect RDMA 时，必须分别研究：

NIC 何时完成 DMA？

CUDA 执行模型何时允许 GPU Kernel 观察这些更新？

CPU 发起的 CUDA Synchronization 在其中承担什么作用？

这三个问题对应不同的系统层次。

### 8.4 GPUDirect RDMA 的内存访问路径

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig7.svg"><img src="posts/gpu-memory-semantics/fig7.svg" alt="GPUDirect RDMA and GPU Memory Visibility"></a>

**Figure 7. GPUDirect RDMA and GPU Memory Visibility**

GPUDirect RDMA 允许 NIC 直接访问 GPU Memory，但 NIC DMA 与 GPU Kernel 的内存访问属于不同执行路径。

DMA 完成并不自动意味着并发运行的 GPU Kernel 已经能够正确观察到更新。

需要根据 CUDA 和 GPUDirect RDMA 的同步要求建立相应的内存顺序。

---

## 9. Conclusion

GPU 通信系统的发展，使内存语义成为一个越来越重要的系统设计问题。

随着 GPU-Initiated Communication、RDMA 和 GPU Memory Direct Access 的普及，传统的计算与通信边界正在被打破。

GPU、CPU、NIC 和通信引擎可能通过不同的访问路径操作同一块内存。

在这种情况下，仅仅讨论数据是否已经发送，已经不足以描述通信操作的正确性。

我们需要从三个不同的维度理解通信语义。

**Ordering** 描述操作之间的先后约束。

**Completion** 描述操作何时达到规定的完成条件。

**Visibility** 描述操作产生的数据更新何时能够被指定观察主体正确读取。

它们构成了一个统一的 GPU 通信内存语义模型：

$$
\boxed{\mathcal M=(\mathcal R_O,C,V)}
$$

这里 $\mathcal R_O$ 表示顺序关系，$C$ 表示完成条件，$V$ 表示可见性。

这个模型可以用于分析不同 GPU 通信 API 的语义保证，也可以用于研究 GPU-Initiated Communication 和 GPUDirect RDMA 中的内存一致性问题。

更重要的是，它为不同 GPU 通信机制提供了一套统一的语义分析框架。

未来 GPU 通信系统的研究，不应该只关注通信带宽和延迟，还需要进一步回答：

通信操作之间究竟具有什么顺序保证？

通信完成究竟意味着什么？

远端数据何时真正对 GPU 可见？

这些问题决定了 GPU 通信系统能否在保持高并发和高性能的同时，提供明确的内存语义保证。

**通信性能决定数据能够多快到达，而内存语义决定数据到达之后，系统能否正确地使用它。**

---

## References

1. NVIDIA, *CUDA C++ Programming Guide*, CUDA Memory Model and Memory Fence Functions.
2. NVIDIA, *NVSHMEM Programming Guide*, Fence, Quiet, Signal and Wait Operations.
3. NVIDIA, *GPUDirect RDMA Documentation*, Synchronization and Memory Ordering.
4. ISO/IEC 14882, *Programming Languages — C++*, Memory Model and Synchronization.
5. OpenSHMEM Specification, *OpenSHMEM Application Programming Interface*.
