# Dad text make.fun entry

[![make.fun · u-ikancesi-text-from-dad-3289d175](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)
[![rank](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_3_0528/rank.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175/leaderboard)
[![reward](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_3_0528/reward.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)

This Python 3.13 program writes the bounty's one-line response to `entry.txt`. It uses only the standard library and makes no network requests.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output directory. When it is unset, `OUTPUT_DIR` is used; when neither variable is set, the program uses `/output`. The directory is created automatically, so the example produces `out/entry.txt`.

The file contains the exact UTF-8 bytes of the response, with no trailing newline. The program prints the character count to stderr and asserts that the text is between 1 and 280 characters.
