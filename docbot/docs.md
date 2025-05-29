**Changes on top of ThenaV2:** 

**VotingEscrow:**   
	We’ve added 2 new functionality in VotingEscrowContract. 

* AutoMax Lock: 4 year Permanent Lock  
* SuperMassive NFT: Locked Black Tokens will be burnt and resultant voting power will be 10% extra (Configurable.)

	Apart from these 2 functionality changes we refactored Contract and split votingBalance Logic and VotingDelegationLogic into Libraries.   
*\~700 Lines of changes, 250 for VotingEscrow, 250 Lines for VotingBalance and 200 Lines for VotingDelegation.*

**VoterV3:**   
	Vote-carry forward is a major update in this contract. (Votes cast once will be carry-forward for the same gauge in upcoming epochs). Apart from this We changed the required condition for vote/reset/poke. These operations can’t be done in the last 1 hr of epoch and first 1 hr of epoch.   
	To create Gauge one token has to be a connector token is another change.  
*\~200 lines of changes.*

**TokenHandler:**   
	New contract which handles list of whitelisted token/Connector Token. It exposes functionality to add/remove in a whitelisted token list or connector token list.   
*\~ 150 Lines of changes.*

**PairGenerator:**   
	A new contract which is responsible for creating a new Pair. It’s creates a new pair given Token0/Token1.   
*\~ 30 Lines of code.* 

**PairFactory:**   
	Custom fee support logic added for each pool. In thena there is a fixed price for Stable/Volatile pool and if it gets updated it’ll be for all Stable or  volatile pool. In our system fees can be updated for individual pairs as well. Delegated Pool creation logic to PairFactory.   
 *\~ 30 Lines of code*

**GaugeV2:**  
	We introduced some changes to the balance of staked LP logic where rather than just considering the balances mapping to compute the staked balance we’re considering the GenesisPool auto staked part as well. The similar logic is for unStaking as well as computing the emission value. There are few changes to update GenesisPool staked liquidity in gauges as well.   
*\~ 100 lines of code change*

**Bribe**  
	Vote carry forward changes are here as well. Apart from that, rest all more or less same.   
\~ 100 Lines of code change

**RewardDistributor.**  
	Minor change in computing the earned rebase value and claiming part of rebase value. Changes are because of the introduction of smNFT and Permanent Lock.   
*\~ 30-40 lines of changes* 

**RouterV2:**   
	Few minor changes to support GenesisPool logic across multiple methods like 

* getAmountOut: Don’t consider active genesis Pool for swap functionality   
* AddLiquidity:  Don’t let anyone deposit liquidity in live Genesis Pool

*\~ 20-30 lines of changes* 

**MinterUpgradable:**   
	The basic difference in rebase calculation is to consider smNFT Balance and smNFT bonus balance while considering totalSupply.   
	Another change in emission calculation function: *Start emission 10M in the first epoch, after that for the next 14 epochs it will increase by 3%, then it’ll increase by 1% for the next 52 epochs. On and after 67th  it relies on Governance DAO if dao votes in favor it increases by 1% of previous epoch’s emission, if proposal is in against emission will decrease 1% of last epoch else it’ll remain the same.*  
Introduction of Nudge function which will be used later to decide weekly emission and it’ll either increase by 1%, remain the same or decrease by 1% depending on Voting result.   
*\~ 100 Lines of change*

   
**BlackholePairApiV2.sol**  
	Api contract which is being used by client to fetch all tokenPair info, specific Pair info  given pairAddress. Also it contains the logic to optimally compute the swap routes between 2 tokens. 

*\~ 500 lines of changes* 

**BlackTimeLibrary:**   
	Library contract to maintain the epoch time, also it has other helper function to compute the votingWindow, 

*\~ 70 Lines of code*

**GenesisPool:**   
Genesis Pool concept, It contains multiple contract GenesisPool.sol, GenesisManagerManager.sol, GenesisPoolFactory.sol, FixedAuctionMechanism.sol

*\~ 800 Lines of code*

**AVM changes:**   
AutoVoting Manager functionality where any lock holder can opt-in for auto vote functionality and we’ll cast their vote for maximum voting rewards. It’ll be done in the last hour of voting when no other voter can vote. Contracts being used here AutoVotingManager.sol 

 *\~ 300 lines of changes*

Total lines of Changes: \~ 3110 lines of changes. 

**CL Pool Related Changes:** 

**GaugeFactoryCL:**   
	Creation of new CL Gauge and setter functions.   
\~ 120 Lines of changes

**CustomPoolDeployer:**   
	Custom contract which create new Algebra CL Pools:   
\~ 75 Lines of changes

**GaugeCL.sol:**   
	Gauge contract for CL pool. It’s exactly the same as the Basic Pool GaugeV2 Contract. Additional changes are setting dibs address and dibs percentage (a fixed percentage of staked fees will go to Foundation wallet)

\~ 300 Lines of changes

**AlgebraPoolApi:**   
	Similar contract as of BlackholePairApi.sol. It’s being used to serve data to clients mostly. 

\~ 430 Lines of code 

**BlackHolePairApi.sol**  
	Changes here are mostly related to finding the best swap route while swapping tokens. Extra code added to consider CL pool as well.   
\~ 150 Lines of code
