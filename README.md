# redis-channel-allow

People publishing on a channel the app owns.

Every channel is on the app list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-channel-allow
```

Manual:

```bash
cp -r skills/redis-channel-allow ~/.claude/skills/redis-channel-allow
```

## Command

```bash
python skills/redis-channel-allow/scripts/check.py check skills/redis-channel-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
