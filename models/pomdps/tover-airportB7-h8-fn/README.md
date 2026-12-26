# 02-airportB7-h8-fn

**Source:** ToVer (airport (file=airportB-7.nm,parameters={'constants': 'DMAX=3,PMAX=3'},horizon=8,learning_method=lsharp_monitor,seed=0)), false negative check of a learned monitor.

**Files:** `model.drn` is the product POMDP (Markov chain x unrolled monitor) that ToVer gives
PAYNT, with 660 states and 19 observations.
`property.props` holds the property: `P>0.35001 [F "goal" || F "condition"]`.
Run: `python ../repro.py .` from this folder (ToVer's settings: AR, bisection_pt, double).

**Question:** Is there an observation sequence of length <= h that the monitor does NOT flag, while P(bad | sequence) > bound?
Horizon h = 8, 18 observation symbols, Markov chain 108 states,
monitor 6 states, PAYNT design space 1e11.

**Answer:** no. The best sequence reaches 0.333317 (PAYNT value
0.333317), against a bound of 0.35 + 1e-5.

**PAYNT:** 436 s inside ToVer; repro: 334 s, 1.14M MDP iterations.

**Why it should be fast:** whether a sequence violates the bound depends only on two things:
the *belief* it leads to (the distribution over hidden states) and the monitor state it ends in.
Only **1665 distinct beliefs** are reachable within the horizon.
Listing every (belief, monitor state) pair settles the question exactly in
**0.011 s**: we did this in Python, and it matches PAYNT's optimum to 6 digits
on the cases PAYNT finishes. So the problem is small, but PAYNT's abstraction refinement needs
millions of iterations. We suspect the quotient MDP bound is very loose here, because its scheduler
can pick a different observation per hidden state, and only refining holes one by one recovers
the information a belief carries.
Smallest of the hard cases, the quickest to iterate on.

`info.json` has the numbers, including a witness sequence that attains the optimum.
