<h1 align="center">Saulo Duttra</h1>

<p align="center">
  <sub><i>"trabalho pra caralho"</i></sub><br>
  Rio de Janeiro · 🇧🇷
</p>

---

Construindo em público quatro pilares ortogonais — quant em derivativos,
microestrutura, consenso distribuído e HPC.

## 🛠 Projetos autorais

### [convexity-lab](https://github.com/sauloduttra/convexity-lab) · `Python`
Option pricing toolkit: Black-Scholes-Merton com todos os Greeks até segunda
ordem (incluindo a superfície de Gamma) **+** Heston stochastic volatility via
inversão de Fourier (little-trap form). Monte Carlo com antithetic variates,
solver de IV Newton + Brent, 21 testes provando degeneração BSM e log-matching.

`BSM` `Heston` `Fourier inversion` `21/21 tests` `v0.2.0`

### [lob-engine](https://github.com/sauloduttra/lob-engine) · `C++20`
Limit order book single-threaded com matching engine: price-time priority,
crossing limits que se auto-casam, market orders que andam por níveis,
cancel O(1) via iteradores estáveis de `std::list` em `unordered_map`.
**6.34M ops/s · 158 ns/op · ~11× mais rápido que Python+sortedcontainers** no
mesmo workload de 1M eventos.

`C++20` `matching engine` `6.34M ops/s` `11/11 tests` `v0.1.0`

### [raft-py](https://github.com/sauloduttra/raft-py) · `Python`
Implementação do consenso **Raft** (Ongaro 2014, Figura 2 verbatim) com rede
simulada determinística — partição, drop, latência configuráveis. Testes
provam election safety (≤ 1 líder por termo), log matching property,
recuperação de partição com catch-up automático. **12/12 testes em 0.08s.**

`distributed` `Raft` `consensus` `simulated network` `12/12 tests` `v0.1.0`

### [mini-blas](https://github.com/sauloduttra/mini-blas) · `C++20 + AVX2`
SGEMM em cinco versões progressivas, uma técnica adicionada por arquivo:
naive → loop reorder (ikj) → cache blocking → AVX2 4×16 micro-kernel → OpenMP.
**0.5 GFLOPS → 909 GFLOPS no i9-13900K (1783× speedup).** Bate numpy/OpenBLAS
no mesmo hardware (README explica honestamente por quê: scheduling de threads
em arquitetura híbrida P+E, não superioridade do kernel).

`HPC` `AVX2` `FMA` `cache blocking` `OpenMP` `909 GFLOPS` `v0.1.0`

---

## 📚 Estante de estudo

74 repos curados como referência de mercado em 15 categorias — boilerplates,
auth, UI kits, dashboards, billing, BaaS, jobs/queues, DevOps, observability,
AI/LLM, realtime, forms, testing, security e awesome lists.
Aba [Repositories](https://github.com/sauloduttra?tab=repositories).

---

## ⚙️ Stack que tô trabalhando

```
TypeScript · Next.js · React · Tailwind · shadcn/ui
Node.js · tRPC · Drizzle · PostgreSQL
C++ (AVX2, OpenMP) · Python (numpy, scipy)
Docker · GitHub Actions
```

## 📬 Contato

<!-- preencher conforme quiser -->
- 📧 _em breve_
- 💼 _em breve_
- 🌐 _em breve_

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sauloduttra&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="github stats" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sauloduttra&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="top languages" />
</p>
