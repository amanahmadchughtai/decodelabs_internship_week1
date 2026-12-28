# RuleBot: Rule-Based Chatbot

![Python](https://img.shields.io/badge/Python-3-blue)

Week 1 project of the DecodeLabs AI training. RuleBot holds a simple conversation using rules and pattern matching, with no machine learning.

## Features

- Matches intents (greeting, thanks, identity, mood, help) by keyword
- Uses regular expressions with word boundaries, so "yo" does not match inside "you"
- Remembers your name after "my name is ..." and uses it in later replies
- Picks replies at random so it sounds less repetitive
- Falls back to a helpful message when nothing matches

## Run it

No packages needed.

```bash
python decodelabs_week1/chatbot.py
```

Type `bye`, `exit` or `quit` to leave.

## How it works

**Input:** clean the text. **Process:** check for a name, then match an intent. **Output:** print a reply and repeat until exit.
