**Prerequisites:** [[Fundamental Theorem of Statistical Learning]]

## Theoretical Background

[[Fundamental Theorem of Statistical Learning]]에 의하면 어떤 가설 집합 $H$에 대해서도 다음과 같은 bounding 이 성립한다.

```telescope
let fix X : Type
let fix D : Measure(X × Bool) where IsProbabilityMeasure(D)
let fix H : Set(X -> Bool)
let fix e : R where e > 0
let fix m : N where m >= 1
# ghost sample: on 2m points, H acts like only Growth(H, 2m) functions
Prob[S ~ D^m](not Representative(S, H, D, e))
  <= 4 * Growth(H, 2 * m) * exp(-e^2 * m / 8) by ? # Vapnik and Chervonenkis 1971; UML Theorem 6.11
```

그러므로 $\mathrm{Growth}(H, 2m)$이 지수 이상의 속도로 증가한다면 우변은 $0$으로 수렴하지 않지만, 그렇지 않다면 우변이 $0$으로 수렴하므로 학습이 가능하다.

한편 Sauer's lemma에 의하면:

```telescope
Growth(H, m) <= sum[i in 0...m](choose(m, n)) # mCn
```

가 성립한다.

## Growth Functions

아래 그래프는 몇 가지 이진 분류 가설 집합에 대한 growth function을 나타낸 것이다. 이때 $y$축이 로그 스케일로 되어 있다는 점에 주의하라. 만약 $Growth(H, m) = 2^m$이면 이는 $H$가 어떤 $C\ where\ |C| = m$을 shatter 한다는 것을 의미한다. 따라서 그렇게 되도록 하는 가장 큰 $m$의 값이 $VCDim(H)$이며, 그래프에는 점으로 표시되어 있다.

![[GorwthFunction.png]]

다른 가정이 없을 때 growth function의 값이 빠르게 증가할 수록 같은 수준의 정확도를 달성하려면 더 많은 sample이 필요해진다는 점을 고려하자. 그래프로 볼 수 있듯 1차원 경계값 모델은 비교적 적은 sample로도 학습이 가능하지만 4차원 halfspace는 그보다 데이터가 훨씬 많이 필요하다. 

## Sauer's Lemma

이제 Sauer's Lemma가 growth function에 대해 얼마나 정확한 bounding을 제공하는지 살펴보자. 

![[Sauer's Lemma.png]]

표에서 볼 수 있듯 halfspace의 경우 꽤 정확한 반면 finite class에 경우 다소 부정확하다.

## Visaulization Code
*Written by Claude*

```python
"""
Growth functions tau_H(m) vs sample size m, for several hypothesis classes
(Shalev-Shwartz & Ben-David, "Understanding Machine Learning", ch. 6).

    tau_H(m) = max_{C subset X, |C| = m} |H_C|

VCdim(H) = largest m with tau_H(m) = 2^m, i.e. the last point where the
growth curve still sits on the 2^m line. Sauer's lemma: if VCdim(H) = d then
tau_H(m) <= sum_{i=0}^{d} C(m, i)   (polynomial, ~ m^d, instead of 2^m).

Run:  python growth_functions.py [outdir]
"""
import sys, os, itertools
from math import comb
import numpy as np
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.ticker import FuncFormatter, MultipleLocator

# ----------------------------------------------------------------------------
# Exact growth functions
# ----------------------------------------------------------------------------
def tau_thresholds(m):            # h_a(x) = 1[x < a] on R           VCdim 1
    return m + 1

def tau_intervals(m):             # h_{a,b}(x) = 1[a <= x <= b] on R  VCdim 2
    return comb(m + 1, 2) + 1      # choose 2 of m+1 gaps, plus the empty labeling

def tau_halfspaces(d):            # sign(<w,x> + b) on R^d          VCdim d+1
    def tau(m):                    # Cover (1965), points in general position
        return 1 if m == 0 else 2 * sum(comb(m - 1, i) for i in range(d + 1))
    return tau

def tau_finite(k):                # |H| = k, a class attaining min(2^m, k)
    return lambda m: min(2 ** m, k)   # VCdim = floor(log2 k)

def sauer(d):
    return lambda m: sum(comb(m, i) for i in range(d + 1))

def vcdim_from_tau(tau, m_max=200):
    d = 0
    for m in range(m_max + 1):
        if tau(m) == 2 ** m:
            d = m
        else:
            break
    return d

CLASSES = [  # (label, tau, colour)  -- fixed categorical order
    ("Thresholds on ℝ",        tau_thresholds,    "#257de0"),
    ("Intervals on ℝ",         tau_intervals,     "#f47230"),
    ("Halfspaces in ℝ²",       tau_halfspaces(2), "#00b894"),
    ("Halfspaces in ℝ⁴",       tau_halfspaces(4), "#6a4ce2"),
    ("Finite class, |H|=1000", tau_finite(1000),  "#ec4647"),
]
INK, INK2, GRID = "#191919", "#666666", "#e6e6e6"

# ----------------------------------------------------------------------------
# Brute-force checks of the closed forms (small m)
# ----------------------------------------------------------------------------
def brute_thresholds(m):
    xs = np.arange(m)
    return len({tuple(xs < a) for a in np.arange(-0.5, m + 0.5)})

def brute_intervals(m):
    xs = np.arange(m); cuts = np.arange(-0.5, m + 0.5)
    pats = {tuple((xs >= a) & (xs <= b)) for a in cuts for b in cuts}
    return len(pats | {tuple([False] * m)})

def brute_halfspaces_2d(m, seed=0):
    """Count linear dichotomies of m random points in R^2 by sweeping every
    critical direction (normals to point pairs, perturbed both ways)."""
    P = np.random.default_rng(seed).normal(size=(m, 2))
    angles = [0.0]
    for i, j in itertools.combinations(range(m), 2):
        v = P[j] - P[i]
        base = np.arctan2(v[1], v[0]) + np.pi / 2
        angles += [base + e for e in (-1e-6, 1e-6, np.pi - 1e-6, np.pi + 1e-6)]
    pats = set()
    for t in angles:
        order = np.argsort(P @ np.array([np.cos(t), np.sin(t)]))
        for k in range(m + 1):
            lab = np.zeros(m, bool); lab[order[k:]] = True
            pats.add(tuple(lab)); pats.add(tuple(~lab))
    return len(pats)

def run_checks():
    for m in range(0, 11):
        assert brute_thresholds(m) == tau_thresholds(m), m
        assert brute_intervals(m) == tau_intervals(m), m
    for m in range(1, 11):
        assert brute_halfspaces_2d(m) == tau_halfspaces(2)(m), m
    print("brute-force checks passed (thresholds, intervals m<=10; halfspaces R^2 m<=10)")

# ----------------------------------------------------------------------------
# Plotting
# ----------------------------------------------------------------------------
def style(ax):
    ax.set_yscale("log", base=2)
    ax.yaxis.set_major_formatter(FuncFormatter(lambda y, _: f"$2^{{{int(round(np.log2(y)))}}}$"))
    ax.grid(True, color=GRID, lw=0.8); ax.set_axisbelow(True)
    for s in ("top", "right"): ax.spines[s].set_visible(False)
    for s in ("left", "bottom"): ax.spines[s].set_color(INK2)
    ax.tick_params(colors=INK2, labelsize=9)

LABEL_DY = {"Finite class, |H|=1000": 9, "Halfspaces in ℝ²": 0, "Intervals on ℝ": -9}  # de-collide end labels

def fig_overview(path, M=30):
    ms = np.arange(M + 1)
    fig, ax = plt.subplots(figsize=(9, 6), dpi=150)
    style(ax)
    ax.plot(ms, [2.0 ** m for m in ms], ls="--", lw=2, color=INK, label="$2^m$ (shatter everything)")
    for name, tau, c in CLASSES:
        d = vcdim_from_tau(tau)
        ax.plot(ms, [tau(m) for m in ms], lw=2, color=c, label=f"{name}  (VCdim {d})")
        ax.plot([d], [2.0 ** d], "o", ms=9, color=c, mec="white", mew=2, zorder=5)
        ax.annotate(f"{name}", (M, tau(M)), xytext=(6, LABEL_DY.get(name, 0)),
                    textcoords="offset points", va="center", fontsize=9, color=INK)
    ax.set_xlim(0, M); ax.set_ylim(1, 2.0 ** M * 1.5)
    ax.yaxis.set_major_locator(matplotlib.ticker.LogLocator(base=2, subs=[1.0], numticks=20))
    ax.set_xlabel("sample size  m = |C|", color=INK)
    ax.set_ylabel("growth function  $\\tau_H(m)$  (log₂ scale)", color=INK)
    ax.set_title("Growth function vs sample size. Dot = VCdim: the last m where $\\tau_H(m)=2^m$",
                 fontsize=11, color=INK, loc="left")
    ax.legend(loc="upper left", frameon=False, fontsize=9)
    fig.subplots_adjust(right=0.78)
    fig.savefig(path, bbox_inches="tight"); plt.close(fig)

def fig_panels(path, M=30):
    ms = np.arange(M + 1)
    fig, axes = plt.subplots(2, 3, figsize=(13, 7.5), dpi=150, sharex=True)
    for ax, (name, tau, c) in zip(axes.flat, CLASSES):
        style(ax)
        d = vcdim_from_tau(tau)
        two, t, sb = [2.0 ** m for m in ms], [tau(m) for m in ms], [sauer(d)(m) for m in ms]
        ax.fill_between(ms, t, two, where=ms >= d, color=c, alpha=0.10, lw=0)
        ax.plot(ms, two, ls="--", lw=1.5, color=INK, label="$2^m$")
        ax.plot(ms, sb, ls=":", lw=2, color=INK2, label=f"Sauer bound  Σ_(i≤{d}) C(m,i)")
        ax.plot(ms, t, lw=2, color=c, label="$\\tau_H(m)$")
        ax.axvline(d, color=c, lw=1, alpha=0.6)
        ax.plot([d], [2.0 ** d], "o", ms=8, color=c, mec="white", mew=2, zorder=5)
        ax.set_title(f"{name}   VCdim = {d}", fontsize=10, color=INK, loc="left")
        ax.legend(loc="upper left", frameon=False, fontsize=8)
        ax.set_ylim(1, 2.0 ** M * 1.5)
        ax.yaxis.set_major_locator(matplotlib.ticker.LogLocator(base=2, subs=[1.0], numticks=7))
    # last panel: ratio tau/2^m, all classes
    ax = axes.flat[-1]; style(ax)
    for name, tau, c in CLASSES:
        d = vcdim_from_tau(tau)
        ax.plot(ms, [tau(m) / 2.0 ** m for m in ms], lw=2, color=c, label=f"{name} (d={d})")
        ax.plot([d], [1], "o", ms=7, color=c, mec="white", mew=1.5, zorder=5)
    ax.set_ylim(2.0 ** -30, 2)
    ax.yaxis.set_major_locator(matplotlib.ticker.LogLocator(base=2, subs=[1.0], numticks=7))
    ax.set_title("Fraction of labelings realised, $\\tau_H(m)/2^m$", fontsize=10, color=INK, loc="left")
    ax.legend(loc="lower left", frameon=False, fontsize=7.5)
    for ax in axes[-1]: ax.set_xlabel("sample size m", color=INK)
    for ax in axes[:, 0]: ax.set_ylabel("$\\tau_H(m)$ (log₂)", color=INK)
    fig.suptitle("Growth function, $2^m$ and Sauer's bound per class (shaded: labelings the class cannot realise)",
                 x=0.01, ha="left", fontsize=12, color=INK)
    fig.tight_layout(); fig.savefig(path, bbox_inches="tight"); plt.close(fig)

if __name__ == "__main__":
    out = sys.argv[1] if len(sys.argv) > 1 else "."
    os.makedirs(out, exist_ok=True)
    run_checks()
    print(f"{'m':>3} " + " ".join(f"{n[:14]:>15}" for n, _, _ in CLASSES) + f"{'2^m':>12}")
    for m in range(0, 13):
        print(f"{m:>3} " + " ".join(f"{t(m):>15}" for _, t, _ in CLASSES) + f"{2**m:>12}")
    fig_overview(os.path.join(out, "growth_overview.png"))
    fig_panels(os.path.join(out, "growth_panels.png"))
    print("saved figures to", out)
```