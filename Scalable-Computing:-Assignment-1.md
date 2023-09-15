# Single Page Review of Two Peer-reviewed Papers on Scalability of Distributed Ledger Technology


[[part 1|Scalable Computing: Assignment 1: Part 1]]

[[part 2|Scalable Computing: Assignment 1: Part 2]]

[[combined|Scalable Computing: Assignment 1: Combined]]

### Slide Task
Being able to articulate a large complex idea in a very short number of sentences.
The task of distillation takes time and consideration.



### Assignment Questions
i. key findings/conclusions/contributions that **you** think are valuable

ii. tech insights provided to **you**

iii. insights relevant to scalability



## Journal Paper: [A Scalable Multi-Layer PBFT Consensus For Blockchain](https://ieeexplore.ieee.org/document/9279277/)

### Summary
PBFT: Practical Byzantine Fault Tolerance is a fault tolerance mechanism described in a 1999 paper. It tackles situations where many nodes are interacting but some of the nodes are faulty or malicious (Miguel and Liskov 1999). Miguel and Liskov originally used the algorithm to implement a Network File System (NFS) as a demonstration of the algorithm's utility.

They make an assumption about the Byzantine fault model:
> We use a Byzantine failure model, i.e., faulty nodes
> may behave arbitrarily, subject only to the restriction
> mentioned below. We assume independent node failures.
> > ­­— <cite>Miguel and Liskov 1999</cite>

- Node Scalability
How many nodes can the system have while maintaining throughput, correctness, security etc.?
Bitcoin's security and correctness remain strong with increased numbers of nodes, but the computational expense also increases (BitCoin operations consume 0.1% - 0.3% of global electricity). Bitcoin suffers from transaction confirmation latency and low throughput. Adding more nodes does not necessarily increase the number of transactions that can take place.

Bitcoin is a public blockchain. Private blockchains have different requirements for the properties of the ledger and the consensus algorithm so they might use lighter protocols; PBFT, Paxos, Raft.

Some protocols assume that nodes may crash but they don't act arbitrarily, i.e. maliciously.

PBFT has been adopted by IBM and J.P. Morgan for private and consortium chains.

PBFT has a bottleneck in node scalability (how many nodes can participate in the system). The paper introduces a proposed method for improving node scalability of PBFT. The proposition essentially boils down to adding a second layer with subnetworks ensuring the number of connections is not on the order of $N^2$.

#### Single Layer PBFT.

![Screenshot from 2023-09-14 13-40-31](https://github.com/Neimhin/msc/assets/63593371/eae7a4f8-1aeb-43d8-9071-4d7d70f7b6e2)
A client sends a reuest to the networks header node (Replica 0). Replica 0 propogates a pre-prepare message. Nodes that receive pre-prepare messages propogate a prepare message. Nodes that receive prepare messages propogate a commit message. Nodes that receive a commit message reply to Replica 0. The primary node can then check how many nodes replied and thus make a judgement about whether consensus was reached.
Faulty nodes don't follow this protocol, but the system can tolerate a certain number of faulty nodes.
If the system has $3f+1$ replicas then the client must receive at least $f+1$ replies, where $f$ is the number of faulty nodes.


### Assignment Questions
i. key findings/conclusions/contributions that **you** think are valuable

ii. tech insights provided to **you**

iii. insights relevant to scalability

## First Pass Scan of Papers
## Journal Paper: [Blockchian-enabled Federated Learning: A Survey](https://dl.acm.org/doi/10.1145/3524104)
### NON-JOURNAL ARTICLE: Two-layered Blockchain for Federated Learning on Mobile Edge Network
The top layer blockchain is the Global Model Update Chain (GMUC). This chain hosts information about the global consolidated model and is used to federate tasks to the inferior chains, the Local Model Update Chains (LMUC).
```bibtex
﻿
@article{ WOS:000732814400001,
Author = {Peng, Lei and Yang, Zhixiang and Guo, Shaoyong and Qiu, Xuesong and Li,
   Wenjing and Yu, Peng},
Title = {Two-Layered Blockchain Architecture for Federated Learning over Mobile
   Edge Network},
Journal = {IEEE NETWORK},
Year = {2022},
Volume = {36},
Number = {1},
Pages = {45-51},
Month = {JAN-FEB},
Abstract = {Federated learning (FL) is seen as a road towards privacy-preserving
   distributed artificial intelligence (AI) while keeping the raw training
   data on the local device. By leveraging blockchain, this paper puts
   forward a blockchain and FL fusioned framework to manage the security
   and trust issues when applying FL over mobile edge networks. First, a
   two-layered architecture is proposed that consists of two types of
   blockchains: local model update chain (LMUC) assisted by
   device-to-device (D2D) communication and global model update chain
   (GMUC) supporting task sharding. D2D-assisted LMUC is designed to
   chronologically and efficiently record all of the local model training
   results, which can help to form a long-term reputation of local devices.
   The GMUC is proposed to provide both security and efficiency by
   preventing mobile edge computing (MEC) nodes from malfunctioning and
   dividing it into logically-isolated FL task-specific chains. Then, a
   reputation-learning based incentive mechanism is introduced to make the
   participant local devices more trustful with the reward implemented by a
   smart contract. Finally, a case study is given to show that the proposed
   framework performs well in terms of FL learning accuracy and blockchain
   time delay.},
Publisher = {IEEE-INST ELECTRICAL ELECTRONICS ENGINEERS INC},
Address = {445 HOES LANE, PISCATAWAY, NJ 08855-4141 USA},
Type = {Article},
Language = {English},
Affiliation = {Guo, SY (Corresponding Author), Beijing Univ Posts \& Telecommun, State Key Lab Networking \& Switching Technol, Beijing 100876, Peoples R China.
   Peng, Lei; Yang, Zhixiang; Guo, Shaoyong; Qiu, Xuesong; Li, Wenjing; Yu, Peng, Beijing Univ Posts \& Telecommun, State Key Lab Networking \& Switching Technol, Beijing 100876, Peoples R China.},
DOI = {10.1109/MNET.011.2000339},
EarlyAccessDate = {JAN 2021},
ISSN = {0890-8044},
EISSN = {1558-156X},
Keywords = {blockchain; federated learning; security; trustful mobile edge network},
Research-Areas = {Computer Science; Engineering; Telecommunications},
Web-of-Science-Categories  = {Computer Science, Hardware \& Architecture; Computer Science,
   Information Systems; Engineering, Electrical \& Electronic;
   Telecommunications},
Author-Email = {syguo@bupt.edu.cn},
Affiliations = {Beijing University of Posts \& Telecommunications},
Funding-Acknowledgement = {National Key R\&D Program of China {[}2018YFE0205502]},
Funding-Text = {This work was funded by National Key R\&D Program of China
   (2018YFE0205502). (Corresponding author: Shaoyong Guo.)},
Cited-References = {{[}Anonymous], 2018, BISCOTTI LEDGER PRIV.
   Bao XL, 2019, 5TH INTERNATIONAL CONFERENCE ON BIG DATA COMPUTING AND COMMUNICATIONS (BIGCOM 2019), P151, DOI 10.1109/BIGCOM.2019.00030.
   Debbah M., 2018, IEEE GLOB COMM CONF, P1, DOI 10.1109/TCOMM.2019.2956472.
   Doku R, 2019, 2019 IEEE 20TH INTERNATIONAL CONFERENCE ON INFORMATION REUSE AND INTEGRATION FOR DATA SCIENCE (IRI 2019), P184, DOI 10.1109/IRI.2019.00039.
   Kang JW, 2019, IEEE INTERNET THINGS, V6, P4660, DOI 10.1109/JIOT.2018.2875542.
   Kim HG, 2020, IEEE T CIRC SYST VID, V30, P917, DOI {[}10.1109/TCSVT.2019.2898732, 10.1109/bmsb47279.2019.8971903].
   Konecny J., 2016, CORR.
   Majeed U, 2019, P 20 AS PAC NETW OP, P1, DOI DOI 10.23919/APNOMS.2019.8892848.
   Popovski P, 2018, IEEE NETWORK, V32, P16, DOI 10.1109/MNET.2018.1700258.
   Salah K, 2019, IEEE ACCESS, V7, P10127, DOI 10.1109/ACCESS.2018.2890507.
   Sidhu J, 2017, 2017 26TH INTERNATIONAL CONFERENCE ON COMPUTER COMMUNICATION AND NETWORKS (ICCCN 2017).
   Thakkar P, 2018, I S MOD ANAL SIM COM, P264, DOI 10.1109/MASCOTS.2018.00034.
   Zappone A, 2019, IEEE T COMMUN, V67, P7331, DOI 10.1109/TCOMM.2019.2924010.
   Zhang XH, 2019, IEEE ACCESS, V7, P58241, DOI 10.1109/ACCESS.2018.2890736.
   Zhang YR, 2016, J SIGNAL PROCESS SYS, V83, P241, DOI 10.1007/s11265-015-1038-9.},
Number-of-Cited-References = {15},
Times-Cited = {4},
Usage-Count-Last-180-days = {6},
Usage-Count-Since-2013 = {26},
Journal-ISO = {IEEE Netw.},
Doc-Delivery-Number = {1C1UJ},
Web-of-Science-Index = {Science Citation Index Expanded (SCI-EXPANDED)},
Unique-ID = {WOS:000732814400001},
DA = {2023-09-14},
}
```

## NON-JOURNAL ARTICLE: CycLedger: A Scalable and Secure Parallel Protocol for Distributed Ledger via Sharding
```bibtex
﻿
@article{ WOS:000732814400001,
Author = {Peng, Lei and Yang, Zhixiang and Guo, Shaoyong and Qiu, Xuesong and Li,
   Wenjing and Yu, Peng},
Title = {Two-Layered Blockchain Architecture for Federated Learning over Mobile
   Edge Network},
Journal = {IEEE NETWORK},
Year = {2022},
Volume = {36},
Number = {1},
Pages = {45-51},
Month = {JAN-FEB},
Abstract = {Federated learning (FL) is seen as a road towards privacy-preserving
   distributed artificial intelligence (AI) while keeping the raw training
   data on the local device. By leveraging blockchain, this paper puts
   forward a blockchain and FL fusioned framework to manage the security
   and trust issues when applying FL over mobile edge networks. First, a
   two-layered architecture is proposed that consists of two types of
   blockchains: local model update chain (LMUC) assisted by
   device-to-device (D2D) communication and global model update chain
   (GMUC) supporting task sharding. D2D-assisted LMUC is designed to
   chronologically and efficiently record all of the local model training
   results, which can help to form a long-term reputation of local devices.
   The GMUC is proposed to provide both security and efficiency by
   preventing mobile edge computing (MEC) nodes from malfunctioning and
   dividing it into logically-isolated FL task-specific chains. Then, a
   reputationn Systems; Engineering, Electrical \& Electronic;
   Telecommunications},
Author-Email = {syguo@bupt.edu.cn},
Affiliations = {Beijing University of Posts \& Telecommunications},
Funding-Acknowledgement = {National Key R\&D Program of China {[}2018YFE0205502]},
Funding-Text = {This work was funded by National Key R\&D Program of China
   (2018YFE0205502). (Corresponding author: Shaoyong Guo.)},
Cited-References = {{[}Anonymous], 2018, BISCOTTI LEDGER PRIV.
   Bao XL, 2019, 5TH INTERNATIONAL CONFERENCE ON BIG DATA COMPUTING AND COMMUNICATIONS (BIGCOM 2019), P151, DOI 10.1109/BIGCOM.2019.00030.
   Debbah M., 2018, IEEE GLOB COMM CONF, P1, DOI 10.1109/TCOMM.2019.2956472.
   Doku R, 2019, 2019 IEEE 20TH INTERNATIONAL CONFERENCE ON INFORMATION REUSE AND INTEGRATION FOR DATA SCIENCE (IRI 2019), P184, DOI 10.1109/IRI.2019.00039.
   Kang JW, 2019, IEEE INTERNET THINGS, V6, P4660, DOI 10.1109/JIOT.2018.2875542.
   Kim HG, 2020, IEEE T CIRC SYST VID, V30, P917, DOI {[}10.1109/TCSVT.2019.2898732, 10.1109/bmsb47279.2019.8971903].
   Konecny J., 2016, CORR.
   Majeed U, 2019, P 20 AS PAC NETW OP, P1, DOI DOI 10.23919/APNOMS.2019.8892848.
   Popovski P, 2018, IEEE NETWORK, V32, P16, DOI 10.1109/MNET.2018.1700258.
   Salah K, 2019, IEEE ACCESS, V7, P10127, DOI 10.1109/ACCESS.2018.2890507.
   Sidhu J, 2017, 2017 26TH INTERNATIONAL CONFERENCE ON COMPUTER COMMUNICATION AND NETWORKS (ICCCN 2017).
   Thakkar P, 2018, I S MOD ANAL SIM COM, P264, DOI 10.1109/MASCOTS.2018.00034.
   Zappone A, 2019, IEEE T COMMUN, V67, P7331, DOI 10.1109/TCOMM.2019.2924010.
   Zhang XH, 2019, IEEE ACCESS, V7, P58241, DOI 10.1109/ACCESS.2018.2890736.
   Zhang YR, 2016, J SIGNAL PROCESS SYS, V83, P241, DOI 10.1007/s11265-015-1038-9.},
Number-of-Cited-References = {15},
Times-Cited = {4},
Usage-Count-Last-180-days = {6},
Usage-Count-Since-2013 = {26},
Journal-ISO = {IEEE Netw.},
Doc-Delivery-Number = {1C1UJ},
Web-of-Science-Index = {Science Citation Index Expanded (SCI-EXPANDED)},
Unique-ID = {WOS:000732814400001},
DA = {2023-09-14},
}
```-learning based incentive mechanism is introduced to make the
   participant local devices more trustful with the reward implemented by a
   smart contract. Finally, a case study is given to show that the proposed
   framework performs well in terms of FL learning accuracy and blockchain
   time delay.},
Publisher = {IEEE-INST ELECTRICAL ELECTRONICS ENGINEERS INC},
Address = {445 HOES LANE, PISCATAWAY, NJ 08855-4141 USA},
Type = {Article},
Language = {English},
Affiliation = {Guo, SY (Corresponding Author), Beijing Univ Posts \& Telecommun, State Key Lab Networking \& Switching Technol, Beijing 100876, Peoples R China.
   Peng, Lei; Yang, Zhixiang; Guo, Shaoyong; Qiu, Xuesong; Li, Wenjing; Yu, Peng, Beijing Univ Posts \& Telecommun, State Key Lab Networking \& Switching Technol, Beijing 100876, Peoples R China.},
DOI = {10.1109/MNET.011.2000339},
EarlyAccessDate = {JAN 2021},
ISSN = {0890-8044},
EISSN = {1558-156X},
Keywords = {blockchain; federated learning; security; trustful mobile edge network},
Research-Areas = {Computer Science; Engineering; Telecommunications},
Web-of-Science-Categories  = {Computer Science, Hardware \& Architecture; Computer Science,
   Information Systems; Engineering, Electrical \& Electronic;
   Telecommunications},
Author-Email = {syguo@bupt.edu.cn},
Affiliations = {Beijing University of Posts \& Telecommunications},
Funding-Acknowledgement = {National Key R\&D Program of China {[}2018YFE0205502]},
Funding-Text = {This work was funded by National Key R\&D Program of China
   (2018YFE0205502). (Corresponding author: Shaoyong Guo.)},
Cited-References = {{[}Anonymous], 2018, BISCOTTI LEDGER PRIV.
   Bao XL, 2019, 5TH INTERNATIONAL CONFERENCE ON BIG DATA COMPUTING AND COMMUNICATIONS (BIGCOM 2019), P151, DOI 10.1109/BIGCOM.2019.00030.
   Debbah M., 2018, IEEE GLOB COMM CONF, P1, DOI 10.1109/TCOMM.2019.2956472.
   Doku R, 2019, 2019 IEEE 20TH INTERNATIONAL CONFERENCE ON INFORMATION REUSE AND INTEGRATION FOR DATA SCIENCE (IRI 2019), P184, DOI 10.1109/IRI.2019.00039.
   Kang JW, 2019, IEEE INTERNET THINGS, V6, P4660, DOI 10.1109/JIOT.2018.2875542.
   Kim HG, 2020, IEEE T CIRC SYST VID, V30, P917, DOI {[}10.1109/TCSVT.2019.2898732, 10.1109/bmsb47279.2019.8971903].
   Konecny J., 2016, CORR.
   Majeed U, 2019, P 20 AS PAC NETW OP, P1, DOI DOI 10.23919/APNOMS.2019.8892848.
   Popovski P, 2018, IEEE NETWORK, V32, P16, DOI 10.1109/MNET.2018.1700258.
   Salah K, 2019, IEEE ACCESS, V7, P10127, DOI 10.1109/ACCESS.2018.2890507.
   Sidhu J, 2017, 2017 26TH INTERNATIONAL CONFERENCE ON COMPUTER COMMUNICATION AND NETWORKS (ICCCN 2017).
   Thakkar P, 2018, I S MOD ANAL SIM COM, P264, DOI 10.1109/MASCOTS.2018.00034.
   Zappone A, 2019, IEEE T COMMUN, V67, P7331, DOI 10.1109/TCOMM.2019.2924010.
   Zhang XH, 2019, IEEE ACCESS, V7, P58241, DOI 10.1109/ACCESS.2018.2890736.
   Zhang YR, 2016, J SIGNAL PROCESS SYS, V83, P241, DOI 10.1007/s11265-015-1038-9.},
Number-of-Cited-References = {15},
Times-Cited = {4},
Usage-Count-Last-180-days = {6},
Usage-Count-Since-2013 = {26},
Journal-ISO = {IEEE Netw.},
Doc-Delivery-Number = {1C1UJ},
Web-of-Science-Index = {Science Citation Index Expanded (SCI-EXPANDED)},
Unique-ID = {WOS:000732814400001},
DA = {2023-09-14},
}
```

## Journal Paper: [MSTDB: A Hybrid Storage-Empowered Scalable Semantic Blockchain Database](https://ieeexplore.ieee.org/document/9942353)

### Summary of "MSTDB: A Hybrid Storage-Empowered
Scalable Semantic Blockchain Database"

Scalability issue: query blockchain databases. Tradeoff between scalability and security. Can make very secure if all data is in the blocks, but then it is not scalable. Can make more scalable by storing data off-chain, but then is not as secure.

Bitcoin provides limited query APIs, getBlockByHash, getBlockByNum).
Aim: "to build a semantic query layer on the top of a hybrid blockchain storage."
Plan: store bulk of data off-chain, but maintain index and semantic meta data on chain.

IS: index structure.

## Assignment Questions
i. key findings/conclusions/contributions that you think are valuable
> 1. The authors propose a handcrafted document embedding, inspired by (and incorporating) TF-IDF, to represent keywords in the document. While the rationale for each component is clear, the algorithm contains magic numbers and a composition that is not well motivated. However they demonstrate experimentally that the embedding is useful, leaving some work to figure out why.

ii. tech insights provided to you
> 1. Some weaknesses of TF-IDF
> 2. Vector Commitments, allow for proving that an item is in a specific posititon in a vector without revealing anything else about the vector.
> 3. Divorcing index structure from the underlying database implementation allows the system to support multiple storage media. Tradeoff between optimisation and flexibility. System is intended to be generically useful, so the precise conditions of operation aren't known. This can be viewed as a boon for scalability because if the system is deployed globally, then regional nodes can make use of the most sensible storage medium for its particular circumstances.

iii. insights relevant to scalability
> 1. Implementing better scalability of a particular functionality (in this case semantic queries) requires the design and deployment of a completely new blockchain system. The lack of compatibility between established blockchains and new blockchains with improved performance is itself a hindrance to scalability, because of the economic/political/emotional dilemmas it creates. This is not the case in computer networking, where layers of the technology stack can be upgraded/changed independently of each other.
> 2.  Hybrid on-chain and off-chain storage. MSTDB makes use of IPFS as a bulk data store, but preprocesses that data and stores index information in the blockchain.
> 3.


