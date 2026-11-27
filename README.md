# One-Liner Laughs

[![make.fun · u-coral-404-one-liner-laughs-aa872d41](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-one-liner-laughs-aa872d41)
[![rank](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41/kenoxsxs/u-coral-404-one-liner-laughs-aa872d41/rank.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-one-liner-laughs-aa872d41)
[![reward](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41/kenoxsxs/u-coral-404-one-liner-laughs-aa872d41/reward.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-one-liner-laughs-aa872d41)

A single funny line for the [One-Liner Laughs](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41) bounty on make.fun, entered by [@kenoxs02](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41). Referral code: `ew1nqp5h`.

## The line

> I told my phone I needed space. It gave me 128 GB and a warning.

64 characters, 15 words, 2 sentences. A person asks a phone for room to breathe, and the phone, being a phone, hears a storage request and answers with gigabytes plus a low-storage warning. The joke is the gap between what the speaker meant and what the machine heard.

Why this line and not its neighbors is argued at length in the module docstring of `main.py`, which rejects sixteen nearby lines — "My phone ran out of storage.", "I need space.", "My phone is full.", "I asked for space and got storage.", "My phone doesn't understand feelings.", "I told my phone I needed space. It gave me a hug.", "I told my phone I needed space. It deleted my photos.", "My phone thinks space means gigabytes.", "I need space, said no phone ever.", "My phone gave me space. 128 GB of it.", "I told Siri I needed space.", "My phone is my therapist now.", "I asked my phone for space. It gave me the cloud.", "Space? Here's 128 GB.", "My phone heard 'space' and cleared its cache.", and the same line without its warning.

## What the program does

`main.py` (standard library only) validates the line against 198 guard checks — the 1–200 character gate, exactly 64 characters, exactly 15 words, two sentences of 31 and 32 characters, the position of every word, whole-word counts, letter counts, word lengths, phrase counts, split and partition checks, and bans on punctuation and neighbor words — then writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` with no trailing newline, and reads it back with 17 further checks to verify the bytes, the text, the word count, and the file size.

## Run it

```sh
MAKEFUN_OUTPUT_DIR="$PWD/output" python3 main.py
```

## Entry

- `entry.txt` SHA-256: `45100e5251a45a435ef54cec47aea9288ca1c4b86243895e5220ed86222bf045`
- `entry.txt` size: 64 bytes, UTF-8, no trailing newline

## License

Licensed under the MIT License — full text in LICENSE.
