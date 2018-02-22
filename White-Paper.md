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

This paper is not directed to, or intended for distribution to or use by, any person or entity who is a citizen or resident of or located in any state, country or other jurisdiction where such distribution, publication, availability or use would be contrary to law or regulation. This paper is only available on [okeydokey.network](okeydokey.network) and may not be redistributed, reproduced or passed on to any other person or published, in part or in whole, for any purpose, without the prior, written consent of OkeyDokey. The manner of distributing this paper may be restricted by law or regulation in certain countries. Persons into whose possession this paper may come are required to inform themselves about and to observe such restrictions. By accessing this paper, a recipient hereof agrees to be bound by the foregoing limitations.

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

# Motive
## Is IoT and Blockchain a Game-Changer?
The blockchain is an immutable distribute ledger of economic transactions that can be programmed to record not just financial transactions but virtually everything of value. Blockchain technology is decentralized by design. It’s a global network of computers managing a single source of truth ledger/database by storing blocks of information that can be viewed transparently by all computers within the network, and any individual or group that is willing to tamper with the ledger will be disincentivized due to shear economic loss when performing such tasks.
Characteristics of blockchain can be simply described as the following.
- Can’t be controlled by any single entity
- Can’t be manipulated and hacked with malicious attacks
- Single source of truth : distributed database/ledger is transparent & immutable

Due to these factors, no one needs to have faith or trust in another party, hence creating a trustless environment.

Blockchains can be thought of as a decentralized autonomous system that cannot be manipulated and is there to empower the users of the system. Due to its decentralized and autonomous nature it eliminates the need for middlemen for peer-to-peer transactions to be performed. This allows the users to be in the driver seat and take control of their own information and transactions.

This notion is captured by  idea of a decentralized applications and it extends this concept to real-life function in operating peer-to-peer transactions without the intermediaries. By addressing security, identity, automation, and privacy coordination peer-to-peer sharing economy transaction operations can be further improved through IoT Device interaction.

Deploying sharing economy applications on top of blockchain network will provide decentralization could eliminate the distrust in the system, intermediaries taking large fees with unjustified benefits, loss of control over privacy, data & future direction/updates. Secondly by integrating IoT devices that connect physical assets (homes, cars, office space, drones, 3D printers, etc.) to the blockchain network to share, it further improves the sharing operation by addressing and providing solutions to automation, identity, security, and privacy issues.

## Sharing Economy Market Analysis
### Market
Sharing economy is a very powerful idea where peers can come together to create and share wealth. Over the past decade, the world has witnessed the rise of a new sharing economy – one where people use Internet and mobile technologies to access goods and resources provided by their peers, rather than a traditional corporate vendor. According to PwC. By 2025, sharing economy market will grow to $335 billion US Dollars.

### Projected Compound Annual Growth Rate CAGR
In the sharing economy, peer-to-peer (P2P) accommodation and car sharing services have been among the fastest-growing sectors. These two sharing economy sectors have been growing much faster than any traditional rental sectors with CAGR of 29%. Moreover, China has China has witnessed explosive growth in its sharing economy, whose market trade volume topped 3.45 trillion yuan ($501 billion) in 2016.

### IoT Devices will change and shape the Landscape of Sharing Economy
Today, sharing economy platforms use smartphone and web applications to communicate between the service provider, the platform, and the customer. Even recently developments through internet of things devices, smartphones could communicate directly with smart devices that help provide the services without the involvement of the owner of the physical asset be present to manage or operate it. This kind of automation will make the sharing economy even more universal, efficient and user-friendly.

For now, AirBnB hosts still have to clean their rental units (or pay another person to do so) and Uber drivers still need to be behind the wheel. As more physical assets come online by integrating as IoT smart devices, and artificial intelligence achieves greater sophistication, these interactions will likely become unnecessary, allowing for seamless sharing and more freedom on the part of the owner of shareable physical asset such as homes, cars, 3D printers, drones, etc. This will enable people to generate a passive income stream with assets they already own, either as a primary or secondary source of income.

## Current Problems in Sharing Economy Platforms
### Booking Fee Structure
Online reservation industries currently sits in between the host and guests of hospitality services, automobiles, etc. They provide an extremely well-designed interface, which allows millions of guests to find & book hotels and homeowners homes. In return, they charge a guest and hosts service fee (15 to 25%) and charge a transaction fee (up to 3%) for every booking.

### Value of Review is Underappreciated
Value of all user contributions toward reviews and rating are essentially worth millions and even billions of dollars because these cumulation of reviews create very effective curation value for its users. Nevertheless, current OTAs and Review/Rating Applications monetize this value by providing advertising subscription model to the suppliers of services. This method only provide economic benefits to the company that runs these applications and no incentives for the actual users, content providers (reviews/rating) of the application. Basically users create valuable contents and the investors of the company taking all of economic value generated from these contents.

### Lack of User Control
Airbnb & similar companies like HomeAway (recently bought by Expedia for over $3bn), Uber and Lyft control over 90% of all bookings in their respective sharing economy industries. This oligopoly allows these companies to increase fees & buy out any competition who threatens them. Users are reluctantly dependent on these marketplaces and are at the mercy of continually changing terms and structure.

### Lack of Trust and Security Between Parties
In the eyes of most booking platform users, intermediaries are trustworthy, especially with verified accounts, insurance policies & peer-to-peer reviews to ensure hosts and guests can trust one another. Peer-to-peer reviews tend to be falsely positive because individuals are aware they themselves are being reviewed. Furthermore, with the recent increase in online scammers, and in the midst of wavering trust, many service providers have gone out its way to acquire background checking companies, ultimately increasing cost to its operations.

# OkeyDokey Platform Value Proposition
OkeyDokey is a decentralized peer-to-peer universal sharing platform that empowers the users of the network through blockchain technology. Following are the highlights of user benefits provided by OkeyDokey ecosystem.
* IoT interaction in sharing economy
* Low booking fees (2.9%)
* Economically incentivized review system : community incentives for creators and curators of review content.
* Users as KEY Token holders are essentially the owners of the network, thus as the network value increase so do the value of individual KEY Token.

OkeyDokey platform is run by multiple smart contracts that operate autonomously in Ethereum blockchain network to bring frictionless, low-cost and secure transactions to its users.

## Actors
Hosts (IoT Smart Access Device) : Users can register as hosts to list homes, cars, bikes, etc. on the platform. The host must be reviewed and approved, before he or she can list and sell on the platform. 
Guests : Users can register as a guest on the platform to rent homes, cars, bikes, etc. The guest must always use supported cryptocurrency or KEY Tokens to make booking transactions.

## Low Fee Structure
OTAs charge high commission fees (15~25%). OkeyDokey will only be charging 2.9% booking service fee. This is made possible through smart contracts automating transactions that bypass commission-based platforms, financial institutions, and currency denominations. As the OkeyDokey token is used for all transactions, there are no foreign transaction fees or currency conversion fees, and all savings are passed back to the hosts and guests holding the token. Furthermore, it will ensure a stable development of the platform, assist in marketing programs to attract new users and increase the loyalty of existing users.

### Commission Distribution in OkeyDokey Ecosystem
50% of KEY Tokens received as commission is used by the company for employee salaries, marketing, developing new solutions and supporting existing OkeyDokey Ecosystem. 30% of the commission will be accumulated in the ecosystem stabilization fund, due to volatility of the market during the early stages. 20% of the commission will be utilized for long-term incentive packages to employees of the company.

## IoT Integration in Sharing Economy
### IoT Smart Lock Based Access Control
In order to provide additional security in transaction for guest and the host, smart contract integrated smart locks should be utilized. Each smart lock identification is registered with OkeyDokey and device’s terms are signed on the smart contract. This system provides assurance to guest that the host’s room actually exist. For hosts, smart locks provide more freedom and efficiency in managing rooms. 
Booking transaction is confirmed when the guest requests and books through OkeyDokey user interface. Identification of both parties are authenticated in the blockchain. Once the transaction is confirmed, guests will be able to unlock the smart lock for the duration of his or her reservation via smartphone application.

### Smart Lock Applications
OkeyDokey provides security, identity, coordination and privacy accross millions of devices by making them autonomous. OkeyDokey gives connected devices an identity and the ability to receive payments, enter into complex agreements and transact without intermediary, leading to cost savings.
Smart locks can be implemented to major sharing economy assets. From accommodations such as apartments, single-family homes, offices, hotels, and B&Bs to transportations such as car sharing applications and rentals, and even self-driving vehicles in the future, smart locks will provide additional security and trust in terms of identification.

## Incentivized Review and Rating
OkeyDokey recognizes that the value of all user contributions of reviews and rating are essentially worth millions and even billions of dollars because these cumulation of reviews create very effective curation value for its users. A single vote provides little curation value, but billions of votes is very effective curation. Because every user looking to reserve a room can benefit from well curated reviews, everyone should pay. In OkeyDokey platform any individual should be paid for everything they do that brings value back to the ecosystem, in this case, curated reviews. Through Furthermore, along with economic incentives provided by the community, proper mechanism is implemented to find out for certain which user contributions bring value to the network and which ones don’t.

## Arbitration : Dispute Resolution
Any offline/off-chain exchange of physical goods and services needs a system to mitigate misbehavior. OkeyDokey’s arbitration protocol will acts as the hub for dispute resolution. Participants of arbitration will stake KEY Tokens to the arbitration protocol contract in order to participate in the arbitration network. Arbitration smart contracts will give parties who might have a conflict over the terms of off-chain contract fulfillment an opportunity to have impartial jurors from across the global Ethereum Network weigh evidence, vote, and select a resolution to be carried out by the contract.