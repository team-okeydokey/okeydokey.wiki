# Contents

* [Disclaimer](#disclaimer)
* [Summary](#summary)
* [Motive](#motive)
  * [Is IoT and Blockchain a game changer?](#is-iot-and-blockchain-a-game-changer?)
  * [Market](#market)
  * [Current Sharing Economy Industry Problems](#current-sharing-economy-industry-problems)
* [OkeyDokey Platform Value Proposition](#okeydokey-platform-value-proposition)
  * [Actors](#actors)
  * [Low Fee Structure](#low-fee-structure)
  * [Security and Trust](#security-and-trust)
    * [Smart Contract Controlled Smart Lock](#smart-contract-controlled-smart-lock)
    * [Smart Lock Implementations](#smart-lock-implementations)
  * [Incentivized Review/Rating System](#incentivized-review/rating-system)
  * [Arbitration : Dispute Resolution](#arbitration-:-dispute-resolution)
* [Technical Overview](#technical-overview)
  * [System Architecture](#system-architecture)
  * [Smart Contracts as Database](#smart-contracts-as-database)
  * [Internet of Things Interaction](#internet-of-things-interaction)
    * [Device Integration Framework](#device-integration-framework)
* [Smart Contracts](#smart-contracts)
  * [System Module](#system-module)
  * [Platform Interactions](#platform-interactions)
  * [IoT Smart Locks](#iot-smart-locks)
  * [Marketplace](#marketplace)
  * [Incentivized Review/Rating](#incentivized-review/rating)
  * [Arbitration](#arbitration)
  * [KEY Tokens](#key-tokens)
    * [Flow of Funds](#flow-of-funds)
    * [Token Value Stabilization](#token-value-stabilization)
* [Road Map and Milestones](#road-map-and-milestones)
* [OkeyDokey Team](#okeydokey-team)
* [ICO and Token Distribution](#ico-and-token-distribution)

# Disclaimer

This document is a technical whitepaper setting out the current and future developments of the OkeyDokey Platform and OkeyDokey Ecosystem by OkeyDokey Co., Ltd., (OkeyDokey).  
 
This paper is for information purposes only and is not a statement of future intent. Unless expressly specified otherwise, the products and innovations set out in this paper are currently under development and are not currently in deployment. OkeyDokey makes no warranties or representations as to the successful development or implementation of such technologies and innovations, or achievement of any other activities noted in the paper, and disclaims any warranties implied by law or otherwise, to the extent permitted by law. 

No person is entitled to rely on the contents of this paper or any inferences drawn from it, including in relation to any interactions with OkeyDokey or the technologies mentioned in this paper. OkeyDokey disclaims all liability for any loss or damage of whatsoever kind (whether foreseeable or not) which may arise from any person acting on any information and opinions relating to OkeyDokey, the OkeyDokey Platform or the OkeyDokey Ecosystem contained in this paper or any information which is made available in connection with any further enquiries, notwithstanding any negligence, default or lack of care.

The information contained in this publication is derived from data obtained from sources believed by OkeyDokey to be reliable and is given in good faith, but no warranties or guarantees, representations are made by OkeyDokey with regard to the accuracy, completeness or suitability of the information presented. It should not be relied upon, and shall not confer rights or remedies upon, you or any of your employees, creditors, holders of securities or other equity holders or any other person. Any opinions expressed reflect the current judgment of the authors of this paper and do not necessarily represent the opinion of OkeyDokey. The opinions reflected herein may change without notice and the opinions do not necessarily correspond to the opinions of OkeyDokey. 

OkeyDokey does not have an obligation to amend, modify or update this paper or to otherwise notify a reader or recipient thereof in the event that any matter stated herein, or any opinion, projection, forecast or estimate set forth herein, changes or subsequently becomes inaccurate. OkeyDokey, its directors, employees, contractors and representatives do not have any responsibility or liability to any person or recipient (whether by reason of negligence, negligent misstatement or otherwise) arising from any statement, opinion or information, expressed or implied, arising out of, contained in or derived from or omission from this paper. 

Neither OkeyDokey nor its advisors has independently verified any of the information, including the forecasts, prospects and projections contained in this paper. Each recipient is to rely solely on its own knowledge, investigation, judgment and assessment of the matters which are the subject of this report and any information which is made available in connection with any further enquiries and to satisfy itself as to the accuracy and completeness of such matters. Whilst every effort is made to ensure that statements of facts made in this paper are accurate, all estimates, projections, forecasts, prospects, expressions of opinion and other subjective judgments contained in this paper are based on assumptions considered to be reasonable as of the date of the document in which they are contained and must not be construed as a representation that the matters referred to therein will occur. Any plans, projections or forecasts mentioned in this paper may not be achieved due to multiple risk factors including without limitation defects in technology developments, legal or regulatory exposure, market volatility, sector volatility, corporate actions, or the unavailability of complete and accurate information. 

OkeyDokey may provide hyperlinks to websites of entities mentioned in this paper, however the inclusion of a link does not imply that OkeyDokey endorses, recommends or approves any material on the linked page or accessible from it. Such linked websites are accessed entirely at your own risk. OkeyDokey does not accept responsibility whatsoever for any such material, nor for consequences of its use. 

This paper is not directed to, or intended for distribution to or use by, any person or entity who is a citizen or resident of or located in any state, country or other jurisdiction where such distribution, publication, availability or use would be contrary to law or regulation. This paper is only available on www.okeydokey.network and may not be redistributed, reproduced or passed on to any other person or published, in part or in whole, for any purpose, without the prior, written consent of OkeyDokey. The manner of distributing this paper may be restricted by law or regulation in certain countries. Persons into whose possession this paper may come are required to inform themselves about and to observe such restrictions. By accessing this paper, a recipient hereof agrees to be bound by the foregoing limitations.

# Summary

Blockchain is an immutable digital ledger of economic transactions. It’s a global network of computers autonomously manage so each and every transaction ledger/database are identical. If anyone attempts to corrupt a transaction, the nodes will not arrive at a consensus and hence will refuse to incorporate the transaction in the blockchain. Due to this mechanism, there is no need for a centralized intermediary; the ecosystem framework itself is the single shared source of truth and transparently available to every user within the network. This technology eliminate the need for middleman and data silos, where users are in control of their own information and transactions. 

### Enabling Sharing Economy through IoT Interaction 
Sharing economy is a very powerful idea where peers can come together to create and share wealth. The Internet has allowed us to share things with people around world. As the internet becomes more widely available, Internet of Things seems to be getting closer and closer as machines and things beginning to reduce the manual mode of operations remotely. Smartphones could communicate directly with smart devices that help provide the services without the involvement of the owner of the physical asset be present to manage or operate it. Through this type automation sharing economy can become more universal, efficient and user-friendly.
OkeyDokey provides security, identity, coordination and privacy across millions of devices by making them autonomous. OkeyDokey gives connected devices an identity and the ability to receive payments, enter into complex agreements and transact without intermediary, leading to cost savings, while sharing the access to the connected physical asset to anyone or any device around the world. When someone wants rent out a room, car or even drones, they can just pay the connected smart lock directly through OkeyDokey Platform and be granted an access. For example, an office door can open itself or autonomous vehicle can be accessed when it is paid in KEY Tokens (utility token used in OkeyDokey). The smart contracts on the blockchain will automatically assist with identifying the parties, digital payment with KEY Tokens, and unlock smart locks or give access to the renter who has received confirmation from the blockchain. This IoT-based smart lock access system eliminates any unidentified user scams and reduces any unnecessary overhead costs and unjustified benefits of large fees charged by the intermediaries. 

### Economic Incentives for Values Users Create for the Ecosystem
Sharing economy companies like Airbnb and Uber provide nearly no economic incentives for its users, in fact they are successful because they precisely aggregate services and data in silos and sell them. This centralized system allows the intermediaries taking large fees and benefits. One of the major benefits that these companies value are reviews, because reviews provide certain amount of assurance for the users when booking. Nevertheless, the creator of these reviews are not really incentivize although the provide millions of dollars in value.
Let’s assume there is an incentivized review system that also empowers the users of the network. OkeyDokey recognizes that the value of all user contributions of reviews and rating are essentially worth millions and even billions of dollars because these cumulation of reviews create very effective curation value for its users. OkeyDokey accurately and transparently rewards an unbounded number of individuals who make subjective contributions to its community by employing a fair accounting system reflecting user contribution.

### OkeyDokey Token Utility
KEY Token mainly serves as a usage token that gives access to users to participate in sharing of physical assets within OkeyDokey Ecosystem. KEY Token is what operates the smart contracts that confirm identities, gives access, and even settle security deposits when disputes arise. 
KEY Tokens also serve as work tokens. OkeyDokey’s incentivized review system is not like any other review system. OkeyDokey’s incentivized review and curation mechanism is described by the community providing incentive for users that are bringing booking assurance value for the users of the ecosystem. 
This token system works to better align the incentives of the individual users with the overall value of the network. OkeyDokey’s vision is to create a sustainable ecosystem to provide social and economic benefits to all users engaged in activities of sharing economy.