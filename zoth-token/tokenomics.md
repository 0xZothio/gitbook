# Tokenomics

For information purposes only. Not an offer to sell or a solicitation to buy any token or security. See Risk Factors and Legal Disclaimer.

**Executive Summary**

ZOTH is the governance and utility token of the Zoth protocol. It is used to vote on protocol proposals, to stake for fee discounts and service tiers, and to pay protocol fees and zAI usage credits. ZOTH confers no right to protocol revenue, profits, buybacks or distributions.

Supply is capped at the 1,000,000,000 Zoth token minted at genesis The ZOTH contract is non-upgradeable and has no mint, pause, blacklist or owner functions. ZOTH and the sZOTH staking contract were audited by Sherlock([Audit Report](https://sherlock-files.ams3.digitaloceanspaces.com/reports/2026.10.12%20-%20Final%20-%20Zoth%20Collaborative%20Audit%20Report%201791813363.pdf))

The protocol issues no tokens beyond that mint and burns none.

Staking ZOTH mints sZOTH, a non-transferable receipt redeemable 1:1 for the ZOTH staked. sZOTH sets membership tier and voting power. Unstaking carries a 2% fee, paid to the protocol treasury

**Token Overview**

ZOTH is an ERC-20 token on Ethereum. Total supply is fixed at 1,000,000,000 tokens, minted once at genesis. Staking ZOTH mints non-transferable sZOTH, representing ZOTH held in the staking contract. sZOTH does not accrue buybacks, fees, or revenue. sZOTH balance sets the Zoth Club membership tier and measures voting power.

**Distribution and Vesting**

ZOTH supply, allocation and vesting details, including unlock schedules, will be published before the Token Generation Event.

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

**Token Utility Across the Stack**

Staked Zoth token sets the economics at every layer of the Zoth stack. Benefits accrue to sZOTH, the staked receipt token.

| **Layer**     | **What sZOTH unlocks**                                                                                                                                                                                                                         |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **zVaults**   | <p>•  Priority allocation when new vault strategies open.</p><p>•  Asset managers stake 250,000 to 1,000,000 Zoth tokens to list a tokenized fund.</p><p>•  Slashed bonds are paid to holders of the affected vault.</p>                       |
| **zTokens**   | <p>•  Mint, redemption and platform fee discounts by tier.</p><p>•  Mint fees are discounted 25% to 100% by tier.</p><p>•  Redemption fees discounted for stakers.</p><p>•  25% to 100% discount on the zVaults platform fee by tier.</p>      |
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

sZOTH is non-transferable and represents ZOTH held in the staking contract. Unstaking carries a 2% withdrawal fee, sent to the protocol treasury, with no cooldown.

**Buyback Policy**\
ZOTH confers no right to protocol revenue, profits, buybacks or distributions.\
\
**Governance**\
Scope: sZOTH holders will vote on product features and roadmap. The Foundation retains contract upgrades, emergency actions, licensing, treasury and all business and financial decisions

&#x20;Mechanics: "Voting power equals sZOTH held at the snapshot. Delegation is not allowed. Quorum is 20% of circulating total sZOTH. A proposal passes with 51% of votes cast.

Timeline: "Governance is planned to launch in June 2027 to January 2028. Until then, decisions are made by Metaco Intelligence Foundation (Token issuing entity).\
\
**Risk Factors and Legal Disclaimer**

This document is for information purposes only. It is not an offer to sell, or a solicitation of an offer to buy, any token or security, and it is not investment, legal, tax, or financial advice.

* **Forward-looking statements**.  Roadmap dates, product plans and other forward-looking statements in this document are estimates. They are not guaranteed and may change.Products and features described in this document may be delayed, changed or not delivered.
* **Regulatory risk**. Token treatment varies by jurisdiction and may change. Regulatory action could affect the token, its utility, or its availability.
* **Market risk**. Token price is volatile and liquidity is not assured.
* **Technical risk**. Smart-contract, custody, and integration failures could result in loss.
* **Execution risk**. Products, revenue, and the buyback may not materialize as modeled.
* **Governance risk**. The decentralization schedule is indicative and Foundation-controlled. Voting is not final parameters
