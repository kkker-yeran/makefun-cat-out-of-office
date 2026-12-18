# Cat's Out of Office

[![make.fun · u-geanvitor1-cat-s-out-of-office-aa7fccc5](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-cat-s-out-of-office-aa7fccc5)
[![rank](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5/kkker-yeran/makefun-cat-out-of-office/rank.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-cat-s-out-of-office-aa7fccc5)
[![reward](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5/kkker-yeran/makefun-cat-out-of-office/reward.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-cat-s-out-of-office-aa7fccc5)

One line, 151 of the allowed 160 characters: the auto-reply a cat
sets while its human is on vacation.

> Out of office: my human is on vacation, so I am covering by sleeping on their keyboard; urgent requests will be sat on, then ignored in order received.

## Run

```sh
python3 main.py                     # writes /output/entry.txt
python3 main.py --output entry.txt  # writes somewhere else
```

The program validates the line (single line, plain ASCII, no stray
whitespace, at most 160 characters), writes it with mode `0644`,
and prints it. Standard library only.
