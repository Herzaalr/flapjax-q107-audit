# FlapJax Series 3 — Q107 audit (2026-11-26 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-26 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0x61612e611de212f59b094ffd6c9e0fa6dd371c9c9adda28be5d4a8eaac6c4903`.
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 107 transfers, 2,145,000 FLAPJAX, 106 distinct recipients, 6 distinct
first-BNB-funders evidenced. The treasury itself pre-funded 2 recipients
(0.0005 BNB each); 99 recipients never received any BNB (1,995,000 FLAPJAX,
93.0% of the day). The day is dominated by a 103-transfer burst at 01:30-01:46
COT. Uncovered tx:
`0x5437997be928878eb203782a1d7aebe366d9740f410e7cd60d03f7d14f018af2`.
