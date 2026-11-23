# Trigger: a text (SMS) comes in

From one person, or anyone; with some words in it, or any text.

```
1. SMS received                              (Messaging)
   Phone number: "+15551234567"              leave empty for anyone
   Phone number (output) → sender
   Message (output)      → msg
   OK → 2   (or straight to your action, without step 2)

2. Expression true                           (General) only texts with these words
   Value: contains(lowerCase(msg), "call me")
   YES → your action
   NO  → 1                                   not this one: wait for the next text
```

- Write the number the way texts show it, with the country code (`"+1…"` in the US). To find it:
  run the flow once with a **Toast show** of `sender` as the action, and text yourself.
- **Needs:** Automate's "Receive SMS" privilege (it asks the first time).
- **Gives:** `sender` (their number), `msg` (the text's words).
