# 05-icy-h40-fp

**Source:** ToVer (icy-driving (horizon=40,learning_method=lsharp_monitor,smt_behaviour=anytime,seed_from_search=True)), false positive check of a learned monitor.

**Files:** `model.drn` is the product POMDP (Markov chain x unrolled monitor) that ToVer gives
PAYNT, with 783 states and 44 observations.
`property.props` holds the property: `P>0.90001 [F "stop" || F "condition"]`.
Run: `python ../repro.py .` from this folder (ToVer's settings: AR, bisection_pt, double).

**Question:** Is there an observation sequence of length <= h that the monitor flags, while P(bad | sequence) < bound?  (encoded as P(stop | ...) > 1 - bound)
Horizon h = 40, 2 observation symbols, Markov chain 27 states,
monitor 1 states, PAYNT design space 1e19.

**Answer:** no. The best sequence reaches 0.100000 (PAYNT value
0.900000), against a bound of 0.09999999999999998 + 1e-5.

**PAYNT:** > 1 h (job timeout) inside ToVer; repro: see repro.log.

**Why it should be fast:** whether a sequence violates the bound depends only on two things:
the *belief* it leads to (the distribution over hidden states) and the monitor state it ends in.
Only **821 distinct beliefs** are reachable within the horizon.
Listing every (belief, monitor state) pair settles the question exactly in
**0.011 s**: we did this in Python, and it matches PAYNT's optimum to 6 digits
on the cases PAYNT finishes. So the problem is small, but PAYNT's abstraction refinement needs
millions of iterations. We suspect the quotient MDP bound is very loose here, because its scheduler
can pick a different observation per hidden state, and only refining holes one by one recovers
the information a belief carries.
The monitor is a single always-alarm state. The optimum is exactly at the bound (0.9 vs 0.90001): many traces reach exactly 0.9, so bounds that are 'almost tight' can never separate them. Only 821 beliefs exist in total.

`info.json` has the numbers, including a witness sequence that attains the optimum.
