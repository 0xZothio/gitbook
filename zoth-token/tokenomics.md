# Tokenomics

For information purposes only. Not an offer to sell or a solicitation to buy any token or security. See Risk Factors and Legal Disclaimer.

**Executive Summary**

ZOTH is the governance and utility token of the Zoth protocol. It is used to vote on protocol proposals, to stake for fee discounts and service tiers, and to pay protocol fees and zAI usage credits. ZOTH confers no right to protocol revenue, profits, buybacks or distributions.

Supply is capped at the 1,000,000,000 Zoth token minted at genesis. The protocol issues no tokens beyond that mint and burns none.

Holders can stake ZOTH to receive sZOTH, a non-transferable receipt token representing ZOTH held in the staking contract. sZOTH carries the hold-to-access benefits described below and measures voting power in governance. sZOTH does not increase in value from buybacks or protocol revenue.

**Token Overview**

ZOTH is an ERC-20 token on Ethereum. Total supply is fixed at 1,000,000,000 tokens, minted once at genesis. The ZOTH contract is non-upgradeable and has no mint, pause, blacklist or owner functions. ZOTH and the sZOTH staking contract were audited by Sherlock. Staking ZOTH mints non-transferable sZOTH, representing ZOTH held in the staking contract. sZOTH does not accrue buybacks, fees, or revenue. sZOTH balance sets the Zoth Club membership tier and measures voting power.

**Distribution and Vesting**

From supply and allocation to vesting and unlocks, get a clear view of how Zoth token is distributed and released over time.&#x20;

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

**Token Utility Across the Stack**

Staked Zoth token sets the economics at every layer of the Zoth stack. Benefits accrue to sZOTH, the staked receipt token.

| **Layer**     | **What sZOTH unlocks**                                                                                                                                                                                                                         |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **zVaults**   | <p>•  Priority allocation when new vault strategies open.</p><p>•  Asset managers stake 250,000 to 1,000,000 Zoth token to list a tokenized fund.</p><p>•  Slashed bonds are paid to holders of the affected vault.</p>                        |
| **zTokens**   | <p>•  Mint, redemption and platform fee discounts by tier.</p><p>•  Mint fees discounted 25% to 100% by tier.</p><p>•  Redemption fees discounted for stakers.</p><p>•  25% to 100% discount on the zVaults platform fee by tier.</p>          |
| **zPayments** | <p>•  FX and settlement fees rebated 10% to 100% by tier.</p><p>•  Priority routing and service for sZOTH holder transactions.</p><p>•  Payment providers post a slashable sZOTH bond to integrate.</p>                                        |
| **zAI**       | <p>•  Agent access from the Silver tier upward.</p><p>•  Zoth token consumed as usage credits, discounted for stakers.</p><p>•  Executes zVaults and zPayments actions for the user.</p><p>•  CFO agent to manage, pay, and send invoices.</p> |

\
**Protocol-layer utilities.** How ZOTH and sZOTH are used within the protocol.

| **Mechanism**             | **How it works**                                                                                                     | **Purpose**                                                                       |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Staked safety module      | An opt-in sZOTH pool may be applied to cover a vault shortfall. Pool participants receive no share of protocol fees. | Supports vault solvency.                                                          |
| sZOTH as collateral       | sZOTH is accepted as collateral inside zVaults and can be borrowed against.                                          | Lets stakers use sZOTH as collateral.                                             |
| Fee payment in Zoth token | Settlement, mint, and redemption fees are payable in ZOTH at a discount and are sent to the protocol treasury.       | <p></p><p>Fees paid in ZOTH are discounted and sent to the protocol treasury.</p> |
| Agentic spend metering    | zAI transaction and API limits scale with sZOTH held. Zoth token is consumed as credits.                             | Meters zAI usage.                                                                 |

sZOTH is non-transferable and represents ZOTH held in the staking contract. Unstaking carries a 2% withdrawal fee, sent to the protocol treasury, with no cooldown. Any ZOTH buybacks are made at the Foundation's discretion under the Buyback Policy below and are not distributed to sZOTH holders.

**Buyback Policy**\
Metaco Intelligence Foundation may, at its sole discretion, repurchase ZOTH on the open market. Buybacks are not scheduled or guaranteed, and may be changed, suspended, or stopped at any time. Repurchased ZOTH is not distributed to ZOTH or sZOTH holders. The Foundation will publicly disclose each completed buyback within 7 days. Buybacks are suspended while the Foundation or its affiliates hold material non-public information about ZOTH or the protocol.

**Governance**

&#x20; 1\. Scope: what ZOTH holders can vote on, and what stays with the Foundation (for example, contract upgrades and emergency actions).

&#x20; 2\. Process: how a proposal moves from submission to execution, including where it is posted, who can submit (and any minimum holding), the discussion and voting periods, and how a passed vote is executed (on-chain or by the Foundation multisig).

&#x20; 3\. Mechanics: quorum, approval threshold, how voting power is counted (ZOTH or sZOTH, and whether delegation is allowed), and how these parameters can be changed.

&#x20; 4\. Timeline: the month and year governance goes live, and the month and year of each later step in handing control to holders.\
\
**Risk Factors and Legal Disclaimer**

This document is for information purposes only. It is not an offer to sell, or a solicitation of an offer to buy, any token or security, and it is not investment, legal, tax, or financial advice.

* **Forward-looking statements.** Projections, targets, and illustrative figures in this document, including revenue, buyback size, launch price, and valuations, are estimates. They are not guarantees of future performance and may change.
* **Regulatory risk.** Token treatment varies by jurisdiction and may change. Regulatory action could affect the token, its utility, or its availability.
* **Market risk.** Token price is volatile and liquidity is not assured.
* **Technical risk.** Smart-contract, custody, and integration failures could result in loss.
* **Execution risk.** Products, revenue, and the buyback may not materialize as modeled.
* **Governance risk.** The decentralization schedule is indicative and Foundation-controlled. Voting parameters are not final.
