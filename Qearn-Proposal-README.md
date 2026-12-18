# Proposal: Reduce Qearn Funding and Redirect It to the CCF

> **[TODO]** marks items to fill in before the vote.

## 1. Metadata

| | |
|---|---|
| Author | [TODO] |
| Date / Epoch | [TODO] |
| Version | v1.0 |
| Voters | Computors |

**Options:** reduce Qearn funding to 0.0000444% per epoch (about 100k QU), then split the released funding:

| Option | Burn | Send to CCF |
|---|---|---|
| 0 | No change | No change |
| 1 | 49.9999778% | 49.9999778% |
| 2 | 0% | 99.9999556% |
| 3 | 99.9999556% | 0% |
| 4 | 24.9999889% | 74.9999667% |
| 5 | 74.9999667% | 24.9999889% |

## 2. Executive summary

We ask Computors to cut Qearn's per-epoch funding to about 100k QU and to decide whether the released funding is burned, sent to the CCF (Computor Controlled Fund, which pays for development proposals), or split between the two.

## 3. Current state

- Epoch = 7 days. Emission is 225B QU per epoch after the second halving (epoch 227), with 77.5% of weekly emissions burned. [1]
- Qearn lets users lock QU for up to 52 weeks. Rewards are paid on unlock, and early unlocking burns part of the reward. [2]
- Qearn receives about 12.25% of effective emission and the CCF about 8%. [TODO: verify]
- Qearn funding per epoch, QU locked, number of stakers, burned vs paid out per epoch: [TODO]

## 4. Problem statement

- Staker rewards don't add new utility to the network. CCF proposals do.
- Qearn burns much less than it receives, and its funding increases circulating supply.
- Qubic is under price pressure. Funded development builds long-term value and can help restore confidence.

## 5. Proposed changes

- Qearn funding: [TODO: current] → 0.0000444% of emission (100,000 / 225,000,000,000), about 100k QU.
- Released funding = current Qearn funding − 100k QU. Burned = released × burn %. To CCF = released × CCF %.
- **[TODO]** State the base of the percentages (of total emission or of Qearn's own funding) so every voter reads the same numbers.

## 6. Economic impact

| Option | Effect |
|---|---|
| 0 | No change |
| 1 | Balanced: large burn and meaningful CCF income |
| 2 | Maximum CCF income, no extra burn |
| 3 | Maximum burn, no new CCF income |
| 4 | Mostly CCF (75%), smaller burn |
| 5 | Mostly burn (75%), smaller CCF income |

In all options except 0, less QU is paid out as rewards, which reduces new liquid supply, and stakers' rewards fall sharply.

## 7. Technical impact

- Existing locks (up to 52 weeks) remain. [TODO: confirm how their rewards are affected]
- [TODO: does this need a core change or only a Computor vote?]
- Any change to the SupplyWatcher burn donation stays subject to Computor votes.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Stakers lose expected rewards | Announce early with exact figures |
| Rush to unlock adds selling pressure | Early-unlock penalties already apply |
| Less locking raises circulating supply | Compare with the chosen burn; revisit by vote |
| Voters misread percentages | State the base and give QU amounts per option |

## 9. Implementation plan

1. Computors vote on options 0 to 5. [TODO: epoch]
2. New funding applies from [TODO: activation epoch].
3. Apply the chosen burn / CCF split to the released funding.
4. Review the results after [TODO] epochs.

## Sources

1. https://ourcryptotalk.com/news/qubic-second-halving-epoch-227-2
2. https://www.mexc.co/sv-SE/price/QUBIC/tokenomics
