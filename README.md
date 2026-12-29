# reelweave-script

[日本語](README.ja.md)

Scripts. It writes the text of live commentary, explanations, and small talk.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** a wrapper of Claude Code
- **Use on its own:** when you want only the text of an explanation for a video that you have.

## Data passed on

- **Takes:** the structure, the proposed cuts (optional), signals, terms and their readings, notes of the person who recorded it, and the settings of the speakers
- **Gives:** the script (number of the sentence, speaker, text, time to speak, evidence, and feeling)

The time to speak is in seconds of the original footage. The names and the contents follow [the shape of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) in `reelweave-core` (Japanese).

## Required (rough draft)

1. Give the evidence for each sentence that states a fact. Do not write a fact without evidence. Mark the sentences that state no fact, such as reactions and calls to the viewer, as having no evidence.
2. Make the speakers, their way of speaking, and who they speak to changeable in the settings.
3. Write impressions and experiences of the person who recorded it only when they are in the notes.

## Not in scope

- Making the voice.
- Writing terms of a game into this repository.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The settings of the speakers | The plan of each subject |
| The way of speaking that people like | The research "Know-how of videos that people like", and the response to the published sample |

## To check with a sample made by hand

These ways of writing are all still guesses, so they are not requirements.

- Leave out the terms of the subject, instead of rephrasing them.
- Speak as if explaining to someone watching next to you.
- Say at the start what the challenge is, and what counts as success and failure.
- Tell how hard it is in one sentence that viewers can try on the spot.
- Do not say whether it succeeds until that scene.

Count the following while making the sample.

- Which sentences could not be given evidence, and how many were there?
- How many sentences had a voice longer than the scene?

Look at the following in the response of viewers after the sample is published.

- How far did people watch? At which sentences did many of them stop?
- What did the comments say about what is impressive, how hard it is, and the way of speaking?

When there are too few views or comments to tell, leave it as a guess.

## Rules for a wrapper

The original tool: Claude Code

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them in [Terms of the original tool](#terms-of-the-original-tool).

## Terms of the original tool

Checked in the official documents on 2026-12-30. This is not legal advice. Check them again before using the tool.

| Checked | Result | Source |
|---|---|---|
| Conditions of use | The consumer terms apply to personal plans (Free, Pro, Max, Ultra), and the commercial terms to Team, Enterprise, and the API. The usage policy applies to both | [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) |
| Calls from a program | The consumer terms forbid automated access, except with an API key or where it is explicitly permitted. The official documents, on the other hand, describe how to use `claude -p` from scripts. The limits of personal plans assume ordinary use by one person | [Consumer terms](https://www.anthropic.com/legal/consumer-terms) (effective 2025-10-08), [Run Claude Code programmatically](https://code.claude.com/docs/en/headless), [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) |
| Use by other people | A tool may not send requests with a personal plan on behalf of its users, or keep their login information. Users may log in to an unmodified Claude Code themselves. Shipping it in a product, or running it inside one, requires agreeing to the commercial terms | [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) |
| Rights to the script | As long as the terms are followed, the rights of Anthropic to the output pass to the user. The user is responsible for having the rights to the input, and for checking that the output is correct | [Consumer terms](https://www.anthropic.com/legal/consumer-terms), [Commercial terms](https://www.anthropic.com/legal/commercial-terms) (effective 2025-06-17) |
| Handling of the input | With a personal plan, it may be used to train models unless the user opts out in the settings. Even then, feedback and what is flagged for a safety review are used. Under the commercial terms, it is not used for training | [Consumer terms](https://www.anthropic.com/legal/consumer-terms), [Commercial terms](https://www.anthropic.com/legal/commercial-terms) |
| Saying that AI was used | Pretending to be a real person, or making up a person, to mislead people about who made something or to make them take an AI for a human is forbidden. No rule that asks for a notice on the script of a video was found in what was read | [Usage policy](https://www.anthropic.com/legal/aup) (effective 2026-12-08) |

This leads to the following.

- Do not put Claude Code into this repository. Users install it themselves and log in with their own plan. This tool does not take login information.
- Tell users that the notes of the person who recorded it are sent to Anthropic.

Not clear from the documents:

- Whether calling `claude -p` from this tool with a personal plan counts as "explicitly permitted". It was read as permitted, because the official documents describe it, but no sentence says so.
- Whether this tool, once other people use it, counts as a "product or service" that needs an API key.

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
