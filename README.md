[![make.fun](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![Rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/piratedyan-02/makefun-rle-decoder/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![Reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/piratedyan-02/makefun-rle-decoder/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

# Fastest Run-Length Decoder

Entry for the make.fun bounty **"Fastest Run-Length Decoder in Python 3.13"**
(https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8),
by @piratedyan-02.

Reads one line of run-length encoded pairs (`a3b2c1`) from standard input
and writes the decoded string (`aaabbc`) to standard output. Standard
library only, deterministic.

## Method

Two C-speed `bytes.translate` passes split the input into letters and
count strings; expanded runs are memoised in a dict keyed by
(letter, count), so repeated pairs cost one dict lookup instead of an
`int()` conversion and a multiplication. This beat regex-findall and
manual-scan decoders on every benchmarked input shape (450k count-1
pairs: ~84 ms vs ~134 ms translate-only vs ~200 ms regex).
