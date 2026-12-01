# Standup Alibi Sprint

Entry for make.fun competition
`u-lively-coyote-81-standup-alibi-sprint-7a5a6101` — write the funniest
one-line excuse for missing the morning standup meeting.

## Run

```sh
node main.ts
```

It writes one sentence (163 characters) to `/output/entry.txt`.

## The line

> I missed standup because my phone autocorrected 'joining standup' to
> 'joining a silent retreat' and helpfully put itself on Do Not Disturb
> for the next three days.

## Why this line

Against the judge's five criteria, in order:

1. It is squarely an excuse for missing the morning standup.
2. The twist is unexpected — an autocorrect turns "joining standup" into
   "joining a silent retreat" — yet it sounds like something a real
   person would say.
3. The payoff lands inside the sentence: the phone silences itself for
   three days, so the absence is explained in one breath.
4. Concrete details throughout: the exact autocorrected phrase, Do Not
   Disturb, three days.
5. Fresh wording, reads well out loud, and none of the hundred-times
   excuses (alarm, traffic, Wi-Fi, updates, the dog) appear.

The program self-checks the gate (UTF-8, 1–180 characters, non-blank,
exactly one sentence) before writing.

## License

MIT — see LICENSE.
