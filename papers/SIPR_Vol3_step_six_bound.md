# Step six, written out

This is the estimate the cell argument needs and does not have. It is recorded so the bench and the spine name the same object.

## Setup

Fix T > 2π, not an ordinate. Let

> δ = 2π / log(T / 2π).

Let h be the mass-one Gaussian of width δ seated at a height γ,

> h(t) = (1 / (δ √(2π))) exp( −(t − γ)² / (2δ²) ).

Its continuation off the real axis is

> h(γ + iw) = h(γ − iw) = h(γ) exp(w² / (2δ²)),

because (iw)² = −w². Therefore

> A(w) = 2 h(γ) exp(w² / (2δ²)),

> Δ(w) = A(w) − 2 h(γ).

## Two envelopes used only as a probe

Seating slack, constant e^{−1/8}, if the Gaussian is not perfectly centered on the ordinate:

> L_atom(w, T) = exp(−1/8) · A(w) for w > 0, and 0 for w = 0.

Far tail, implied constant taken as 1, matching the shape O(δ exp(−1/(8δ²))):

> E_*(T) = δ exp(−1 / (8δ²)).

Neither constant has been certified against the manuscript’s error terms. The bench prints them as envelopes.

## The line that is missing

Let F_near[h] be the prime sum inside the Fourier window of h, and let L[h] be the on-line zero sum against h minus the smooth clock on that cell. The explicit formula arranges

> A(w) = F_near[h] + L[h] + τ[h],

up to the normalization fixed in the volume, with |τ[h]| on the scale of E_*(T) when the cutoff sits many widths past the Gaussian peak in the logarithmic coordinate.

To rule out a fixed w > 0 one needs, from ξ and the primes alone,

> |F_near[h] + L[h]| = o( δ^{−1} exp(w² / (2δ²)) ) as T → ∞.

If that holds, L_atom(w, T) cannot equal a far tail. If it does not hold, the growth of the atom is paid for by the prime side and there is no contradiction.

## What a truncation does not show

The Fourier factor exp(−δ² (log n)² / 2) is still appreciable out to

> n ≈ exp(3 / δ).

A sum stopped at a fixed X is an upper bound on the prime side only when exp(3/δ) ≤ X. For T large, δ → 0 and this fails. The bench flags that case. A partial sum smaller than the atom is then not evidence.

## Status

Open. Theorem 20 would transport a proved bound to P ≡ 0. The bound is not proved.
