# jwt-check

People reviewing the algorithm a token config allows.

The alg is EdDSA, ES256, or RS256.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/jwt-check
```

Manual:

```bash
cp -r skills/jwt-check ~/.claude/skills/jwt-check
```

## Command

```bash
python skills/jwt-check/scripts/check.py check skills/jwt-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
