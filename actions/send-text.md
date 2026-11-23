# Action: send a text, after asking

A text can cost money and can't be taken back, so this asks first.

```
1. Dialog confirm                            (Interface)
   Title: "Send a text?"
   Message: "To " ++ sender ++ ": On my way"
   YES → 2
   NO  → next (nothing sent)

2. SMS send                                  (Messaging)
   Phone number: sender
   Message: "On my way"
   OK → next
```

**Needs:** Automate's "Send SMS" privilege. When you're sure, you can leave out block 1.
