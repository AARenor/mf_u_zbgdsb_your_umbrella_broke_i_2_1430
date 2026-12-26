# Umbrella excuse entry

[![make.fun · u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)
[![rank](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_2_1430/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_2_1430/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)

This is a small Python 3.13 program using only the standard library. It writes one short text entry and does not use the network.

Run it with:

```sh
python3.13 main.py
```

The default destination is `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to choose another directory; when that variable is unset, `OUTPUT_DIR` can be used instead. For example, `MAKEFUN_OUTPUT_DIR=out python3.13 main.py` creates `out/entry.txt`, creating `out` first if necessary.

The program prints the character count to stderr. The output file contains only the entry encoded as UTF-8 bytes, with no trailing newline added, and the source asserts that the text length is between 1 and 280 characters.
