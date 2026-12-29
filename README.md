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

1. Give the evidence for each sentence.
2. Make the speakers and their way of speaking changeable in the settings.
3. Write impressions and experiences of the person who recorded it only when they are in the notes.

## Not in scope

- Making the voice.
- Writing terms of a game into this repository.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The settings of the speakers | The plan of each subject |
| The way of speaking that people like | The research "Know-how of videos that people like" |

## Rules for a wrapper

The original tool: Claude Code

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here. This has not been checked yet.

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
