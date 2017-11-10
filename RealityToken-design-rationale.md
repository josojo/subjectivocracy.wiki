## Oracle solutions 

In this wiki I am giving a design rationale for a very decentralized oracle system providing real world information for blockchain applications. The design is built with the ideas of subjectivocray in mind by introducing realityTokens. Basically, any oracle service can introduce information to the blockchain system and if this information is incorrect in one own subjective view, one introduces his own subjective information to the system on another branch of this realityToken. Hence one RealityToken branch will always contain the right information and thus bring valid information to the system. Of course this basic, very valuable prinicple is modified to get a stable, reliable and user-friendly RealityToken, which will allow us to build so many useful applications. The power of subjectivocray is that it is very decentralized and hence very secure. Also it does not force anybody into a particular system, but still will build a strong network.
The systems, which I am describe have been touched in this  [subjectivocracy](https://github.com/realitykeys/subjectivocracy/blob/master/whitepaper.md) and here [Vitalik blog](https://blog.ethereum.org/2015/02/14/subjectivity-exploitability-tradeoff/)


## Subjetivocray with RealityTokens
When it comes to information, it is getting hairy, because we can not figure out easily, whether a piece of information is correct or not. Depending on the category of information, it could be very easy to determine its correctness or very hard. In order to answer some questions, the effort to collect enough evidence for a particular fact is so high, that the process might take years and in the meantime, there are only subjective answers available.
Also, information correctness can evolve over time. E.g the statement: "the world is a plane" was for sure "right" during the Middles Age, but today it is very easy to disprove. Hence, a blockchain cannot always assure a correctness of information, but sometimes it is limited to store whether an information was retrieved and evaluated in a correct process. 

Unfortunately, there are no safe game-theoretical approaches to decide on a blockchain, whether even an objective information was provided correctly by some oracle. Most methods cannot overcome the fact that the incentives to provide correct information, are always smaller than all the combined gains an attacker could have by introducing wrong information. Since we can not uniquely decide on the correctness, we have to allow different subjectivities and make the smart contracts on the blockchain dealing with these different subjectivities.

Having these thoughts in mind, we write down the very basic requirements for an oracle-system:
* system needs to support different subjective point of views and the system needs to be neutral to all existing subjectivities (in the sense that it is not giving an advantage for existing ones over new ones.) 

* for each category of information there should be a process defined for retrieving information and deciding about its correctness. There should be no hindering factors for this process to evolve in time.

* there needs to be a metric grading the "truthfulness" of a subjectivity, but this metric is not obligating anyone to join a specific subjectivity

*In order to prevent massive cognitive load and storage bloat, it is crucial for the set of subjectively-decided decisions to be as small as possible.


### Frist Criteria:
Fortunately, such a system can be built on blockchains using a token model. We call the token RealityToken. This token can be used to ask specific questions to the system via a smart contract system for a small fee. Every day a new "block of answers" is getting appended to the RealityTokensystem. The block contains the answers to the questions asked and answerable for the system. In case of a disagreement about the answers, people are free to add other "Block of Answer" to the system on a new branch, representing a different subjectivity. Also leaving out answers for undecidable questions is a viable strategy. Via this branching mechanism, we can ensure that there is always at least one "truthful Block of Answer". Fortunately, we do not have any technical issues associated with forkings, since this is just a fork inside of a VM of a blockchain and the VM in the blockchain itself makes sure that there are no attack possibilities as you have with normal forks. With this branching approach, we ensure the first hard requirement of the oracle system.
 
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/MainChain.png]]

### Second Criteria:

For this, we are making our RealityToken a hierarchical token. We allow the creation of subchains in the RealityTokensystem. These subchains define a category of information to serve. They can also define explicit rules on which kind of information can be retrieved and by which process this information will be retrieved. Each subchain is free to implement their own process on how to define new "Block of Answers" and how to find consensus branching these blocks. RealityTokens can be deposited into the subchain and be used there. The mainchain of the RealityTokens will watch the subchains and judge about their correctness by including the address of the leading branch of the subchain to its new branches. People can withdraw the RealityTokens from a branch "A" of the subchain on all branches of the mainchain, where the branch A is acknowledged as the leading branch of the subchain. In the following picture, we show the broad principle:  
![](https://prnt.sc/gzadno)

[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/Subchains.png]]

The significant advantage of having this subchain construction is that subchains can have very different characteristics making them adjustable for each application. For example, one desirable subchain would provide only information, where it is easy to judge about their correctness. The big advantage is that such a subchain would fork rarely and hence would enhance usability and stability in the system.

### Third Criteria:
The best criteria for a success of a subjectivitybranch would be a general user acceptance rate. But since this is very hard to determine, probably the price of the RealityTokens on a branch will serve as a good metric. The RealityToken will have value since it provides 2 services, which go hand in hand:
1. It connects the blockchain system with outside information in a non-gameable way.
2. It is the only token, which can be used as collateral to hedge with the "truthful" information.

Thereby, realityTokens allow building many new applications requiring information and uses these to develop its own network effect.

The second point will help a lot to create value. RealityTokens are the only way to hedge, i.e. bet in any market on an information outcome. These bets can be derivative markets, insurances or any other kind of security. RealityTokens are the only possible collateral since the markets or insurance contracts need to payout the collateral on each subjectiivty branch out differently according to the branches information. Hence a possible collateral token needs to fork for each new branch representing a new subjectivity. Thus the only viable collateral token will the RealityToken.
 
The first point is a shift in the industry. Usually, tokens as Bitcoin or Ethereum have value because of the utility they provide by offering new blockchain techniques. RealityTokens do not provide utility, because of their technique, but the information they are holding.
One might criticize that the information is copyable from one RealityToken to another, but so you can copy the techniques used by Bitcoin or Ethereum. The decisive factor is the network effect a new method is able to build around its usefulness. This is true for Bitcoin, Ethereum and RealityTokens.

While looking into its applications in the next section, it will get more obvious, why a RealityToken will hold value.
 
## Applications enabled via RealityToken

### RealityCheck
RealityCheck has the vision to answer in decentralized manner questions about our real world. By bonding a stake to an answer, one can increase the answers credibility. Combining this bonding with a realityToken concept is very powerful since removes the need of a central arbitrator.
The project is very exciting since these simple question asked to the system, will probably be already enough to create different subjectivities in different nations. Comparing these subjectivities will reveal a lot about the societies we are living in.

### Market on Information
The category contains a lot of applications: Prediction markets, derivatives markets and financial security markets in general, customer insurance, you name it.
We are describing here exemplary a prediction market.

Prediction markets need an oracle giving the final resolution, on which all trades are settled. This oracle will be a subchain of the RealityToken. Then people can make bets in the market using RealityTokens as collateral:
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/RealityToken&PM_1.png]]

If there is some wrong information introduced into the system, a Fisherman will see this and alarm the RealityToken subchain. In a defined escalation process of the RealityToken subchain, people will vote according to the process about the correctness about the information feed. If there is enough controversy, the sub chain will fork and people bet in the escalation process will receive additional coins in the chain they voted for. 
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/ReailityToken&PM_2.png]]
Now the crucial design strategy is that the market will not decide which fork is the correct one. The market itself will be totally agnostic. It will resolve for each fork the collaterals according to the information this branch contains.
[[https://github.com/josojo/subjectivocracy/raw/master/docs/images/RealityToken&PM_3.png]]
The crucial point: Since the RealityToken fork containing the "truthful" information will have kept its value, the market will resolve the valuable collateral with the right information.

 
### Stable coins:
Currently, collateralized oracles are not yet live, since there is simply no trustful source of a price feed between the collateral and the stable coin. But with realityTokens, this would change. In some realityToken branch, there will always the truthful information about the correct price. Because it has the right price feed, it will eventually also be adapted by "nearly" all subjectivities. 
Also, note that a collateralized stable coin does not need price feeds up to the 10th decimal place. In most models, it is enough to simply have a fairly accurate price feed and collaterals will make sure that they are not margin called based on this price feed.

## ens
The problem with the current ens approach is that many names are squatted. With a realityToken approach, one could propose forks of the ens address owners, where companies/persons/NGOs are getting their name by taking it from a squatter. Depending on the evaluations of the crowd about the fairness of this fork, these forks could be adopted by the masses. 

## General set-up of RealityTokens

## Sub-Chains for specific applications

## Scalable subchains with Plasma-technology.

