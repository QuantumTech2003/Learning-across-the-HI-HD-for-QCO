# Learning-across-the-HI-HD-for-QCO

Quantum compilers separate hardware-independent (HI) circuit rewriting from hardware-
dependent (HD) layout and routing, and connect the two with a fixed, hand-written schedule.
We study cross-boundary learning: a reinforcement-learning (RL) agent whose single action
space exposes HI and HD passes as undifferentiated choices. The policy is never told which
family an action belongs to, so whether, when and how often to cross the boundary must
be discovered from reward alone. Three proximal-policy-optimisation agents (HI-only, HD-
only, joint) share one dual-graph graph-neural-network actor–critic, hyper-parameters, initial
weights and circuit stream and differ only in the action mask; a shield checks functional
equivalence and coupling compliance after every state-changing action. Because actions are
whole-circuit passes, each agent trains quickly RL-HI(5.7 min), RL-HD(5.4 min) and RL-
Joint(10.3 min), which makes a controlled study over ten training seeds, held-out circuits,
unseen topologies and drifted or real-snapshot calibrations practical. Four findings emerge.
(i) Cross-boundary learning pays: jointly exposing both families improves the composite score
by 2.15 over the HI-only agent and 1.15 over the HD-only agent in every seed, and by 0.33
(95% CI 0.31–0.35) over calibration-aware Qiskit level 3, in every seed. (ii) Most of this
benefit comes from combining the families: a decoupled HI-then-HD composition of the two
specialised agents already recovers 98% of the joint agent’s gain over the best specialist, and
adaptive interleaving adds a small, inconclusive 0.021 (−0.002 to 0.045). (iii) What the agent
discovers can be carried out of the agent. Appending the learned step, HI rewriting after
routing, to the output of Qiskit raises its composite score from 3.018 to 3.329, and a fixed
schedule read off the agent’s trajectories reaches 3.389. Both are products of cross-boundary
learning, transplanted into a classical pipeline and into a fixed schedule; they are not rivals
that beat the agent, and the agent is what exposed the structure they use. (iv) A 424-instance
study shows that per-instance choice among such fixed schedules offers under 2% headroom
for this small, stage-constrained action set, so here the main role of RL is to discover cross-
boundary structure. Decoupled optimisation of richer pass sets is the natural next test. All
evaluated circuits were functionally equivalent and coupling-compliant.
