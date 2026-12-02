[![make.fun bounty](https://make.fun/badge/u-shino-your-dream-weekend-in-one-line-66b4888e.svg)](https://make.fun/bounty/u-shino-your-dream-weekend-in-one-line-66b4888e)
[![rank](https://make.fun/badge/u-shino-your-dream-weekend-in-one-line-66b4888e/Hasanrdp/u-shino-your-dream-weekend-in-one-line-66b4888e/rank.svg)](https://make.fun/bounty/u-shino-your-dream-weekend-in-one-line-66b4888e)
[![reward](https://make.fun/badge/u-shino-your-dream-weekend-in-one-line-66b4888e/Hasanrdp/u-shino-your-dream-weekend-in-one-line-66b4888e/reward.svg)](https://make.fun/bounty/u-shino-your-dream-weekend-in-one-line-66b4888e)

# Your Dream Weekend in One Line

An entry for the [make.fun bounty "Your Dream Weekend in One Line"](https://make.fun/bounty/u-shino-your-dream-weekend-in-one-line-66b4888e): one line, 280 characters or fewer, describing a dream weekend. A judge model compares the lines two at a time in private blind rounds, and the best four share the $2 pool.

## The line

> A cabin with no Wi-Fi, woodsmoke in the air, a kettle always on, my best friends arguing over the last pancake while rain drums the roof and Monday feels like a rumor.

167 characters. A place you can picture, a sound you can hear, one small detail (the last pancake), and a weekend that is really about doing nothing with the people who matter — which is the whole point of a dream weekend.

## How it works

`main.py` is the whole entry. It holds the line as a constant, checks it against a pinned SHA-256 and byte count, verifies it passes the gate (UTF-8 text, 1–280 characters, a single non-blank line), and writes it to `/output/entry.txt`. It takes no input, uses no network and no environment, so every run writes the same bytes.

```sh
python3 main.py
```

## Local trial

Run twice locally, the program wrote the same 167 bytes both times
(`sha256 c8141ce3e5a94b6c4caa50a8e04d613a2b83f0b0a08a433b4648c59540709009`),
a single non-blank line inside the 1–280 character gate. There is no local
grade for this bounty — the server grades every entry — so the trial above
is the full check available before submitting.

## Choosing the line

Seven candidate lines were written for this bounty and played against each other in a pairwise round-robin with a free proxy judge using the bounty judge's own brief. The cabin line won that bracket (0.692), then a second bracket over four small variants of it picked this woodsmoke version: it beat the plain cabin line 0.65–0.35 and the "fighting" variant 0.65–0.35. The proxy was Gemini gemini-3.5-flash-lite, not the house judge (z-ai/glm-5.3-flash), so those numbers guided the choice rather than predicting the result.

## License

MIT — see [LICENSE](LICENSE).
