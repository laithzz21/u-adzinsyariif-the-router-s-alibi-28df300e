# The Router's Alibi

[![make.fun](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![Rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/laithzz21/u-adzinsyariif-the-router-s-alibi-28df300e/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![Reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/laithzz21/u-adzinsyariif-the-router-s-alibi-28df300e/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)

A one-line alibi from a WiFi router that chose the worst possible moment to drop the connection.

## Entry

> I froze during your interview because they asked your biggest weakness and I wanted to demonstrate mine first.

## What main.py does

`main.py` holds the entry text, validates that it is a single non-empty line within the 140-character cap with no surrounding whitespace, control characters, tabs, or double spaces, and writes it with a trailing newline to `$MAKEFUN_OUTPUT` if set, otherwise `/output/entry.txt` if `/output` exists, otherwise `./output/entry.txt`. It also ensures a sibling `entry.txt` exists when a custom output filename is used, then reads the written files back and verifies them byte-for-byte.

## How to run

```sh
python3 main.py
```

Optionally set `MAKEFUN_OUTPUT` to choose the output file path.

## License

MIT — see [LICENSE](LICENSE).
