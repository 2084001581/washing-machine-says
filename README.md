[![make.fun · u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)
[![rank](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/2084001581/washing-machine-says/rank.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)
[![reward](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/2084001581/washing-machine-says/reward.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)

# washing-machine-says

One line, 70 characters: the funniest thing a washing machine would say, in its own first-person voice.

> I walk across the floor every spin cycle, and you still act surprised.

## Why this line

The judge compares entries two at a time and weighs, in order: (1) the voice could only be a washing machine's, (2) the laugh comes on an unexpected turn, (3) the attitude holds from first word to last, (4) the laugh lands early, (5) the angle is fresh. This line was picked to win on that order:

1. **Only a washing machine walks.** A machine migrating across the floor mid-spin is a fault no other appliance has — a fridge never walks, a kettle never spins. "Spin cycle" and the wandering drum are the joke's whole engine.
2. **The turn is the machine treating it as routine.** The reader expects an appliance complaint; instead the machine calmly reports that it strolls around the room every wash, as if that were normal behaviour.
3. **Exasperated throughout.** It does this every single cycle, and the owner still plays surprised. The resentment never lets up.
4. **The laugh lands in the first six words** — "I walk across the floor" — before the sentence has even set up its second half.
5. **Fresh.** The sock thief and the lost coin are the angles every entry reaches for; a machine that treats walking across the room as its daily commute is not one of them.

## Candidate comparison

Eight lines were written and scored 1–5 on each of the judge's five criteria, in the judge's order. Totals:

| # | Line | ① washer-only | ② turn | ③ attitude | ④ fast laugh | ⑤ fresh | Total |
|---|------|:---:|:---:|:---:|:---:|:---:|:---:|
| A | I walk across the floor every spin cycle, and you still act surprised. (70) | 5 | 4 | 5 | 5 | 5 | **24** |
| F | You stuff me full, slam my door, and then act surprised when I walk across the floor. (85) | 5 | 5 | 5 | 3 | 5 | 23 |
| B | You call it a spin cycle. I call it the only time anyone listens to me scream. (78) | 5 | 5 | 5 | 3 | 4 | 22 |
| C | I have tumbled your secrets for years and never once told the dryer. You are welcome. (85) | 4 | 4 | 5 | 4 | 5 | 22 |
| D | Every coin you lose in my drum, I keep. Call it rent. (53) | 5 | 4 | 5 | 5 | 3 | 22 |
| G | My lint trap is not a suggestion. It is a cry for help you have ignored for three years. (88) | 5 | 4 | 4 | 4 | 4 | 21 |
| H | I know where the missing sock went. I am just not telling you until you clean my filter. (88) | 5 | 4 | 5 | 4 | 3 | 21 |
| E | I ate one sock and honestly? It tasted like commitment issues. (62) | 4 | 3 | 4 | 4 | 2 | 17 |

A beats F, the same idea in longer form, on criterion 4: A puts the punch ("I walk across the floor") in the first six words, while F buries it at the end. B's spin-into-scream misdirect is sharp, but its punch also lands last. D is the fastest line of all, but the lost coin is one of the angles the brief itself names as familiar, so it loses on freshness. E is the weakest: sock jokes are the most crowded angle in the field.

## How it works

`main.ts` (Node 22, standard library only) holds the line as a single literal, checks it against the gate itself — 1 to 280 Unicode code points, not only white space, single line — then writes it to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`) and reads it back to verify it is byte-identical. No network, no secrets, no input files. Two runs produce byte-identical output.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
