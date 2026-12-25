# Problem Statement

## The Accessibility Gap

Captions made video widely usable for deaf and hard-of-hearing people, and open speech recognition (such as Whisper) drove captioning costs close to zero. Blind and visually impaired viewers do not have an equivalent open, local-first tool for visual content: actions, slides, demonstrations, silent scenes, and on-screen text remain inaccessible.

## Scale of Need (Researched Facts)

- Approximately **43 million people were blind** in 2020, and **295 million more had moderate to severe vision loss** (source: IAPB Vision Atlas 2021; see [References](../research/references.md)).
- Under the **ADA Title II web rule**, US public entities serving 50,000+ people must meet **WCAG 2.1 AA by 26 April 2027**, and smaller entities by **26 April 2028**.
- WCAG 2.1 AA requires **audio description for prerecorded video** unless the soundtrack already communicates all important visual information.
- Professional human audio description is reported at roughly **\$15–\$30+ per minute**. Even at a negotiated **\$7/minute**, 100 hours of video costs **\$42,000**.

## Why Existing Options Fall Short

Current tools generally force a trade-off between privacy, cost, length limits, platform availability, transparency, and language coverage (see [Competitive Analysis](../research/competitive-analysis.md)).

No tool found in the initial research simultaneously offered:
1. Open-source code,
2. Local-first processing with no hard duration limit,
3. A scriptable CLI for archives and developers, and
4. A published benchmark accuracy score.

## Research Limitation

While the accessibility need and regulatory deadlines are well evidenced, **demand for Swar specifically has not been validated yet**. User interviews and early blind-tester sessions are required before major implementation commitments.
