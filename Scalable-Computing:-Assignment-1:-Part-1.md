[[root|Scalable Computing: Assignment 1]]

Journal Article: [Healthor: Heterogeneity-aware Flow Control in DLTs to Increase Performance and Decentralization](https://dl.acm.org/doi/10.1145/3555676)

i. findings/conclusions/contributions that you find valuable
- 1. The description of the mechanisms that lead to centralization of permissionless reputation-based DLTs.
- 2. The work has similarities to the ideas of cognitive networks, but the solution presented in the paper is lightweight and based on metrics that can be calculated easily, no need for training new models at runtime. The authors have taken the right approach by evaluating a simple solution before reaching anything more sophisticated.

ii. tech insights to you
- 1. Reputation-based DLTs are susceptible to centralization because high-end nodes can process and produce trafic at such speeds that lower end nodes are locked out of the consensus mechanism.
- 2. Network failures result in wasted computational and network time, so nodes that wish the best for their neighbours (and themselves) should avoid creating situations in which network failures (dropped packets etc.) are likely to occur. Congestion may result in a node exhausting its memory resources, which may cause it to start swapping to disk wasting disk write resources. High CPU usage could cause system instability, cause the node to crash, or cause errors in the computation.
- 3. DLT systems can be evaluated with simulations. Healthor is evaluated using OMNeT++.

iii. contributions of relevance to scalability
- 1. The idea that high-end nodes in a distributed system should be conscientious and compassionate to their lower spec neighbours in the service of performance and reliability is interesting. We could even take this idea further to consider a distributed collective conscientiousness and compassion towards weaker nodes to avoid errors and wasting resources.
- 2. 


Making distributed ledger technologies permissionless and employing a reputation based system helps to overcome some of the performance and scaling challenges of blockchains, but they introduce a problem: increased centralization. If a small cohort of the network holds the majority of the decision-making power this may invalidate the choice to use a DLT. Is there a way to mitigate the centralization tendency of permissionless reputation-based DLTs while maintaining performance and decentralization?

A problem with Bitcoin is that the presence of massive mining farms renders small scale mining unprofitable, yielding centralization.

Can we scale the number of nodes participating in the distributed consensus mechanism?

Can we scale the number of transaction per second that the network can process?

**heterogeneity-aware**: heterogeneity means that things are different, e.g. nodes having different computational resources is an example of heterogeneity.