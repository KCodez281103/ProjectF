# Track B: quantitative developer

Goal: be application-ready for quant developer roles by September 2027, when most graduate and junior intakes open. Interviews test four things: C++ and systems depth, algorithms, probability and statistics, and one project you can defend in detail.

- **Horizon:** long-term career
- **Target:** application-ready portfolio and interview skills by September 2027
- **Time:** 6 hours a week (Tue 2h, Thu 2h, Fri 1.5h probability, Sun 0.5h review)
- **Languages:** C++20, Python for research and statistics
- **Proof of skill:** low-latency engine with benchmarks, solved-problem log, statistics write-ups

Companion track: [Track A: AI engineer and agents as a service](../track-a-agents/README.md).

## Rules

1. Concepts over syntax. Let AI write the boilerplate; you own the design, the tests and the numbers.
2. Every build ends with a measurable claim: latency in microseconds, throughput, a p-value.
3. Benchmark and test before you optimise.
4. Commit small and often. The history is part of the proof.

## Roadmap

### B1, January to February 2027 (weeks 1 to 8): Modern C++ and the machine

- [ ] **Concepts:** value semantics, RAII, move semantics, templates and concepts, the STL and its costs; CPU caches, cache lines, branch prediction, memory layout, profiling with `perf`.
- [ ] **Maths:** probability foundations (counting, conditional probability, Bayes, expectation, common distributions).
- [ ] **Algorithms:** arrays, hashing, two pointers, sliding window, stacks, binary search. 40 problems.
- [ ] **Milestone:** a cache benchmark (array of structs vs struct of arrays, sequential vs random) with ns-per-element results you can explain.

### B2, March to May (weeks 9 to 21): Concurrency and low latency

- [ ] **Concepts:** the C++ memory model, atomics, acquire and release, lock-free queues, false sharing, memory pools, avoiding allocation and syscalls on the hot path.
- [ ] **Maths:** random variables, variance and covariance, the central limit theorem, Markov chains, classic brainteasers.
- [ ] **Algorithms:** trees, heaps, graphs, intervals, greedy. 60 more problems.
- [ ] **Build:** a single-producer single-consumer ring buffer with p50 and p99 latency, clean under ThreadSanitizer.
- [ ] **Milestone:** most LeetCode mediums in under 30 minutes; ring buffer beats a mutex queue by 5x or more.

### B3, June to August (weeks 22 to 34): Trading systems and statistics

- [ ] **Concepts:** market microstructure, limit order books, market data feeds, networking (sockets, epoll), serialisation, SIMD basics.
- [ ] **Maths:** statistical inference, hypothesis testing, linear regression, time series basics, Monte Carlo simulation.
- [ ] **Algorithms:** dynamic programming, backtracking, union-find. Weekly contests.
- [ ] **Build (flagship):** a limit order book and matching engine replaying market data, under 1 microsecond median per operation, with a simple market-making strategy backtested in Python on its output.
- [ ] **Milestone:** flagship README with benchmarks, design notes and a statistics write-up of the strategy.

### B4, September 2027 onward: Applications and interviews

- [ ] **Prep:** 2 mock interviews a week (one coding, one probability), CV built around the flagship, a target list of 30 firms.
- [ ] **Milestone:** applications submitted from September 2027; review weak topics from the weekly log every Sunday.

## Resources

Start with the items marked core. Links were listed from memory; if one has moved, search its title.

| Resource | Type | Cost | Phase | Why |
| --- | --- | --- | --- | --- |
| [learncpp.com](https://www.learncpp.com) and [cppreference](https://en.cppreference.com) | Tutorial and reference | Free, core | B1 | Modern C++ concepts and the exact rules |
| Effective Modern C++ (Scott Meyers) | Book | Paid | B1 | Move semantics, smart pointers, the traps interviewers ask about |
| [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) (Drepper) | Paper | Free, core | B1 | Caches and memory, the basis of low latency |
| [Performance Analysis and Tuning on Modern CPUs](https://book.easyperf.net/perf_book) (Bakhvalov) | Book | Free, core | B1 to B2 | Profiling and microarchitecture in practice |
| C++ Concurrency in Action, 2nd ed. (Anthony Williams) | Book | Paid, core | B2 | Memory model, atomics, lock-free structures |
| When a Microsecond Is an Eternity (Carl Cook, CppCon 2017) | Talk | Free on YouTube | B2 | How HFT engineers think about latency |
| [LMAX Disruptor paper](https://lmax-exchange.github.io/disruptor/disruptor.html) | Paper | Free | B2 | Classic ring-buffer design |
| Building Low Latency Applications with C++ (Sourav Ghosh, Packt) | Book | Paid, core | B3 | Builds an exchange, order book and trading client end to end |
| Trading and Exchanges (Larry Harris) | Book | Paid | B3 | Market microstructure, the domain behind the code |
| [Harvard Stat 110](https://projects.iq.harvard.edu/stat110) (Joe Blitzstein) | Lectures and book | Free, core | B1 to B2 | Best probability course for intuition |
| A Practical Guide to Quantitative Finance Interviews (Xinfeng Zhou) | Book | Paid, core | B2 to B4 | The standard quant interview problem set |
| Heard on the Street (Timothy Crack) | Book | Paid | B3 to B4 | More interview questions with worked answers |
| Fifty Challenging Problems in Probability (Mosteller) | Book | Cheap | B2 | Short brainteasers for Friday sessions |
| [NeetCode 150](https://neetcode.io/practice) | Problem list | Free, core | B1 to B3 | Pattern-ordered algorithm practice |
| [Competitive Programmer's Handbook](https://cses.fi/book/book.pdf) and [CSES problems](https://cses.fi/problemset/) | Book and problems | Free | B2 to B3 | Deeper algorithms after NeetCode |
| [Google Benchmark](https://github.com/google/benchmark) | Tool | Free | B1 to B3 | Reliable micro-benchmarks |
