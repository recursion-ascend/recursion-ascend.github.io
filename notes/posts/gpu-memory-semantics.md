> **Abstract**　A GPU sees a ready flag. Can it read the payload? We use an event-based framework that separates ordering constraints, completion at a given scope, and visibility to a particular observer. We apply the framework to a producer–consumer protocol in NVSHMEM and a host-coordinated GPUDirect RDMA transfer. In both cases, the key step is to identify the guarantee that connects the producer’s write to the consumer’s read.

## 1. Introduction

In distributed training, one GPU can prepare a batch of data while another processes the previous batch. To keep both busy, the producer would like to publish the new batch as soon as possible and reuse its source buffer as soon as it can. Those two decisions depend on different guarantees.

Consider a single handoff. GPU A owns a stable source buffer. GPU B owns a destination buffer and a flag initially set to zero. Only A writes the payload and flag, and the destination will not be overwritten while B consumes it. The following pseudocode expresses the intended protocol. Its correctness is still an open question.

**GPU A**
```cpp
put(remote_data, local_data, size);
signal(remote_flag, 1);
```

**GPU B**
```cpp
wait(remote_flag, 1);
consume(remote_data);
```

Call the payload write $W_D$, the flag update $W_F$, the successful wait $U_F$, and the payload read $R_D$. When B observes the flag, what rules out a read of bytes from a previous transfer? And when can A safely start writing the next batch into its source buffer?

> **Key point**　Ordering constrains pairs of events. Completion tests whether an operation has met its obligations. Visibility tells us what a particular observer can read. These are three questions about an execution, not three successive stages of a transfer.

### 1.1 Agents and access paths

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig1.svg"><img src="posts/gpu-memory-semantics/fig1.svg" alt="GPU Communication Architecture"></a>

**Figure 1. GPU Communication Architecture**

A GPU kernel can issue a request through a communication library. A communication engine may then move the data through a network interface controller (NIC) using remote direct memory access (RDMA). The communication engine in Figure 1 is a logical role. Different implementations divide the work among GPU threads, host software, and device hardware in different ways.

---

## 2. Ordering between communication operations

### 2.1 Issue order and delivery order

Suppose one thread on A issues two writes in program order. We denote the issue event of a write $W$ by $I_W$ and its delivery at the target by $D_W$. An implementation may use different queues or paths for the two transfers. Without a delivery-order guarantee, the following inference is invalid.

$$
I_{W_1}\prec I_{W_2}
\;\not\Rightarrow\;
D_{W_1}\prec D_{W_2}
$$

For independent writes, this freedom permits useful concurrency. For our flag protocol, the second write announces the first. Delivering the flag first would defeat its purpose.

### 2.2 A partial order on events

Let $\mathcal O$ be the operations in an execution. For each $O$, let $\mathcal E(O)$ contain the logical events relevant to the guarantee under study. Define the event universe and the required order by

$$
\mathcal E=\bigcup_{O\in\mathcal O}\mathcal E(O),
\qquad \mathcal R\subseteq\mathcal E\times\mathcal E
$$

Write $e\prec f$ when $(e,f)\in\mathcal R$. We take $\mathcal R$ to be a strict partial order. It is irreflexive and transitive.

$$
\begin{aligned}
&\neg(e\prec e),\\
&e\prec f\;\land\;f\prec g\Rightarrow e\prec g.
\end{aligned}
$$

Adding equality gives the corresponding non-strict partial order. Two events are unordered when neither precedes the other. They may still occur at different physical times. A trace showing one event first does not establish that every conforming execution must preserve that order.

### 2.3 Happens-before across agents

For the handoff, use a simplified model. Let $\mathrm{PO}$ contain the relevant program-order edges within each thread. Let $\mathrm{SW}$ contain the synchronizes-with edges justified by the applicable API and memory model. The superscript $+$ denotes transitive closure.

$$
\mathrm{HB}=(\mathrm{PO}\cup\mathrm{SW})^+
$$

A wait that observes the intended publication can supply a cross-agent edge if the protocol defines one. A timestamp or an ordinary load that happens to return 1 cannot supply that guarantee on its own. We keep transport-level delivery constraints separate from language-level happens-before unless the specification connects them.

### 2.4 A counterexample in two writes

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig2.svg"><img src="posts/gpu-memory-semantics/fig2.svg" alt="Program Order vs. Remote Observation Order"></a>

**Figure 2. Program Order vs. Remote Observation Order**

Read Figure 2 from top to bottom. A issues $W_1$ first, but the destination applies $W_2$ first. If $W_1=W_D$ and $W_2=W_F$, B could observe a ready flag before the payload arrives. Section 6 examines the API guarantees that rule out this execution.

---

## 3. Completion of a communication operation

### 3.1 What does a return from a call establish?

A nonblocking put may return while the communication engine still needs the source buffer. The transfer could be queued or in flight. To decide whether A can overwrite its source, we need the API’s source-buffer reuse rule.

### 3.2 Local and remote completion

For the put in our example, **local completion** means that the transfer no longer needs the source bytes and the API permits their reuse. **Remote completion** means that the write has satisfied the target-side condition specified by the API, typically delivery to the target memory. Whether that includes visibility to B depends on the contract.

Let $\tau$ be a prefix of the execution history. At this point in the execution, source reuse can be safe even if delivery is still pending.

$$
\mathrm{LC}(W_D,\tau)\not\Rightarrow\mathrm{RC}(W_D,\tau)
$$

### 3.3 Operation-specific completion

A get may require the fetched data to be available in the local destination buffer. An atomic operation may require an update to have taken effect at the specified scope. To express these differences, define a Boolean predicate

$$
C(O,s,\tau)\in\{0,1\}.
$$

Here $s$ identifies the required completion condition and its scope. For the put, $\mathrm{LC}$ and $\mathrm{RC}$ abbreviate $C$ evaluated at the local and remote conditions, respectively. An API can require several conditions at once.

### 3.4 Scope and issuing context

A completion call covers a specified set of operations. Before relying on it, identify the issuing thread, the host or device context, and which requests precede the call. A call by one thread may need explicit coordination to cover work posted by another.

### 3.5 Completion in an asynchronous transfer

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig3.svg"><img src="posts/gpu-memory-semantics/fig3.svg" alt="Local Completion and Remote Completion"></a>

**Figure 3. Local Completion and Remote Completion**

The branches show two obligations of the transfer. A can prepare the next batch once the source is reusable. B still needs a guarantee for the destination. The figure illustrates one possible implementation, without requiring a fixed hardware schedule.

---

## 4. Visibility of memory updates

### 4.1 Reading a buffer during a transfer

A GPU may access a buffer through kernel loads and stores while a NIC reaches it through PCIe DMA. A CPU can manage that allocation through CUDA APIs. Sharing an address does not tell us how these agents coordinate their accesses.

### 4.2 An observer-dependent predicate

Let $Q$ identify an observer and its access path. For a write $W$, define

$$
V(W,Q,\tau)\in\{0,1\}.
$$

> **Definition**　In the single-writer example, $V(W,Q,\tau)=1$ means that an allowed read by $Q$ at this point is guaranteed to observe the value written by $W$, assuming no intervening overwrite. A read that merely happened to return that value in one run is weaker evidence.

$$
V(W,Q_1,\tau)\not\Rightarrow V(W,Q_2,\tau)
$$

### 4.3 Coherence, consistency, and visibility

Cache coherence constrains how participating agents observe writes to a single location. A memory consistency model specifies the outcomes allowed across operations, including accesses to different locations. Visibility asks what a particular observer can read after a given history.

The payload and flag occupy different locations. Even if each location is coherent, B still needs a rule connecting the flag update to the payload. We also cannot assume that a NIC participates in every GPU cache-coherence mechanism.

### 4.4 Synchronization and visibility

A CUDA memory fence constrains the ordering of the issuing thread’s memory accesses at a specified scope. A fence alone neither notifies the consumer nor makes an unsynchronized conflicting read safe. The program must also establish a valid handoff using mechanisms appropriate to the access path. See [CUDA memory fence functions][cuda].

### 4.5 Which observer matters?

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig4.svg"><img src="posts/gpu-memory-semantics/fig4.svg" alt="Observer-Dependent Memory Visibility"></a>

**Figure 4. Observer-Dependent Memory Visibility**

For our protocol, the critical observer is the GPU thread that reads the payload. If a different thread waits for the flag, the program must also coordinate those threads. A successful read through another path cannot substitute for that step.

---

## 5. An event-based semantic framework

### 5.1 Events and predicates

For a write $W$, the framework can represent an issue event $I_W$, transfer events, a delivery event $D_W$, and an event $A_W$ at which the target applies the update. We distinguish delivery from application when the interface exposes that distinction.

If an API reports completion, the report is an event. Whether its completion condition holds is a predicate evaluated over the history. Likewise, $V$ describes a guarantee for a read. It does not require the hardware to emit a visibility notification.

### 5.2 From symbols to communication operations

To analyze the example in Section 1, start with the events in a single handoff. The framework $\mathcal M$ records those events and three ways to reason about them.

$$
\boxed{\mathcal M=(\mathcal E,\mathcal R,C,V)}
$$

| Symbol | Meaning in the protocol |
|---|---|
| $\mathcal E$ | The event set includes A issuing the put, delivery of its payload, the flag update, B’s successful wait, and B’s read. |
| $\mathcal R$ | The required order includes $D_{W_D}\prec A_{W_F}$ if the protocol guarantees payload delivery before the flag takes effect. |
| $C(O,s,\tau)$ | For A’s put, has the transfer released the source buffer for reuse? Set $O=W_D$ and $s=s_{\mathrm{src}}$. |
| $V(W,Q,\tau)$ | Can B’s consuming thread read the value written by A? Set $W=W_D$ and $Q=Q_B$. |

Here $O$ is any operation, $W$ is a write, and $s$ selects the completion condition and scope. The observer $Q$ includes the access path. The history prefix $\tau$ tells us how far the execution has progressed. Each predicate evaluates to 1 when its condition holds and 0 otherwise.

The framework tells us which guarantees to check. The API and platform supply the rules that determine admissible executions. The tuple does not specify a complete axiomatic memory model.

### 5.3 What follows from each guarantee?

**Ordering.** A requirement that the data precede the flag may already apply while both transfers are pending. It tells us nothing about whether either has completed yet.

**Completion.** A particular API may define a scope $s$ that includes visibility to $Q$. Only when its contract supplies that link can we use the implication

$$
C(W,s,\tau)\Rightarrow V(W,Q,\tau).
$$

**Visibility.** Seeing the payload does not tell B whether unrelated transfers have completed or in what order their updates took effect.

### 5.4 Checking the handoff from GPU A to GPU B

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig5.svg"><img src="posts/gpu-memory-semantics/fig5.svg" alt="A single GPU handoff raises three questions about payload order, source reuse, and the consumer’s read."></a>

**Figure 5. One handoff, three questions**

Read each row from left to right. The rows share an event set and do not prescribe an execution sequence.

Return to the four calls in Section 1. On GPU A, `put` issues the payload write $W_D$ and `signal` issues the flag update $W_F$. The code gives us issue order. The protocol must also establish delivery before publication.

$$
I_{W_D}\prec I_{W_F}
\;\not\Rightarrow\;
D_{W_D}\prec A_{W_F}
$$

On GPU B, `wait` must observe this flag update before `consume` reads the payload. Let $\tau_R$ be the history just before that read. At any given history $\tau$, permission for A to reuse its source does not by itself guarantee visibility to B.

$$
C(W_D,s_{\mathrm{src}},\tau)
\not\Rightarrow V(W_D,Q_B,\tau)
$$

| Requirement | Evidence to establish | Failure if missing |
|---|---|---|
| Publish in order | $D_{W_D}\prec A_{W_F}$ | The flag can arrive early |
| Reuse the source | $\mathrm{LC}(W_D,\tau)$ before reuse | The transfer can read overwritten bytes |
| Deliver the payload | $\mathrm{RC}(W_D,\tau_R)$ under a delivery contract | Bytes can remain in flight |
| Connect the threads | $U_F$ observes this publication and orders $R_D$ | A stale flag can release the consumer |
| Read safely | $V(W_D,Q_B,\tau_R)$ and no conflicting overwrite | The read can race or see stale data |

These are obligations for this protocol. One operation may satisfy several rows, and the consumer need not receive a separate completion message for each.

---

## 6. Synchronization primitives in NVSHMEM

### 6.1 Ordering with a fence

In [NVSHMEM’s memory-ordering rules][order], a processing element (PE) is the unit that issues or receives communication. For applicable operations from the same issuing thread to the same target PE, `nvshmem_fence()` orders earlier updates relative to subsequent ones. It can return before delivery completes. It also does not order the target thread’s own loads.

If A publishes with two separate operations, check that the API orders the particular payload and flag operations used. An ordering rule for writes to one PE does not automatically extend to another PE.

### 6.2 Completion with quiet

`nvshmem_quiet()` completes the applicable outstanding operations issued by the calling PE. It is local and noncollective. Returning from quiet gives the caller a completion guarantee without notifying the target.

The issuing context matters. Host-side quiet covers host-issued operations, and device-side quiet covers device-issued operations. To include work from another thread, the program must establish that the thread issued it before the quiet call. See [Memory Ordering][order] and [Using NVSHMEM][using].

### 6.3 A signal associated with a payload

The two calls in the introduction leave a critical question open. Does the API associate the flag with that particular write? NVSHMEM provides a combined operation for this purpose. The following pseudocode describes a single handoff with a fresh flag.

```cpp
// Producer on A
put_with_signal(remote_data, local_data, size, remote_flag, 1);

// Consumer on B
signal_wait_until(local_flag, EQ, 1);
consume(local_data_on_B);
```

The remote flag addressed by A is the local flag on B. Under the [put-with-signal contract][signal], completion of the signal update indicates delivery of the payload associated with **that call**. It does not certify delivery of unrelated outstanding puts. The consumer uses a [signal wait][wait] on the corresponding local signal object.

For a protocol with matching release and acquire semantics, the desired dependency can be written as

$$
W_D\xrightarrow{\mathrm{PO}}W_F
\xrightarrow{\mathrm{SW}}U_F
\xrightarrow{\mathrm{PO}}R_D.
$$

Here the symbols denote the relevant publication and consumption events. This chain illustrates the separate-operation case. A combined operation derives its internal payload-to-signal order from the API contract. The diagram does not assign C++ atomic semantics to arbitrary GPU operations.

### 6.4 Reading the timeline

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig6.svg"><img src="posts/gpu-memory-semantics/fig6.svg" alt="Synchronization Primitives and Producer-Consumer Ordering"></a>

**Figure 6. Synchronization Primitives and Producer-Consumer Ordering**

Figure 6 illustrates a separate-operation protocol with two payload writes to the same destination. The producer places a fence before the flag update to order the covered writes. The later quiet lets the producer wait for completion. The consumer can observe the flag before the producer returns from quiet. A quiet placed **after** the flag cannot retroactively order an early notification.

The consumer’s wait must provide the required read ordering, or the protocol must supply it separately. If multiple threads consume the data, the synchronization must reach each of them. Buffer reuse at the destination also requires a way to tell A that B has finished reading.

---

## 7. GPU-initiated communication

The agent that initiates the transfer changes the synchronization problem. A traditional CPU-driven path might look like this.

<div class="flow-steps"><span>CPU</span><span>Communication API</span><span>NIC</span><span>Remote GPU</span></div>

In a GPU-initiated design, the GPU can submit and manage communication operations directly.

<div class="flow-steps"><span>GPU</span><span>Communication Engine</span><span>Network</span><span>Remote GPU</span></div>

Reducing CPU involvement makes the interaction between the GPU memory model and the communication API more important.

### 7.1 What changes when the GPU initiates a transfer?

When the CPU issues a transfer, it can use driver and runtime APIs to manage that work. When the GPU issues the transfer itself, the design must answer four questions.

- What orders the transfer relative to ordinary GPU loads and stores?
- When can the issuing GPU consider the operation complete?
- When can the remote GPU safely read the transferred data?
- How do the communication engine and the kernel synchronize?

The transport protocol alone cannot answer these questions. Correctness depends on how the GPU execution model, the communication API, and the memory model fit together.

### 7.2 An abstract execution model

One possible execution path on the issuing GPU is

<div class="flow-steps"><span>GPU Thread</span><span>Issue</span><span>Communication Engine</span><span>Remote Apply</span><span>Remote Completion</span></div>

Meanwhile, the remote GPU follows its own path.

<div class="flow-steps"><span>Wait</span><span>Read</span><span>Compute</span></div>

The protocol must connect these paths through synchronization across devices. Moving initiation onto the GPU changes which agents need to coordinate and how they establish memory dependencies.

---

## 8. GPUDirect RDMA and GPU memory visibility

GPUDirect RDMA allows a PCIe device such as a NIC to access GPU memory without staging the payload through host memory. Direct access changes the data path. The program still has to coordinate the writer and reader.

### 8.1 When concurrent access becomes a data race

Suppose a NIC writes a buffer while a running GPU kernel reads the same bytes without synchronization. Under the [GPUDirect RDMA rules][rdma], these conflicting accesses constitute a **data race**. The kernel might observe old values, a partial update, or writes in an unexpected order. These examples describe symptoms, not a set of outcomes that a program can safely rely on.

Waiting longer inside the kernel does not establish the missing dependency. How can we arrange for the read to begin only after the write is safe to consume?

### 8.2 A host-coordinated handoff

In NVIDIA’s host-coordinated example, the implementation first ensures that the NIC’s writes to the GPU’s BAR mapping have completed with respect to the CPU thread that will submit the dependent work. That thread then launches the consuming kernel. The submission provides an ordering boundary for the subsequent work. It cannot repair a read that has already raced with the write.

<div class="flow-steps"><span>NIC writes GPU memory</span><span>Host establishes completion</span><span>CUDA kernel launch</span><span>GPU reads payload</span></div>

### 8.3 What a completion notification certifies

A notification is useful only if its specified completion condition covers the dependency the application needs. Before submitting the reader, determine which writes the notification covers, which thread receives it, and how the relevant CUDA work submission or synchronization operation orders the read.

$$
C(W_D,s_{\mathrm{NIC}},\tau)
\not\Rightarrow V(W_D,Q_B,\tau)
$$

Here $s_{\mathrm{NIC}}$ denotes a device-local condition with no additional GPU visibility guarantee. A platform-specific contract can supply the missing guarantee under its stated preconditions.

### 8.4 Two paths to one allocation

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig7.svg"><img src="posts/gpu-memory-semantics/fig7.svg" alt="GPUDirect RDMA and GPU Memory Visibility"></a>

**Figure 7. GPUDirect RDMA and GPU Memory Visibility**

Trace the DMA write and the kernel load separately. Their paths meet at GPU memory. The synchronization required for safe access comes from the protocol that connects them. Section 6 used a library-defined signal and wait. Here we used a host-mediated CUDA submission. The two arguments rely on different contracts.

---

## 9. Conclusion

Can GPU B consume the payload after seeing the ready flag? **Yes, if the protocol establishes all three links.** The flag must identify the intended transfer and follow delivery of its payload. The consumer must observe that publication through a mechanism that orders the subsequent read. The payload must be visible to every consuming thread and remain stable until those reads finish.

The opening pseudocode leaves those guarantees unspecified. With a suitable put-with-signal and matching wait, the API supplies the payload-to-signal association. With separate operations, the programmer must establish it. Either way, A must check local completion before reusing its source. For repeated transfers, a fresh generation number and an acknowledgment or equivalent buffer ownership protocol prevent a previous flag or an early overwrite from invalidating the argument.

**The producer needs to know when it can reuse its buffer. The consumer needs to know when it can trust the data. A correct protocol answers both questions.**

---

## References

1. NVIDIA. [CUDA Programming Guide 13.4.2, C++ Language Extensions — Memory Fence Functions][cuda].
2. NVIDIA. [NVSHMEM APIs, Memory Ordering][order].
3. NVIDIA. [NVSHMEM APIs, Signaling Operations][signal].
4. NVIDIA. [NVSHMEM APIs, Point-to-Point Synchronization][wait].
5. NVIDIA. [Using NVSHMEM][using].
6. NVIDIA. [GPUDirect RDMA, Synchronization and Memory Ordering][rdma].

[cuda]: https://docs.nvidia.com/cuda/archive/13.4.2/cuda-programming-guide/05-appendices/cpp-language-extensions.html
[order]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html
[signal]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html
[wait]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html
[using]: https://docs.nvidia.com/nvshmem/api/latest/using.html
[rdma]: https://docs.nvidia.com/cuda/gpudirect-rdma/index.html#synchronization-and-memory-ordering

<!-- lang:zh -->

> **摘要**　GPU 看到就绪标志后，能否安全读取数据？本文采用基于事件的语义分析框架，分别描述操作之间的顺序约束、指定作用域下的完成条件，以及特定观察者能否看到更新。我们用这一框架分析 NVSHMEM 生产者与消费者协议，以及由主机协调的 GPUDirect RDMA 传输，找出从写入到读取之间必需的同步保证。

## 1. Introduction

在分布式训练中，一块 GPU 可以准备下一批数据，另一块 GPU 同时处理上一批数据。为了让两端持续工作，生产者希望尽早通知消费者，也希望尽早复用源缓冲区。这两个时机取决于不同的保证。

先看一次数据交接。GPU A 持有内容稳定的源缓冲区，GPU B 持有目标缓冲区和初值为零的标志。只有 A 写入数据和标志，B 读取期间目标缓冲区不会被再次覆盖。下面的伪代码描述了预期行为，协议是否正确还有待分析。

**GPU A**
```cpp
put(remote_data, local_data, size);
signal(remote_flag, 1);
```

**GPU B**
```cpp
wait(remote_flag, 1);
consume(remote_data);
```

记数据写入为 $W_D$，标志更新为 $W_F$，成功返回的等待操作为 $U_F$，数据读取为 $R_D$。B 看到标志后，凭什么断定读到的不是上一批数据？A 又何时可以把下一批数据写入源缓冲区？

> **要点**　顺序约束决定事件间的先后关系，完成条件说明操作履行了哪些约定，可见性说明某个观察者能读到什么。三者描述同一次执行的不同属性，没有固定的先后次序。

### 1.1 执行主体与访问路径

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig1.svg"><img src="posts/gpu-memory-semantics/fig1.svg" alt="GPU Communication Architecture"></a>

**Figure 1. GPU Communication Architecture**

GPU 内核可以通过通信库提交请求，再由通信引擎经网络接口控制器（NIC）使用远程直接内存访问（RDMA）传输数据。图 1 中的通信引擎是一个逻辑角色，具体实现可以把工作分配给 GPU 线程、主机软件和设备硬件。

---

## 2. Ordering：通信操作之间的顺序

### 2.1 发起顺序与交付顺序

假设 A 上的同一线程按程序顺序发起两次写入。记写操作 $W$ 的发起事件为 $I_W$，目标端交付事件为 $D_W$。两次传输可以经过不同队列或路径。如果缺少交付顺序保证，就不能从发起顺序推出交付顺序。

$$
I_{W_1}\prec I_{W_2}
\;\not\Rightarrow\;
D_{W_1}\prec D_{W_2}
$$

独立写入可以利用这种自由度并发执行。但在就绪标志协议中，第二次写入用于宣布第一次写入的数据已就绪。如果标志先到，通知就失去了意义。

### 2.2 事件上的偏序

设 $\mathcal O$ 为一次执行中的操作集合，$\mathcal E(O)$ 包含操作 $O$ 与待分析保证相关的逻辑事件。定义事件全集和必须满足的顺序关系。

$$
\mathcal E=\bigcup_{O\in\mathcal O}\mathcal E(O),
\qquad \mathcal R\subseteq\mathcal E\times\mathcal E
$$

若 $(e,f)\in\mathcal R$，记为 $e\prec f$。我们将 $\mathcal R$ 定义为严格偏序，满足反自反性和传递性。

$$
\begin{aligned}
&\neg(e\prec e),\\
&e\prec f\;\land\;f\prec g\Rightarrow e\prec g.
\end{aligned}
$$

加入相等关系即可得到对应的非严格偏序。若两个事件互不先于对方，它们在模型中无序，但实际发生时间仍可不同。一次跟踪记录中观察到的先后次序，未必是所有合规执行都必须满足的约束。

### 2.3 跨执行主体的 happens-before 关系

针对这次交接，采用一个简化模型。$\mathrm{PO}$ 表示各线程内相关的程序顺序边，$\mathrm{SW}$ 表示通信 API 和内存模型明确保证的同步边。上标 $+$ 表示传递闭包。

$$
\mathrm{HB}=(\mathrm{PO}\cup\mathrm{SW})^+
$$

如果协议定义了相应的同步语义，观察到本次发布的等待操作才可能建立跨主体同步边。仅凭时间戳或某次普通加载恰好读到 1，无法获得这个保证。传输层交付顺序与语言层 happens-before 之间的联系需要规范明确给出。

### 2.4 两次写入的反例

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig2.svg"><img src="posts/gpu-memory-semantics/fig2.svg" alt="Program Order vs. Remote Observation Order"></a>

**Figure 2. Program Order vs. Remote Observation Order**

图 2 从上到下表示事件顺序。A 先发起 $W_1$，目标端却先应用 $W_2$。令 $W_1=W_D$、$W_2=W_F$，B 就可能在数据到达之前看到就绪标志。第 6 节将讨论如何利用 API 保证排除这种执行。

---

## 3. Completion：通信操作何时完成

### 3.1 函数返回能说明什么？

非阻塞 put 返回后，通信引擎可能仍在使用源缓冲区。传输可能还在排队，也可能正在进行。要判断 A 能否覆盖源数据，需要查看 API 对源缓冲区复用的规定。

### 3.2 本地完成与远端完成

对本例的 put，**本地完成**表示传输不再依赖源数据，API 允许复用这部分存储。**远端完成**表示写操作满足 API 规定的目标端条件，通常涉及数据交付到目标内存。该条件是否包含对 B 的可见性，取决于接口约定。

令 $\tau$ 表示执行历史的一个前缀。在这一时刻，即使远端交付尚未完成，源缓冲区也可能已经可以安全复用。

$$
\mathrm{LC}(W_D,\tau)\not\Rightarrow\mathrm{RC}(W_D,\tau)
$$

### 3.3 不同操作的完成条件

对于 get，完成条件可能要求取回的数据已可在本地目标缓冲区中使用。对于原子操作，可能要求更新已在规定的作用域内生效。为表达这些差异，定义布尔谓词

$$
C(O,s,\tau)\in\{0,1\}.
$$

这里的 $s$ 指明所要求的完成条件及作用域。对于 put，$\mathrm{LC}$ 与 $\mathrm{RC}$ 分别是 $C$ 在本地和远端条件下的简写。一个 API 可以同时要求多个条件成立。

### 3.4 作用域与发起上下文

完成操作只能覆盖规定范围内的请求。使用其保证前，应确认发起线程、主机或设备上下文，以及哪些请求先于这次调用。若要覆盖另一线程提交的工作，可能需要额外的线程间同步。

### 3.5 异步传输的完成过程

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig3.svg"><img src="posts/gpu-memory-semantics/fig3.svg" alt="Local Completion and Remote Completion"></a>

**Figure 3. Local Completion and Remote Completion**

图中的分支表示传输承担的两项任务。源缓冲区可以复用后，A 就能准备下一批数据。B 仍需要目标端的读取保证。图中仅展示一种可能的实现，具体硬件不必遵循固定的执行顺序。

---

## 4. Visibility：内存更新何时可见

### 4.1 传输期间读取缓冲区

GPU 内核通过加载和存储访问缓冲区，网卡通过 PCIe DMA 访问同一块显存，CPU 则可通过 CUDA API 管理这块内存。仅仅知道这些路径指向同一地址，无法判断各执行主体如何协调访问。

### 4.2 依赖观察者的可见性谓词

用 $Q$ 表示观察者及其访问路径。对写操作 $W$，定义

$$
V(W,Q,\tau)\in\{0,1\}.
$$

> **定义**　在本例的单写者条件下，若此时 $Q$ 按协议读取且没有后续写入覆盖数据，$V(W,Q,\tau)=1$ 表示该读取保证能观察到 $W$ 写入的值。一次运行中碰巧读到这个值，并不能证明这种保证成立。

$$
V(W,Q_1,\tau)\not\Rightarrow V(W,Q_2,\tau)
$$

### 4.3 缓存一致性、内存一致性与可见性

缓存一致性约束参与一致性协议的主体如何观察同一地址上的写入。内存一致性模型规定多个操作允许产生的结果，包括对不同地址的访问。可见性关注给定执行历史后，特定观察者能够读到什么。

数据与标志位于不同地址。即使每个地址分别满足缓存一致性，B 仍需要一条把标志更新与数据写入联系起来的规则。也不能假定网卡参与了 GPU 内部的所有缓存一致性机制。

### 4.4 同步与可见性

CUDA 内存栅栏在规定作用域内约束发起线程的内存访问顺序。单独执行栅栏既不会通知消费者，也无法使缺少同步的冲突读取变得安全。程序还要针对实际访问路径建立有效的数据交接。参见 [CUDA 内存栅栏函数][cuda]。

### 4.5 应当关注哪个观察者？

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig4.svg"><img src="posts/gpu-memory-semantics/fig4.svg" alt="Observer-Dependent Memory Visibility"></a>

**Figure 4. Observer-Dependent Memory Visibility**

本协议真正关心的是读取数据的 GPU 线程。如果等待标志的是另一个线程，还必须协调这两个线程。其他路径成功读回数据无法替代这一步。

---

## 5. 基于事件的语义分析框架

### 5.1 事件与谓词

对于写操作 $W$，框架可以描述发起事件 $I_W$、传输事件、交付事件 $D_W$ 和目标端更新生效事件 $A_W$。当接口区分交付与生效时，分析时也分别记录这两个事件。

如果 API 报告操作完成，这次报告是一个事件。完成条件是否成立，则由执行历史上的谓词描述。同样，$V$ 描述对读取的保证，无须硬件发出单独的可见性通知。

### 5.2 从数学符号到通信操作

回到第 1 节中 GPU A 向 GPU B 交付数据的例子。框架 $\mathcal M$ 用一个四元组记录这次交接涉及的事件，以及分析这些事件的三个角度。

$$
\boxed{\mathcal M=(\mathcal E,\mathcal R,C,V)}
$$

| 符号 | 在通信协议中的含义 |
|---|---|
| $\mathcal E$ | 事件集合，包括 A 发起 put、数据交付、标志更新、B 等待成功返回和 B 读取数据。 |
| $\mathcal R$ | 若协议保证数据先交付、标志后生效，则顺序关系中包含 $D_{W_D}\prec A_{W_F}$。 |
| $C(O,s,\tau)$ | 取 $O=W_D$、$s=s_{\mathrm{src}}$，判断 A 的 put 是否已经允许复用源缓冲区。 |
| $V(W,Q,\tau)$ | 取 $W=W_D$、$Q=Q_B$，判断 B 的消费线程能否读到 A 写入的值。 |

这里，$O$ 表示任意操作，$W$ 表示写操作，$s$ 指定完成条件及其作用域。$Q$ 同时指明观察者及其访问路径，$\tau$ 是截至当前的执行历史前缀。两个谓词在相应条件成立时取 1，否则取 0。

这个框架列出分析协议时需要检查的保证。具体允许哪些执行，取决于 API 和平台的规则。四元组本身并未给出完整的公理化内存模型。

### 5.3 每项保证可以推出什么？

**顺序。** 即使两次传输都尚未完成，数据先于标志的约束也可以成立。单凭顺序无法判断传输进度。

**完成。** 某个 API 可以把对 $Q$ 的可见性纳入作用域 $s$ 的完成条件。只有接口明确提供这种联系时，才能使用以下推论。

$$
C(W,s,\tau)\Rightarrow V(W,Q,\tau).
$$

**可见性。** 即使 B 能看到当前数据，也无法由此判断其他独立传输是否完成，或它们的更新以何种顺序生效。

### 5.4 检查从 GPU A 到 GPU B 的数据交接

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig5-zh.svg"><img src="posts/gpu-memory-semantics/fig5-zh.svg" alt="一次 GPU 数据交接中的三个问题：数据与标志的顺序、源缓冲区复用和接收端读取。"></a>

**图 5. 一次数据交接，三个判断**

图中每一行从左向右读。三行共用同一组事件，纵向排列不表示执行先后。

回到第 1 节的四行伪代码。GPU A 通过 `put` 发起数据写入 $W_D$，再通过 `signal` 发起标志更新 $W_F$。从代码可以读出左侧的发起顺序，但要保证右侧的数据先交付、标志后生效，还需要协议提供顺序保证。

$$
I_{W_D}\prec I_{W_F}
\;\not\Rightarrow\;
D_{W_D}\prec A_{W_F}
$$

在 GPU B 上，`wait` 必须观察到本次标志更新，随后 `consume` 才能读取数据。用 $\tau_R$ 表示读取前的执行历史。对于同一段历史 $\tau$，即使 A 已经可以复用源缓冲区，也不能单凭这一点推断 B 已经能读到新数据。

$$
C(W_D,s_{\mathrm{src}},\tau)
\not\Rightarrow V(W_D,Q_B,\tau)
$$

| 要求 | 需要确认的条件 | 缺失时的风险 |
|---|---|---|
| 按序发布 | $D_{W_D}\prec A_{W_F}$ | 标志可能先到 |
| 复用源缓冲区 | 复用前满足 $\mathrm{LC}(W_D,\tau)$ | 传输可能读到被覆盖的数据 |
| 交付数据 | 按交付约定满足 $\mathrm{RC}(W_D,\tau_R)$ | 数据可能仍在传输 |
| 建立线程间联系 | $U_F$ 观察到本次发布并约束 $R_D$ | 旧标志可能让消费者提前继续 |
| 安全读取 | $V(W_D,Q_B,\tau_R)$ 成立且没有冲突覆盖 | 可能发生竞争或读到旧值 |

这些是本协议需要满足的条件。一次调用可以同时满足多行要求，消费者无须逐项接收完成通知。

---

## 6. NVSHMEM 同步原语

### 6.1 用 fence 约束顺序

在 [NVSHMEM 的内存顺序规则][order] 中，处理单元（PE）是通信的发起方或接收方。对于同一线程向同一目标 PE 发起且受该接口约束的操作，`nvshmem_fence()` 规定栅栏前后更新的交付顺序。它可以在交付完成前返回，也不负责约束目标线程自己的加载操作。

若 A 通过两次独立操作发布数据，应检查所用数据写入和标志更新是否都在保证范围内。面向同一 PE 的顺序保证不能直接推广到不同目标 PE。

### 6.2 用 quiet 等待完成

`nvshmem_quiet()` 保证调用 PE 先前发起且属于其作用范围的未完成操作在返回前完成。这是本地、非集合操作。调用者获得完成保证，目标端不会因此收到通知。

发起上下文决定了调用范围。主机侧 quiet 对应主机发起的操作，设备侧 quiet 对应设备发起的操作。若要覆盖其他线程提交的工作，程序必须先保证这些操作已在 quiet 调用之前发起。参见 [Memory Ordering][order] 和 [Using NVSHMEM][using]。

### 6.3 与数据绑定的信号

开头的两次调用留下了一个关键问题：接口是否把标志与这次写入绑定？NVSHMEM 为此提供了组合操作。下面的伪代码描述一次使用新标志的数据交接。

```cpp
// Producer on A
put_with_signal(remote_data, local_data, size, remote_flag, 1);

// Consumer on B
signal_wait_until(local_flag, EQ, 1);
consume(local_data_on_B);
```

A 访问的远端标志就是 B 的本地标志。根据 [put-with-signal 的接口约定][signal]，信号更新完成意味着**同一次调用**关联的数据已交付。这一保证不涵盖其他无关的未完成 put。消费者在对应的本地信号对象上执行[信号等待][wait]。

如果协议提供相匹配的释放与获取语义，所需依赖可写为

$$
W_D\xrightarrow{\mathrm{PO}}W_F
\xrightarrow{\mathrm{SW}}U_F
\xrightarrow{\mathrm{PO}}R_D.
$$

这里的符号代表发布与消费过程中的相关事件。上式描述独立操作的情况。对于组合操作，数据到信号之间的内部顺序由 API 约定提供。不能由此假定任意 GPU 操作都具备 C++ 原子操作语义。

### 6.4 如何理解时序图

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig6.svg"><img src="posts/gpu-memory-semantics/fig6.svg" alt="Synchronization Primitives and Producer-Consumer Ordering"></a>

**Figure 6. Synchronization Primitives and Producer-Consumer Ordering**

图 6 展示向同一目标写入两份数据、再单独更新标志的协议。生产者在标志更新前执行 fence，约束适用写入的顺序，之后通过 quiet 等待完成。消费者可能在生产者的 quiet 返回之前就观察到标志。若通知已经过早发出，放在标志**之后**的 quiet 无法追溯修正顺序。

消费者的等待操作需要提供所需的读取顺序，否则协议必须另行建立这种顺序。若多个线程共同消费数据，同步保证必须覆盖每一个读取线程。如果还要复用目标缓冲区，A 也需要知道 B 何时结束读取。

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

<div class="flow-steps"><span>GPU Thread</span><span>Issue</span><span>Communication Engine</span><span>Remote Apply</span><span>Remote Completion</span></div>

与此同时，远端 GPU 执行：

<div class="flow-steps"><span>Wait</span><span>Read</span><span>Compute</span></div>

为了保证正确性，需要建立跨设备的同步关系。

这意味着 GPU-Initiated Communication 不只是一个通信发起路径的优化问题。

它实际上涉及执行主体之间的内存语义协同。

---

## 8. GPUDirect RDMA 与 GPU 内存可见性

GPUDirect RDMA 允许网卡等 PCIe 设备直接访问 GPU 显存，省去经过主机内存中转的步骤。数据路径改变后，程序仍要协调写入方与读取方。

### 8.1 并发访问何时构成数据竞争

假设网卡正在写入缓冲区，运行中的 GPU 内核同时读取相同的字节，双方没有同步。根据 [GPUDirect RDMA 的内存顺序规则][rdma]，这些冲突访问构成**数据竞争**。内核可能读到旧值、部分更新或顺序异常的数据。它们只是可能的表现，程序不能据此假设结果只会落在这些情况之内。

让内核多等一段时间无法建立缺失的依赖。怎样安排读取，才能保证内核开始消费数据时写入已经满足要求？

### 8.2 由主机协调的数据交接

在 NVIDIA 给出的主机协调示例中，程序先确保网卡对 GPU BAR 映射的写入相对于负责提交后续工作的 CPU 线程已经完成。该线程随后启动消费数据的内核。这次提交为后续工作建立了顺序边界，但无法补救此前已经发生竞争的读取。

<div class="flow-steps"><span>NIC writes GPU memory</span><span>Host establishes completion</span><span>CUDA kernel launch</span><span>GPU reads payload</span></div>

### 8.3 完成通知能证明什么

只有当通知对应的完成条件覆盖应用所需的依赖时，通知才足够。提交读取任务前，应确认通知覆盖哪些写入、哪个线程接收通知，以及相关的 CUDA 工作提交或同步操作如何约束后续读取。

$$
C(W_D,s_{\mathrm{NIC}},\tau)
\not\Rightarrow V(W_D,Q_B,\tau)
$$

这里的 $s_{\mathrm{NIC}}$ 指没有附加 GPU 可见性保证的网卡本地完成条件。具体平台可能在满足规定前提后提供额外保证。

### 8.4 同一块显存的两条访问路径

<a class="paper-diagram" href="posts/gpu-memory-semantics/fig7.svg"><img src="posts/gpu-memory-semantics/fig7.svg" alt="GPUDirect RDMA and GPU Memory Visibility"></a>

**Figure 7. GPUDirect RDMA and GPU Memory Visibility**

分别沿着 DMA 写入与内核加载的路径看，两者都到达 GPU 显存。安全访问所需的同步由连接两条路径的协议提供。第 6 节依赖通信库定义的信号与等待，本节采用主机协调的 CUDA 提交，两种分析分别依赖不同的接口约定。

---

## 9. 结论

GPU B 看到就绪标志后能否读取数据？**可以，前提是协议建立了三项保证。** 标志必须对应本次传输，并在相关数据交付之后更新。消费者必须通过能够约束后续读取的机制观察到本次发布。数据还必须对所有读取线程可见，并保持稳定直到读取结束。

开头的伪代码没有说明这些保证。使用合适的 put-with-signal 和配套等待操作时，API 提供数据与信号之间的关联。分开调用时，程序员需要自行建立这一关联。无论采用哪种方式，A 都要在复用源缓冲区之前确认本地完成。对于重复传输，可以使用新的轮次编号，并配合确认机制或等效的缓冲区所有权协议，防止旧标志或提前覆盖破坏上述条件。

**生产者需要知道何时可以复用缓冲区，消费者需要知道何时可以信任数据。正确的协议必须同时回答这两个问题。**

---

## 参考文献

1. NVIDIA. [CUDA Programming Guide 13.4.2, C++ Language Extensions — Memory Fence Functions][cuda].
2. NVIDIA. [NVSHMEM APIs, Memory Ordering][order].
3. NVIDIA. [NVSHMEM APIs, Signaling Operations][signal].
4. NVIDIA. [NVSHMEM APIs, Point-to-Point Synchronization][wait].
5. NVIDIA. [Using NVSHMEM][using].
6. NVIDIA. [GPUDirect RDMA, Synchronization and Memory Ordering][rdma].

[cuda]: https://docs.nvidia.com/cuda/archive/13.4.2/cuda-programming-guide/05-appendices/cpp-language-extensions.html
[order]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html
[signal]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html
[wait]: https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html
[using]: https://docs.nvidia.com/nvshmem/api/latest/using.html
[rdma]: https://docs.nvidia.com/cuda/gpudirect-rdma/index.html#synchronization-and-memory-ordering
