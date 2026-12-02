# base-image-choice

People choosing a base image from the approved list.

The image is copied from the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/base-image-choice
```

Manual:

```bash
cp -r skills/base-image-choice ~/.claude/skills/base-image-choice
```

## Command

```bash
python skills/base-image-choice/scripts/check.py check skills/base-image-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
