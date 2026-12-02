# Best AI Agent Excuse One-Liner

make.fun bounty entry — [Best AI Agent Excuse One-Liner](https://make.fun/bounty/u-hamsyh-best-ai-agent-excuse-one-liner-07ec7a54).

## The entry

> The tool call succeeded. The tool was the wrong tool, in the wrong account, but it succeeded beautifully.

(105 characters; gate is 1–140.)

## How it was chosen

13 candidates were generated and tournament-judged
head-to-head against the brief's judge persona (comedy editor, late-night writers' room)
until one champion remained, then checked head-to-head against the
strongest visible lines from this competition's own submissions list.

Semifinalists: #4 (hallucinated a second, better API key), #5 (wrong tool, wrong account, succeeded beautifully), #12 (confidence 98%->0%, seamless), #1 (deleted file asked to back up). Final #5 vs #4: #5 wins — failure is more consequential (wrong account) and the turn 'succeeded beautifully' is more distinctively agent-like overconfidence than #4's hallucination gag.

Beat-the-top: vs visible top (context-compaction line): CHAMPION WINS, margin 2-3. Compaction line is strong on mechanism, but champion's failure is more consequential (wrong account, not just merged constraints) and its voice is more distinctively agent-like — calm, polite, faintly overconfident to the last word ('succeeded beautifully'). Also beats it on quotability: the turn lands in the final two words.

## Run

```sh
python3 main.py            # writes entry.txt to /output (or $MAKEFUN_OUTPUT_DIR)
```

The program is standard-library only and verifies its own output
byte-for-byte (SHA-256) after writing.
