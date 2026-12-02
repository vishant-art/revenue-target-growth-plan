# revenue-target-growth-plan

Plans the monthly spend, stock, new ads and checks a brand needs to reach a revenue target, tested against break-even.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/revenue-target-growth-plan ~/.claude/skills/revenue-target-growth-plan
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the target maths.
- Your numbers: monthly store sales and ad spend for the last 3-6 months, average order value, units per order, stock and supplier lead time, and the break-even ratio (the `offer-break-even-per-order` skill works it out). The skill makes no API calls.
- A browser to open `templates/growth-plan.html` if you want the page layout.

## First run

```bash
cd ~/.claude/skills/revenue-target-growth-plan
python3 scripts/target_math.py --target 6000000 --days 28 --ratios 2.8,3.2,3.5 --breakeven 2.7 --aov 1050 --units-per-order 1.8 --stock 9000 --lead-days 45 --month-start 2027-02-01 --winners 7 --ad-life-days 18 --hit-rate 0.2 --proven-daily-sales 150000 --proven-ratio 2.8
```

You should see 214,286 of sales needed a day, spend of 76,531 a day at 2.80 (only 0.10 above break-even), 5,714 orders and 10,286 units, stock running out around 2027-02-25 with a reorder needed by 2027-01-11, about 14 new ads a week, and a best proven run at 70% of target. Then put in your own target and numbers. In Claude Code, say "plan how we get from 36 lakh to 75 lakh a month".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
