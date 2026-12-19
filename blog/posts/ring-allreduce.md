Each of eight accelerators holds a vector. AllReduce adds the vectors element by element and gives every accelerator the full sum. To see why this takes 14 steps on a ring, follow one eighth of the vector.

## Seven steps to sum

Split each vector into eight equal chunks. At each step, every accelerator sends one chunk clockwise and receives another from its neighbor. For the chunk we’re following, each receiver adds its local contribution before forwarding the partial sum. After seven hops, the chunk includes all eight contributions.

The other seven chunks travel at the same time, starting at different positions. Each accelerator now holds one distinct chunk of the final sum. This phase is called **reduce-scatter**.

## Seven steps to share

Each accelerator forwards its completed chunk. The next receiver keeps a copy and forwards it on the next step. Seven steps later, every accelerator has all eight chunks. This is **all-gather**.

## What sets the cost?

For $p$ accelerators and $n$ bytes per vector, each step transfers $n/p$ bytes per link. Assume concurrent sends and receives, uniform bandwidth $\beta$ in bytes per second, startup latency $\alpha$ per step and negligible addition cost. Each phase takes

$$
T_{\mathrm{phase}}=(p-1)\left(\alpha+\frac{n}{p\beta}\right).
$$

Adding both phases gives

$$
T_{\mathrm{ring}}=2(p-1)\alpha+\frac{2(p-1)n}{p\beta}.
$$

Going from eight to sixteen accelerators at fixed vector size increases the bytes sent per accelerator only from $1.75n$ to $1.875n$, but the number of steps jumps from 14 to 30. For small messages, startup latency can dominate. At these two group sizes, recursive halving followed by recursive doubling needs only 6 and 8 steps respectively.

<!-- lang:zh -->

8 个加速器各有一个向量。AllReduce 要把这些向量逐元素相加，再让每个加速器都拿到完整的和。为什么在环上需要 14 步？只看向量的八分之一就能算清楚。

## 前 7 步求和

把每个向量等分成 8 块。每一步，各加速器同时向顺时针方向发送一块数据，并从另一侧接收一块。跟着其中一块走，每到一站，接收方就把本地对应的那一块加进去。经过 7 次传输，这一块就汇集了全部 8 份贡献。

其余 7 块从不同位置出发，同步传输。此时，每个加速器各持有最终结果中不同的一块。这个阶段称为 **Reduce-scatter**。

## 后 7 步分发

每个加速器把已经求和的那一块发给下一站。接收方保留一份副本，下一步再转发出去。再过 7 步，每个加速器都集齐了 8 块结果。这个阶段称为 **All-gather**。

## 通信时间由什么决定？

设有 $p$ 个加速器，每个向量占 $n$ 字节，每条链路每步传输 $n/p$ 字节。假设收发可并行，各链路带宽均为 $\beta$ 字节每秒，每步启动延迟为 $\alpha$，忽略加法开销。每个阶段耗时为

$$
T_{\mathrm{phase}}=(p-1)\left(\alpha+\frac{n}{p\beta}\right).
$$

两个阶段相加，得到

$$
T_{\mathrm{ring}}=2(p-1)\alpha+\frac{2(p-1)n}{p\beta}.
$$

固定向量大小，把加速器数量从 8 增加到 16，每个加速器的发送量仅从 $1.75n$ 增至 $1.875n$，通信步数却从 14 增至 30。消息较小时，启动延迟可能占据大部分通信时间。此时可以考虑先递归减半、再递归倍增，在这两种规模下分别只需 6 步和 8 步。
