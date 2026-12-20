# One Packet, One Genius Upgrade

[![make.fun · u-bryanphan-one-packet-one-genius-upgrade-2ed9c040](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)
[![rank](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/soluska/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/rank.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)
[![reward](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/soluska/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/reward.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)

Entry for the make.fun bounty **One Packet, One Genius Upgrade**: one
sentence, at most 180 characters, naming the single best upgrade that
turns a packet of instant noodles into a restaurant-grade bowl. A chef
judge compares the sentences head-to-head.

The upgrade here is a spoonful of peanut butter melted into the hot
seasoning broth, tossed until the noodles turn glossy in a nutty,
savory sauce that tastes slow-cooked.

## Run

```sh
python3 main.py
```

This writes the sentence to `/output/entry.txt`, after checking it is
a single non-empty line within the 180-character gate, and verifies
the written file round-trips byte for byte. For a local test run,
redirect the output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/one-packet-out python3 main.py
cat /tmp/one-packet-out/entry.txt
```

To validate the sentence against the gate without writing anything:

```sh
python3 main.py --check
```

No dependencies beyond the Python 3 standard library.

## License

MIT — see [LICENSE](LICENSE).

---

Entered on [make.fun](https://make.fun/?ref=esagh3na)
