
# 🔐 On-the-Fly Secure Computation Papers & Implementations

This repository serves as a **comprehensive index of papers, protocols, and open-source implementations** related to *on-the-fly secure computation* — a cryptographic paradigm that allows multiple parties, each holding private inputs, to compute the output of a joint function **without revealing anything else**.

In contrast to traditional secure computation, which typically requires multiple rounds of interaction or trusted setup assumptions, **on-the-fly secure computation** enables the parties to obtain additive shares of the output **in a single round**.
This minimal-interaction model is highly attractive for real-world deployment, enabling scalable privacy-preserving computation in distributed and Internet-scale systems.

However, constructing general on-the-fly secure computation protocols has long relied on **spooky encryption** — a strong but largely impractical primitive with few efficient implementations.
This repository collects research efforts that **aim to understand, extend, or eliminate** this dependency, spanning both theoretical and applied advances in secure computation, function secret sharing, and homomorphic encryption.

### 📚 Contents

* Peer-reviewed and preprint **papers** on on-the-fly secure computation and related primitives
* **Implementations** and open-source prototypes demonstrating single-round secure computation protocols
* References to **cryptographic frameworks** and **libraries** that integrate or extend these concepts

### 🎯 Purpose

This project does not introduce new protocols or implementations.
Its purpose is to **centralize academic and practical resources** for the community — serving as an entry point for researchers, students, and developers interested in exploring the design, theory, and applications of on-the-fly secure computation.

## 1. Function secret sharing (FSS)
A Function Secret Sharing (FSS) scheme is a pair of algorithms ($\text{Gen}$, $\text{Eval}$). 
$\text{Gen}$ splits a function $g$ into two function shares ($g_0$, $g_1$) and $\text{Eval}$ takes as input $b \in \{0, 1\}$, function share $g_b$ and input $x$ and returns $g_b (x)$. 
The correctness property of an FSS scheme requires that $\mathbf{g_0 (x) + g_1 (x) = g(x)}$ for all $x$. 
The security property requires that each function share $g_b$ hides the function $g$.

### papers
- [Function Secret Sharing for Mixed-Mode and Fixed-Point Secure Computation](https://eprint.iacr.org/2020/1392.pdf)
- [Function Secret Sharing: Improvements and Extensions](https://eprint.iacr.org/2018/707.pdf)
- [Secure Computation with Preprocessing via Function Secret Sharing](https://eprint.iacr.org/2019/1095.pdf)
- [Function Secret Sharing](https://www.iacr.org/archive/eurocrypt2015/90560300/90560300.pdf)
-[ LLAMA: A Low Latency Math Library for Secure Inference](https://eprint.iacr.org/2022/793.pdf)

### libraries
- [fss](https://github.com/myl7/fss): Function secret sharing (FSS) primitives including distributed point functions (DPF) and distributed comparison functions (DCF)

- [EzPC/FSS](https://github.com/mpc-msri/EzPC/tree/master/FSS): Implementation of protocols from the paper LLAMA.

