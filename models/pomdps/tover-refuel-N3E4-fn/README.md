# 04-refuel-N3E4-fn

**Source:** ToVer (refuel (parameters={'constants': 'N=3,ENERGY=4'},learning_method=lsharp_monitor,smt_behaviour=anytime,seed_from_search=True)), false negative check of a learned monitor.

**Files:** `model.drn` is the product POMDP (Markov chain x unrolled monitor) that ToVer gives
PAYNT, with 1913 states and 23 observations.
`property.props` holds the property: `P>0.35001 [F "goal" || F "condition"]`.
Run: `python ../repro.py .` from this folder (ToVer's settings: AR, bisection_pt, double).

**Question:** Is there an observation sequence of length <= h that the monitor does NOT flag, while P(bad | sequence) > bound?
Horizon h = 10, 72 observation symbols, Markov chain 263 states,
monitor 2 states, PAYNT design space 1e28.

**Answer:** no. The best sequence reaches 0.324790 (PAYNT value
0.324790), against a bound of 0.35 + 1e-5.

**PAYNT:** > 1 h (job timeout) inside ToVer; repro: see repro.log.

**Why it should be fast:** whether a sequence violates the bound depends only on two things:
the *belief* it leads to (the distribution over hidden states) and the monitor state it ends in.
Only **706977 distinct beliefs** are reachable within the horizon.
Listing every (belief, monitor state) pair settles the question exactly in
**8.242 s**: we did this in Python, and it matches PAYNT's optimum to 6 digits
on the cases PAYNT finishes. So the problem is small, but PAYNT's abstraction refinement needs
millions of iterations. We suspect the quotient MDP bound is very loose here, because its scheduler
can pick a different observation per hidden state, and only refining holes one by one recovers
the information a belief carries.
This is the largest belief space of all our benchmarks (707k beliefs), and it is still enumerated in 8 s. The monitor has only 2 states.

`info.json` has the numbers, including a witness sequence that attains the optimum.
