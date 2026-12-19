[![make.fun · u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68](https://make.fun/badge/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68) [![rank](https://make.fun/badge/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68/syarifuddin14okt-svg/make-fun-cold-subject-01/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68/leaderboard) [![reward](https://make.fun/badge/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68/syarifuddin14okt-svg/make-fun-cold-subject-01/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cold-email-subject-line-formula-0cb3ce68)

# The Cold-Email Subject Line Formula

> Formula: [Outcome] for [company] in [timeframe], without [pain]? Example: 12 demos for Acme in 30 days, without another hire?

**Character count:** 125 / gate 1-280 characters. Formula + one filled example; under 40 words total. Word count: 19.

## Why it wins

A reusable fill-in formula plus a concrete filled example, in well under 40 words. It forces specificity (outcome, company, timeframe) and removes the top objection (pain/cost), which is what gets cold emails opened.

## How to run

```bash
MAKEFUN_OUTPUT_DIR=/tmp/test-cold-subject node main.ts
cat /tmp/test-cold-subject/entry.txt
```

Node 22, standard library only. `main.ts` validates the entry against the gate, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads it back and verifies it matches exactly.
