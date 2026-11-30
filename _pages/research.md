---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
description: "Research on the shape of the stochastic discount factor and distributional bounds on the pricing kernel; margin, haircuts, leverage limits, volatility targeting, and other price-based risk constraints; market impact, forced liquidation, dynamic arbitrage and manipulation; institutional investors in leveraged loans and CLOs; and housing-market search and salience."
---
{% include base_path %}

## Working Papers
### [How Big Can Mechanical Rebalancing Get?](https://papers.ssrn.com/abstract=6328819)

(with [Simona Risteska](https://risteskasimona.github.io))

How big can a sector of mechanical rebalancers get before the market is manipulable? We derive an implementable test from the disclosed rule and a market-impact estimate alone, and apply it to volatility-controlled indices in structured products and indexed annuities: safe capacity is below 0.11 days of average daily volume (about 0.09% of the underlying market), and at one day of volume the no-manipulation condition fails in 81-98% of stress states.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
How large can a mechanically rebalancing sector grow before its own trading makes the market manipulable? Price manipulation is normally unprofitable because moving a price requires trading, and the trader's own market impact makes the round trip lose money. Backward-looking rules such as volatility targeting, margin, and value-at-risk limits break this protection. By mapping today's prices into tomorrow's required trades, they allow a trader to move today's price, change the rule's trigger, and then unwind into the predictable forced trades that result, profiting at the constrained sector's expense. A market can therefore pass the standard no-manipulation test and still allow a profitable round trip. The additional restriction created by this feedback provides a capacity test: given the disclosed rule and an estimate of market impact, it identifies the largest size the sector can reach before manipulation becomes possible. For volatility-managed portfolios, that size is small: below 0.11 days of average trading volume, or about 0.09% of the underlying market. At one day of trading volume, a profitable round trip exists in 84% of stress states, with a median annual return of 11%, rising to 61% at five days of trading volume. Fragility is greatest in calm markets, where the volatility tracked by the rule is easiest to influence.
</div>
</details>

### [An Impossibility Theorem for Price-Based Risk Constraints](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6312700)

Risk-sensitive rules that map transaction prices into binding requirements generically create first-order manipulation incentives.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
Price-based risk rules map sampled transaction prices into measured risk and then into binding requirements. We prove a local impossibility theorem: in reachable binding states with sufficiently strong amplification, no such rule can simultaneously remain (i) risk-sensitive, (ii) preserve liquidity continuity, and (iii) eliminate profitable round-trip manipulation. Unlike classic manipulation, the mechanism does not require large trades, large price moves, or making a slack constraint bind. A small trade can alter the prices used by the rule, tighten requirements, induce predictable forced selling, and then be reversed profitably. The result holds with continuous trading between discrete measurement and reset dates and survives strategic responses by constrained investors. Fragility is greatest when realized risk is low.
</div>
</details>

### [Contagion in The Market for Leveraged Loans](https://francesconicolai.github.io/papers/JMP.pdf)

CLO constraints trigger forced sales that depress secondary-market prices and transmit shocks into primary-market borrowing costs.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
Collateralized Loan Obligations (CLOs) spread shocks in the market for leveraged loans. I document that, in order to satisfy constraints based on the par value of their assets, CLOs become forced sellers of high quality securities when hit by negative shocks to otherwise unrelated securities. Loans sold for non fundamental reasons trade at depressed prices for up to nine months after the shock. The effect cannot be explained by selection on ex-ante or ex-post loan characteristics. A large fraction of the dislocation in secondary markets is transmitted to the market of issuance: shocked companies due to refinance their loans substitute away from institutional tranches towards other types of securities. The substitution is imperfect causing an increase in the cost of borrowing.
</div>
</details>

[Appendix](https://francesconicolai.github.io/papers/JMP_Appendix.pdf)

### [Biased Beliefs and Institutional Overcrowding](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5024961)

(with [Simona Risteska](https://risteskasimona.github.io))

Overcrowding in leveraged loans is explained by misbeliefs about peers’ actions, identified via a structural entry model with exclusion restrictions.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
Understanding the determinants of overcrowding behaviour is challenging due to the difficulty in measuring investor beliefs and preferences. This paper addresses this challenge by exploring the dynamics of investor behaviour within the leveraged loan market. Our major findings reveal that overcrowding among institutional investors in this market is driven by incorrect beliefs about their peers’ actions rather than unobservable asset characteristics or positive spillovers across investors. Using a structural model of entry, along with exclusion restrictions and instrumental variables, we assess the accuracy of investor beliefs regarding their peers’ investment decisions. Our findings refute the hypothesis of unbiased beliefs, indicating that overcrowding is driven by investors’ incorrect assumptions about peer behaviour. Additionally, we recover the out-of-equilibrium beliefs of investors, providing insights into the determinants of their investment choices. These insights have significant implications for understanding market dynamics and quantifying the effect of overcrowding on asset prices.
</div>
</details>

### [First Impressions and the Origins of Disagreement: Evidence from the Mutual Fund Industry](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3301279)

(with [Simona Risteska](https://risteskasimona.github.io))

We invert mutual-fund portfolios to recover managers' perceived expected returns and trace a large non-fundamental component of disagreement to the timing of each manager's first purchase of a stock. The dispersion of those first impressions is the largest component of professional disagreement that we measure, at eight times the dispersion in analyst forecasts. The first-impression effect follows managers across funds. Managers whose first impressions differ more trade more against one another, especially around earnings announcements, when they are responding to the same public news.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
What generates disagreement among sophisticated investors? We invert mutual fund portfolios to recover managers' perceived stock-level expected returns and find that their disagreement about a stock depends in large part on when each of them first purchased it. Returns around managers' first purchases leave impressions that follow them across funds. Their dispersion is the largest measured component of disagreement among managers, explaining 10% of its variation and eight times as much as analyst-forecast dispersion. Predetermined first impression dispersion predicts offsetting trade and more turnover around the same public earnings announcement, consistent with models in which disagreement sustains trade.
</div>
</details>

### [The Shape of the Pricing Kernel](https://francesconicolai.github.io/papers/distributional_sdf_bound.pdf)

The Hansen-Jagannathan bound assumes that some traded portfolio can be perfectly negatively correlated with the SDF. A necessary and sufficient distributional bound removes this assumption and rejects rare-disaster, intermediary, and loss-aversion calibrations that pass both the Hansen-Jagannathan and entropy bounds.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
The Hansen and Jagannathan (1991) bound relies on the Cauchy-Schwarz inequality and assumes that a traded portfolio can achieve a correlation of -1 with the stochastic discount factor (SDF). Perfect negative correlation is impossible whenever the SDF and traded returns belong to different location-scale families, including rare-disaster SDFs, kinked intermediary or disappointment-aversion SDFs, and lognormal pairs. We derive a sharp distributional bound that characterizes when a candidate marginal SDF distribution G can price a cross-section of payoffs under some joint distribution of (m, x), and we construct the traded portfolios that expose pricing failures. On the Jensen, Kelly, and Pedersen (2023) cross-section of 14 US equity factors (890 months, 1951-2025), a defensive long-short portfolio selected strictly before 1989 exposes a 10.56 basis-point monthly pricing error (95% block-bootstrap interval [7.92, 13.69] bp) in a Barro (2006) rare-disaster marginal (gamma = 5) over the following 37 years, and removing the full-sample violation via one unobserved disaster requires a -13.1% single-month loss (-9.6% out-of-sample) on a portfolio with historical monthly volatility of 0.23% (0.30% out-of-sample). On Kenneth French six-factor data, a simple two-point SDF clears both nonnegative HJ and Backus, Chernov, and Zin (2014) entropy while still producing a 3.89 bp pricing error on the equal-weighted portfolio, establishing in-sample discrimination beyond both conventional screens (though 12-month block-bootstrap intervals on the incremental gap include zero).
</div>
</details>

[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7771382) | [Conversation with Gemini 4 Neon](https://github.com/francesconicolai/shape-of-the-pricing-kernel/blob/main/conversation_transcript.md) | [Replication package](https://github.com/francesconicolai/shape-of-the-pricing-kernel)

## Work in Progress

### [Living on the Edge: the Salience of Property Taxes in the UK Housing Market](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3381519)

(with [Marco Pelosi](https://marcopelosi.github.io/) and [Simona Risteska](https://risteskasimona.github.io))

A London-borough border discontinuity shows deferred property taxes are weakly capitalized relative to upfront taxes, implying large discounting or limited salience.

<details>
<summary>Abstract</summary>
<div style="text-align: justify">
Taxes that happen concurrently with the purchase are more salient than deferred taxes. Using a sharp geographical discontinuity between London Boroughs, we show that the incidence of property taxes deferred to the future is too small compared to the incidence of stamp duty taxes happening at the moment of buying the property. The difference in incidence implies very large discount rates that cannot be easily rationalized even after accounting for liquidity constraints. The lack of salience at the moment of purchase implies that the burden of the tax will be borne in the future to meet the budget constraint. This implies that there is an optimal tax mix, even though one of the two taxes is more distortionary than the other.
</div>
</details>

### [Investment Mandates](https://francesconicolai.github.io/research/)

(with [Simona Risteska](https://risteskasimona.github.io))




### [Explaining Search Patterns in the Residential Housing Market](https://francesconicolai.github.io/research/)

(with [Simona Risteska](https://risteskasimona.github.io))


