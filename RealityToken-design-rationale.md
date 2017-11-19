
## Subjective consensus protocols for oracle solutions

Here I am giving a design rationale for a very decentralized oracle system providing real-world information for blockchain applications. The design is built with the ideas of subjectivocracy in mind by introducing RealityTokens. Basically, in a subjectivocracy oracle system any oracle service can provide information and write it into the blockchain. If this information is incorrect in one's own subjective perspective, one can fork the blockchain and introduce his own subjective information to the system in the fork. Hence one RealityToken branch will always contain the subjectively correct information. But customers will only value the specific RealityToken branch, which has "truthful" information from their perspective. These basic ideas of subjectivocracy are modified and used in this design rationale to construct a stable, reliable and user-friendly oracle solution. It will allow us to build many useful applications: all kind of derivatives, securities, insurances, and information markets. The power of subjectivocracy is that its process is very decentralized, secure and well suited for information oracles. Also, this system does not force anybody into a particular system.

The general idea of subjectivocracy as consensus mechanism for oracles was explored by many. This work is motivated by the ideas from here [subjectivocracy by Edmund](https://github.com/realitykeys/subjectivocracy/blob/master/whitepaper.md) and here [Vitalik's blog](https://blog.ethereum.org/2015/02/14/subjectivity-exploitability-tradeoff/)


## Subjectivocracy with RealityTokens
An oracle system needs to allow different subjective answers since our real-world information are subjective and any deterministic transfer function of information from our subjective world information to blockchain digits will at some point always fail. It might be persuasive to believe that this is true only for some categories of information, but digging deeper, one will see that it is true for most of the information. E.g. for financial market information, one of the most important categories of information for blockchain applications, we do need subjectivocracy as a backup solution. The following example demonstrates this: Suppose one year ago, people would have agreed to a future contract for the price of Bitcoin in 2 years. People think that they have a good understanding of how to objectively define the price of Bitcoin. But then the Bitcoin Cash hardfork happened and suddenly all definitions are shaken. It is no longer clear how the price of the Bitcoin is defined. Is it the price of tokens traded as BTC, BCH or even the price of BTC + BCH. The answer will be subjective for sure.

This is only one example. Redefinitions are quite common in the financial world: Renewing of the basket case for inflation, redefinitions of index calculations, stock-splits, etc.

Another strong reason to go for subjectivocracy is that there are no oracle solutions, which operate on reasonable fees, are more decentralized than a corporation of big companies and are not breakable in a profitable way, nor are based on reputation systems. For explanations, see in this paper: https://arxiv.org/pdf/1612.04885.pdf. The ultimate oracle proposed by Martin Koeppelmann, might be the only viable solution, although there is no empiric evidence that there is "convergence towards the truth", which is also likely to break if questions start to touch subjectivity.

Also, information correctness is not a constant in societies. The correctness of certain statements might evolve over time in societies although they are sharing a common process to figure out their subjective correctness. A bold example is the question: "Is the earth a plain". Hence it is important to keep in mind that for specific questions, there will not be any certainty about the correctness, all oracle can ensure is that the conclusion provided into a subjectivocracy was selected by a proper process.

Having these thoughts in mind, we write down the very basic requirements for an oracle-system:
* system needs to support different subjective perspectives and the system needs to be neutral to all existing subjectivities (in the sense that it is not giving an advantage for existing ones over new ones)

* for each category of information there should be a process defined for retrieving information and deciding about its correctness. There should be no hindering factors for this process to evolve in time

* there needs to be a metric grading the "truthfulness" of a subjectivity, but this metric is not obligating anyone to join a specific subjectivity

* there should be a mechanism to limit the set of subjectively-decided decisions in order to prevent massive cognitive load and improve usability of the Token


### First Criteria:
Building a system supporting subjectivocracy can be done by tokens, representing the realities of the different subjectivities, and blockchains technology. The tokens will be called RealityTokens.
To build a system satisfying all listed requirements, we need to build a hierarchical system. But first, let's grasp the idea by looking into a simple flat RealityToken model:
Imagine we have RealityToken managed by the Ethereum Virtual Machine, and this token can be used to ask specific questions to the system via a smart contract system for a small fee. Every week a new "block of answers" is getting appended to the RealityToken system. The block contains the answers to the questions asked and answerable for the system. In case of a disagreement about the answers, people are free to add other "block of answer" to the system on a new branch, representing a different subjectivity. Also leaving out answers for undecidable questions is a viable strategy. Via this branching mechanism, we can ensure that there is always at least one "truthful" block of answer in the users perspective. Fortunately, we do not have any technical issues associated with forks, since this is just a fork inside of a Virtual Machine(VM) of a blockchain and the VM in the blockchain itself makes sure that there are no attack possibilities as you have with normal forks.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/MainChain.png]]
With this branching approach, a support of different subjectivities is ensured.

### Second Criteria:

[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/ChainHierarchy.png]]

In order to cover this requirement, we are making our RealityToken a hierarchical token. We allow the creation of subchains in the RealityToken system. These subchains define rules and processes to request, retrieve, evaluate and supply information for a specific category of information. Different chains are allowed to supply information in the same categories in order to have a natural competition. Each subchain is free to implement their own process on how to define new "block of answers" and how to find consensus branching these blocks. RealityTokens can be deposited into the subchain and be used there. The mainchain of the RealityTokens will watch the subchains and judge about their correctness by including the address of the leading branches of the subchain to its new block once a week. People can withdraw the RealityTokens from a branch "A" of the subchain to all branches of the mainchain, where the branch A is acknowledged as the leading branch of the subchain. In the following picture, we show the broad principle:
![](https://prnt.sc/gzadno)


[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/Subchains.png]]

The significant advantage of having this subchain construction is that subchains can have very different characteristics making them adjustable for each application. For example, one desirable subchain would provide only information, where it is easy to judge about their correctness. The big advantage is that such a subchain would fork rarely and hence would enhance usability and stability in the system.

### Third Criteria:
The best criteria for a success of a subjectivity branch would be a general user acceptance rate. But since this is very hard to determine and easy to manipulate, probably the price of the RealityTokens on a branch will serve as a good metric. The RealityToken will have value since it provides 2 services, which go hand in hand:

1. It connects the blockchain system with real-world information in a decentralized and secure manner. For this service, there will be a fee, which will introduce a deflationary supply of RealityTokens.
2. RealityTokens are the only tokens, which can be used as collateral to hedge with the "truthful" information.

Thereby, RealityToken allows building many new applications requiring real-world information and uses these to develop its own network effect.

The second point will be significant for the value creation process. RealityTokens are the only way to hedge, i.e. bet in any market on an information outcome. These bets can be derivative markets, insurances or any other kind of security. RealityTokens are the only possible collateral since the markets or insurance contracts need to payout the collateral on each subjectivity branch out differently according to the branches information. Hence a possible collateral token needs to fork for each new branch representing a new subjectivity. Thus the only viable collateral token will the RealityToken.

The first point is a shift in the industry. Usually, tokens as Bitcoin or Ethereum have value because of the utility they provide by offering a new stack of blockchain technologies. In contrast, RealityTokens do provide utility by providing integrity for information.
One might criticize that the information is copyable from one RealityToken to another, but so you can copy the techniques used by Bitcoin or Ethereum. The decisive factor is the network effect a new method is able to build around its usefulness. This is true for Bitcoin, Ethereum and RealityTokens.
While looking into its applications in the next section, it will get more obvious, why a RealityToken will hold value.

Pricing of RealityToken has 2 advantages: First it incentives people to evaluate information quickly and earn profits by making information-revealing trades for the system. Secondly, it also provides a fork choice decision function for people or machines not having any information or capabilities to evaluate the informations stored on the branches. It is only a "frist" decision functions, as prices could be manipulated. But if there is only one branch valued highly by investors, it is quite certain that this branch should have the correct information in it.


### Fourth Criteria:

Subjectivocracy has the burden that users need to handle potentially several blockchains and needs to judge them by researching information and cognitively decision making. In the end, any fork choice introduced to the system will create effort for every user. Hence there must be a price or hindering factor for introducing new branches to the system, in order to keep the effort minimal for all people involved.
But on the other hand, subjectivocracy is developed to give room for subjective perspectives and several opinions. Hence the system should not force participants into one allowed, uniform set of opinions.
These two previous statements seem to be very hard to combine and indeed there will always be a tradeoff between these two fundamentals. But it can be migrated partly via the construction of special "delayed subchains". Generally spoken, the best tradeoff between the two fundamentals is hard to know a priory, but it can easily be managed by changing one parameter: the protocol's cost of introducing a new fork to the mainchain from any fork of a subchain. This parameter can be governed in a decentralized way, hence the RealityToken community controls the effort for users to manage their subjectivities and can adjust it according to the latest experiences.

Also, certain subchains will deal only with unambiguous information provided by reputable white listed oracles and hence will prove to be pretty prone to branching. They will only branch in case of a costly attack. These subchains might become very handy for users since they do not need to make decisions about other ambiguous information since they can potentially withdraw their RealityTokens from the stable subchain to any branch of the mainchain at any later point in time.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/StableSubChain.png]]

One might even introduce subchains that are plain ERC20 tokens not containing any information, which will for sure not fork. These might be used by traders or other participants not willing to risk any false subjectivocracy decision.

Delayed subchains focus to bring a very flat decision process into the ecosystem. Hence they might be very useful for strong subjective matters. A delayed subchain would have very low cost for branching. But all the different branches from the delayed subchain will not be reported immediately to higher levels of the RealityToken system. Only if more then two branches are alive for a longer time period, e.g. 2-6 months and these branches are heavily used by its participants (measured in the gas costs for the EVM), then these branches will be reported to a higher hierarchy and will introduce a fork to them. These subchains are called delayed subchains, since their decisions in the newest blocks will only be propagated to the mainchain after a delaying period of maybe 2-6 months. This ensures that the new subjectivity created by the delayed subchain is really important to many participants and also that the rest of the ecosystem has enough time to educate themselves about the decision to be made.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/DelayChain.png]]
Of course, the drawback of this delayed subchains is that the withdraw of RealityTokens to the mainchain is also delayed.

## Applications enabled via RealityToken

### RealityCheck
RealityCheck has the vision to answer questions about our real world in a decentralized manner. By bonding a stake to an answer, the credibility of an answer is increased. If there are high bonds on different answers to the same question, a higher arbitrator will make a final decision. Combining this bonding concept with a RealityToken concept is very powerful since it removes the need for a central last-instance arbitrator. RealityToken can represent the arbitration process: If a bonded entity feels very strongly about the correctness of its answers, it will just introduce a new subjective branch of the RealityToken, where its answer is set to be correct. On this branch, he will be allowed to keep his bond plus the other bonds for the competing answers. The final correctness of his bonded answer is only evaluated later by the market-valuation his specific branch of RealityTokens is receiving. The project is very exciting since it will provide democracies with a powerful tool to decided in a decentralized manner about real and fake news/information.

[Medium Blog](https://medium.com/@edmundedgar/snopes-meets-mechanical-turk-announcing-reality-check-a-crowd-sourced-smart-contract-oracle-551d03468177)

### Market on Information
The category contains a lot of applications: Prediction markets, derivatives markets and financial security markets in general, customer insurance, you name it.

First, let's start with a very simple, binary future bet: Will the market value of Bitcoin be higher than 5000 Dollar on 1.1.2018? Suppose Bitcoin prices are supplied to the system in a specific subchain with a special oracle averaging prices from many exchanges. Then people can make bets in the market using RealityTokens as collateral:
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/RealityToken&PM_1.png]]

If there is some wrong information introduced into the system by the oracle in the subchain, a Fisherman will see this and ring an alarm bell. In a defined escalation process of the RealityToken subchain, people will vote according to the process about the correctness of the information feed. If there is enough controversy, the subchain will fork and people bet in the escalation process will receive additional tokens in the chain they voted for.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/ReailityToken&PM_2.png]]
Now the crucial design strategy is that the market will not decide which fork is the correct one. The market itself will be totally agnostic. It will resolve for each fork the collaterals according to the information this branch contains.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/RealityToken&PM_3.png]]
The crucial point: Since the RealityToken fork containing the "truthful" information will keep its value, the market will resolve the valuable collateral with the right information.


Another example of a useful information market could be a prediction market. Prediction markets need an oracle giving the final resolution, on which all trades are settled. Suppose the prediction market is about the question: "Will there be a Hurricane causing wind speed of over 150 miles/hour over Haiti in 2018?". Suppose further that there is a subchain dedicated to providing weather data for insurances. RealityTokens of this subchain could be used to bet on the answer to this question in the prediction market. If a Hurrican runs over Haiti again in 2018 and cause winds over 150 miles/hour the oracle will probably report this event and the prediction market gets resolved. If the oracle is not reporting this event and states that the winds were not reaching 150 miles/hour, then people can create a new branch in the subchain, which claims the opposite. On this new branch, the payouts of the prediction market will be made according to the fact that the event happened. If in fact there was a Hurricane with a wind speed of at least 150 miles/hour, this will finally be revealed by media with the evidence of satellite pictures and forensic analysis. Latest at this point the branch stating that " there were these strong winds" will be valued highly by the market and will provide the right payouts for all prediction market participants.
At this point, the reader might realize that we created a prediction market, which is, by the way, a parametric insurance product for people living in Haiti.


### Stable coins:
Currently, collateralized stable coins are not yet live, since there is simply no trustful source of a price feeds between the collateral and the stable coin. But with RealityTokens, this would change. In some RealityToken branch, there will always the truthful information about the correct price. Since this specific branch has the right price feed, it will eventually also be recognized as valid subjectivity by "nearly" all participants. Hence the branch with the right price information will also be valuable and therefore can be used as a collateral for the stable coin.
(further explanations and picture of stable coin needed- mentioning of the risk due to a unique source of collateral)
As a side note: these described stable coins backed by forkable RealityTokens can also be used as collateral by any other application described in this section, as for example any information market.

## ENS
The problem with the current ENS approach is that many names are squatted. With a RealityToken approach, one could propose forks and vote on forks, which override squatters. If a proposed fork would hand over ownership of address with links to companies/persons/NGOs to these companies and away from squatters, these could be chosen in a subjectivocracy. Depending on the evaluations of the community about the fairness of this fork, these forks could be adopted by the masses.


## Smart contract and DAO updates
Many DAOs developers would like to create emergency accesses for themselves to rescue broken smart contracts or just to update their smart contracts. But having a emergency accesses always requires trust into the developers. They might abuse their special rights to harm the system. Subjectivocracy could be a solution to this dilemma. Smart contracts could be coded in such a way that the emergency access or update possibility is only given, if the branch on the RealityTokens signals it. In case the a new branch is created signaling the support for an emergency access possibility, the RealityToken collateral of the smart contract could be forked and send to an update contract. Also all all traffic would be simply delegated via a delegate call to the new updated smart contract. This would allow us to govern code with subjectivocracy.


## General set-up of RealityTokens

Many of the construction ideas have already been touched in the first section. In this section, there will be a holistic design picture provided. The construction of RealityToken systems consists of two parts: smart contracts coded for the Ethereum Virtual Machine and social contracts enforced by subjectivocracy.

### Smart Contract system

The smart contracts are build up in a hierarchical system. The top-chain on the hierarchical system is called mainchain. The mainchain has the following task:
* Managing the balances of the RealityTokens by processing user transactions
* Management of the creation of RealityToken subchains
* Managing the branching process of the mainchain after a fork request of registered subchains. This includes the creation of
* Governing the cost of branching in the mainchain, to prevent too many forks and increase usability
* Managing the RealityToken deposit to a subchain and withdraw from a subchain to a mainchain branch

One possible implementation could be:

A smart contract that uses all ERC20 token standards to manage the users token balance. On top of it, each week a new "block of subchain" gets appended in to a blockchain of subchains stored in the mainchain. These "block of subchains" describe the address of the smart contracts of subchains or an sha3 hash describing a branch of a subchain. In each blog the sha3 hashes will be updated and any change in the smart contracts of subchains will be logged. Also, new creations of subchains will be reflected in a "block of subchains". Block of answers can be appended by anyone and its gas will be paid by the RealityToken smart contract. But the block poster needs to add a security bond, which can be slashed if the block of subchains does not prove to be valid. Following rules have to be followed to create a valid block:
* All mentioned subchain address or sha3 hashes must be valid ones of the subchain.
If a subchain had no fork - introducing a new smart contract address - or new branch - introducing a new hash -, but a new address or hash is mentioned in the block of subchains, a prove with the false behavior can be submitted and the block poster will be slashed.
* If the subchain forked, then the block of subchains need to refer to one valid fork address
* If the subchain branched, then the block of subchains need to refer to one valid branch hash.
* two blocks are not allowed to have the same content, but different blocks containing different references to different subjectivities are of course allowed.

The correctness of all these rules, i.e. whether a block of answers is valid, can be easily checked in the Ethereum Virtual Machine.

 The creation of subchains is permissionless but costs X RealityTokens, which need to be paid by the subchain creator. Each time a Reality-subchain will undergo a branching or fork and hence will also introduce a fork to the mainchain, another Y RealityTokens will be charged. If the subchain has not a positive balance of RealityTokens, no forks or branching will be updated to the mainchain. Hence any subchain, which wants to have the security feature of a possible branching or forking, needs to have a RealityToken balance >Y.
 This introduces a business needs for subchains: In order to run a good subchain, subchains communities or entrepreneurs need to build good oracle feeds in these subchains, which keeps the branching to such a low level that the existing branching costs are well covered by some sort of income of the subchain. This income will probably be mostly from the answering of information feeds, but could also be any other charges on such a network as additional transaction costs.

 The governing of the costs X and Y can be done via a proposal and vote mechanism.

 The deposit process is not as straightforward, as one thinks in the first place: If we assume that the target subchain for the deposit has been created at the point in time t_c on a branch b_c of the mainchain. Further, assume that the branch b_c forks into two new branches b_c1 and b_c2 at t_c12. Then any RealityToken, which has not been move after t_c12 can be directly deposited into the subchain. But to keep the same value and interchangeability of all deposits RealityToken, if someone wants to deposit RealityTokens into the subchain after t_c12, he would have to deposit RealityTokens of the branches b_c1 and b_c2 into the same subchain to get RealityToken credited into his subchain account.

The withdrawing process is much easier. The RealityTokens of a subchain can be withdrawn at any time to a mainchain branch, which acknowledges the current subchain branch, from which the withdraw request is coming, as the leading subchain branch.

Subchain implementations can be very specific, designed to fit the best information process regarding the category of information they want to serve. Nevertheless, they must handle in some way these functions:
* Having all functions of the ERC20 standard to allow a token ownership management
* Having some accounting in order to pay Y RealityTokens per branching or forking that happens.
* Having an interface to accept deposits from higher chains in the hierarchy and potentially an interface to make deposits for a lower chain in the hierarchy
* Having an interface to process withdraws to a higher chain in the hierarchy and potentially an interface to receive withdraws from a lower chain in the hierarchy
* A well-defined process to append "block of answers" in order to answer questions asked to the subchains or information feeds requested to the chain. One particularity is needed: Each "block of answers" needs to track its parent for sure, but also a list of child blocks in order to prove on the mainchain that certain contracts are really belonging to a branch.

Next, some subchain implementation having different focus will be presented:

### Subchains with white listed oracles:

This implementation shows how a centralized oracle service as Oraclize, Bloomberg or Realitykeys could use the subchain construction to provide information. In these subchains, a propose and vote mechanism introduces a white list of services, which are allowed to answer users information requests. After oracles are white listed,  they can feed the information into the "block of answers" and charge users a small fee for providing information. But these information feed will not be directly fed into the requesting smart contracts. First, they have to pass a challenging period. Anyone can review the correctness of the information or validate any additional proofs of correctness like sgx or tsl-notary proofs. In case the information feed is wrong, people can challenge the information and start a betting process. In this betting process, users can bet their RealityTokens of the subchain on whether this information was correct or not. If there is enough controversy - i.e. huge bets on both sides-, then the system will introduce a fork or new branch and people will be rewarded on the subchain branch they bet for. If users have not bet at all, they will just keep the RealityTokens balance of the subchain in both new branches. In a next step, this branch or fork will be lifted one hierarchy higher.
This subchain concept ensures that forks are only introduced if a central oracle misbehaves. Otherwise, the subchain will be very stable for a long time, which will be quite convenient for the users.


### Subchains for very subjective answers:
A proper implementation for very subjective answers has already been touched before when the delay-subchains were described. The big advantage of this implementation is that it has nearly zero costs for permissionless branching and hence gives everyone a fair chance to promote his subjectivity.
The implementation would have the following functions:
* usual ERC20 token standard functions for token balancing
* Interface for collecting questions in charge of a very small fee
* Interface for appending "blocks of answers" to the requested questions. Here anyone would be able to append a new branch if the person covers the gas costs of the EVM to append this new branch. (Gas cost will be very cheap <1$).

The consensus of the community, about which branch to follow would be found outside of the subchain constraints. An oracle-DAO, social forums or any other place could be used to find this consensus.

The smart contract would also track the performance of each branch. The performance can be measured in: How much gas cost is consumed in this branch, how valuable are RealityTokens on the branch or how many tokens are moved from the subchain into this specific branch. After some months the performance of the branches will be reviewed and if predefined criteria are met from more than 2 branches, these will be both reported to the mainchain one hierarchy higher. And a mainchain split will be introduce representing in order to represent both branches of the subchains.

### Other Subchains implementation:
Another very interesting approach is the minime token: https://medium.com/giveth/the-minime-token-open-sourced-by-giveth-2710c0210787. It could be very useful because it has a very efficient forking possibilities.

### Social contract needed for subjectivocracy.

Although we have very powerful smart contracts, we also need to have social contracts that touch the construction of subchain contracts as well of the moral contract.

####Social contract for subchains:
As noted above subchain's smart contracts need to satisfy some requirements. Since we want very flexible subchains, which evolve quickly, we are not posing any hard limits on these smart contracts. But obviously, if a subchain is malicious, the RealityToken system will simply create these subchains and charges the costs of Y RealityToken. If forking or branching requests are pushed from a non-conform subchain, the system will do introduce the forks, if X RealityTokens are paid. But the social contract says that no evaluation is done of any information of such a subchain. People should value and follow the RealityToken of the address a or branch hash h, which has the lower number if we evaluate Integer(a) or Integer(h).

####Social contract for moral principles:

Blockchains can be used to motivate people to do illegal stuff in the physical world by bribing them with money. If there is some bribe for illegal stuff posted, the RealityToken community is called upon to use their power of subjectivocracy to manipulate the information flow, so that the malicious person loses the money used to bribe other people, while it must be ensured that the illegal stuff is not happening. Also, the money stolen via subjectivocracy from the attacker should be spent on some reputable charity.


## Scalable subchains.

Nearly all mentioned applications of RealityTokens need to lock down many RealityTokens in some smart contracts by having an agreement with an unknown another party. These applications are not well suited for the Plasma-technology, since the escape to the mainchain in case of a data unavailability cannot be processed if the tokens are locked in some contract.

Hence sharding will be required to have scalable RealityTokens.

## Conclusion
Subjectivocray is a very interesting concept, which is well established in our society. RealityTokens hopes to bring all its benefits also to the blockchain world on many different levels with several beneficial and interesting applications.
Give us some feedback here: https://gitter.im/realitykeys/token
