<h1 align="center">Saulo Duttra</h1>

<p align="center">
  <sub><i>quant finance × systems engineering · from first principles</i></sub><br>
  Rio de Janeiro · 🇧🇷
</p>

---

Construindo em público nas interseções de **quant finance** e **systems engineering**. Cada repo abaixo é uma implementação rigorosa, testada e documentada de um paper canônico ou de uma técnica produção-grade.

## 🪙 Quant trading & derivatives

Quatro projetos que cobrem desde pricing de opções até o tripé canônico
de optimal control de HFT. As referências bibliográficas estão nos READMEs.

### [convexity-lab](https://github.com/sauloduttra/convexity-lab) · `Python`
Black-Scholes-Merton com todos os Greeks até segunda ordem (incluindo a
superfície de Gamma) **+** Heston stochastic volatility via inversão de
Fourier (little-trap form). Monte Carlo com antithetic variates,
solver de IV Newton + Brent.
**21/21 tests · v0.1.0 + v0.2.0**

### [as-market-maker](https://github.com/sauloduttra/as-market-maker) · `Python`
Avellaneda-Stoikov (2008) optimal market making — closed-form HJB com
**Poisson + Hawkes** fill models. Hump shape de Sharpe sobre γ
(otimização interior). Head-to-head Monte Carlo vs baselines:
**Sharpe 17.4 vs 7.5** sob Hawkes (3.3× a vantagem).
**15/15 tests · v0.1.0**

### [almgren-chriss](https://github.com/sauloduttra/almgren-chriss) · `Python`
Almgren-Chriss (2000) optimal execution — closed-form `x_k = X·sinh(κ(T−t_k))/sinh(κT)`.
Replicação da efficient frontier `E[shortfall] vs Std[shortfall]` do
paper. Monte Carlo 5000 paths mostra **AC com 19% menos Std que TWAP**
para o mesmo benchmark de impacto.
**12/12 tests · v0.1.0**

### [ofi-signal](https://github.com/sauloduttra/ofi-signal) · `Python`
Cont-Kukanov-Stoikov (2014) Order Flow Imbalance. Sintetizador de LOB
com latent alpha + regressão head-to-head OFI vs trade-flow.
**R² 0.974 (OFI) vs 0.0003 (TFI) — razão 3261×**, consistente com a
descoberta original do paper na NASDAQ.
**13/13 tests · v0.1.0**

> **O tripé HFT** (`as-market-maker` + `almgren-chriss` + `ofi-signal`)
> cobre os dois problemas de optimal control mais clássicos (market
> making passivo + execução agressiva) **e** a evidência empírica que
> sustenta os pressupostos de ambos.

## ⚙️ Systems & performance

### [lob-engine](https://github.com/sauloduttra/lob-engine) · `C++20`
Limit order book single-threaded com matching engine: price-time
priority, crossing limits que se auto-casam, market orders que andam
por níveis, cancel O(1) via iteradores estáveis de `std::list` em
`unordered_map`. **6.34M ops/s · 158 ns/op · ~11× mais rápido que
Python+sortedcontainers** no mesmo workload de 1M eventos.
**11/11 tests · v0.1.0**

### [mini-blas](https://github.com/sauloduttra/mini-blas) · `C++20 + AVX2`
Cinco versões progressivas de SGEMM, uma técnica adicionada por arquivo:
naive → loop reorder → cache blocking → AVX2 4×16 micro-kernel → OpenMP.
**0.5 GFLOPS → 909 GFLOPS no i9-13900K (1783× speedup)** — bate numpy
sob hybrid 8 P-core + 16 E-core (README explica honestamente por quê).
**4/4 tests · v0.1.0**

## 🌐 Distributed systems

### [raft-py](https://github.com/sauloduttra/raft-py) · `Python`
Implementação do consenso **Raft** (Ongaro 2014, Figura 2 verbatim) com
rede simulada determinística — partição, drop, latência configuráveis.
Testes provam election safety (≤1 líder por termo), log matching
property, recuperação de partição com catch-up automático.
**12/12 tests em 0.08s · v0.1.0**

---

## 📚 Estante de estudo (74 forks)

Repos curados como referência de mercado em 15 categorias —
boilerplates, auth, UI kits, dashboards, billing, BaaS, jobs/queues,
DevOps, observability, AI/LLM, realtime, forms, testing, security e
awesome lists. Ver aba
[Repositories](https://github.com/sauloduttra?tab=repositories).

---

## ⚙️ Stack

```
TypeScript · Next.js · React · Tailwind · shadcn/ui
Node.js · tRPC · Drizzle · PostgreSQL
C++20 (AVX2, FMA, OpenMP) · Python (numpy, scipy, matplotlib)
Docker · GitHub Actions
```

## 📬 Contato

🌐 **Dutra Quantum** — software house · [dutraquantum.click](https://dutraquantum.click)

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sauloduttra&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="github stats" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sauloduttra&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="top languages" />
</p>
