# Post-hack fund flows, October to December 2026

By [Phil Grushyn](https://www.linkedin.com/in/philgr/), blockchain investigator and on-chain forensics lead at Apeiron Research, ex-Nansen. Free to quote with attribution (CC BY 4.0).

Page: https://philgr8.github.io/post-hack-fund-flows/

As of 18 Dec 2026. Times are block time UTC. Free to quote with attribution.

## Quotable lines

1. In 7 hacks I traced since October 2026, the median time from theft to the attacker's first laundering move was 42 minutes, and in 3 of them it was under 4 minutes (n=7, as of 18 Dec 2026).
2. In 3 incidents, 13.6 million USD sat in stablecoins that their issuers are able to freeze, and none of it was frozen before it was swapped or moved, which took between 2 minutes and about 4 hours (n=3, as of 18 Dec 2026).
3. Tether and Circle froze 18.4 million USD across 2 of the 10 incidents I traced on-chain, between about 7 and 15 hours after the theft began (n=10, as of 18 Dec 2026).

## What the table covers

- 16 incidents published (the table below). 10 were traced by me on public block explorers and nodes; 6 rely on named press or data sources only and are marked tier L.
- 6 incidents from the working list were left out: two fall outside the October to December window, and four have no loss figure that could be checked or no source that could be reopened.
- Loss figures always come from a named source or from my own chain read, never from my estimates. Where the victim gave no figure, the cell says so.
- Reported losses across the 14 incidents that have a figure add up to at least 126 million USD (n=14; lower end of each range used). This total mixes sources and is context, not a finding.

## Findings

1. **Speed.** Median time from theft to the first laundering move: 0.7 h (42 minutes), n=7, range 1.4 minutes to 10.5 hours. In 3 of the 7 the first move came within 4 minutes.
2. **Stablecoins left fast.** Median time until stolen stablecoins were swapped or bridged away: 0.68 h (41 minutes), n=4, range 2.2 minutes to about 4.1 hours.
3. **Freezable but not frozen.** 13,592,020 USD sat in issuer-freezable stablecoins (USDC and USDT on Ethereum, native USDC on Arbitrum) in 3 incidents, and none of it was frozen, n=3. In one of them the USDC stayed in a single wallet for about 3 hours before it moved.
4. **Freezes.** Issuers froze 18,420,538 USD in 2 of 10 traced incidents, n=10. Tether froze 10,000,001 USDT about 7.2 hours after the Ledger/CryptoBilis drains began, on addresses whose link to the drains is my inference, consistent with public reports by Bitquery and MistTrack. In the Mercado Bitcoin case Tether froze the TRON leg 10.0 hours after the first drain transfer, before the attacker's first outbound move, and Circle froze its part 14.5 to 15.4 hours after.
5. **First exits.** In the 10 traced incidents, the first exit was a bridge in 5, a swap to the chain's native coin in 3, and holding the funds in 2. None went first to an exchange deposit or a mixer, n=10. A mixer came later in one traced case (1,455.1 ETH into Tornado Cash in 25 deposits, about 8 hours after the funds reached Ethereum).
6. **Chain matters for freezing.** The USDT and USDC contracts on BNB Chain that I read have no function for an issuer to freeze an address, while those on Ethereum and native USDC on Arbitrum do. USDT or USDC stolen on BNB Chain cannot be frozen in the token contract (2 published incidents on that chain; other stablecoins there not checked).
7. **Funds still parked.** At the 18 Dec read, 7,814.67 ETH sat untouched in two attacker wallets (2,979 ETH in the Mercado Bitcoin case, 4,835.67 ETH in the Wagyu case), n=2.

## Method

- Window: incidents from 9 Oct to 11 Dec 2026, read through 18 Dec 2026.
- First move: hours from the first theft transfer to the first outbound transfer of size (test transfers under 1,000 USD ignored) out of the attacker's collection wallet into a swap, bridge, mixer, exchange or a new wallet.
- Stables gone: hours from the first theft transfer until the stolen stablecoins were swapped or bridged away.
- Freezable: stablecoins whose token contract on that chain lets the issuer block an address, checked in the contract code.
- Frozen: amounts the issuer froze, read on-chain, credited to the issuer.
- Tiers: H is a transaction I read myself; M is an inference from transactions I read; L is a named public source I did not confirm on-chain. L rows are not used in the findings above, except finding 6, which counts them only for the chain.
- Medians include only incidents with a measured value; n is given each time.

## Limits

- Small samples: each finding rests on 2 to 10 incidents.
- Destination shares in multi-hop cases can double count when funds are swapped more than once.
- Loss figures differ between sources; ranges are given where they do.
- Freeze timing is the earliest on-chain time I read; an issuer may have acted on other addresses I did not see.
- The Dory drain start time (10:35 UTC) comes from press readings of the explorer; all later times in that row are my own read.
- The Arcus stablecoin (USDG on Robinhood Chain) is left out of the freezable totals because I could not check its contract there.

Data: `data/post-hack-fund-flows.csv`
