# Recipe: a text mentioning "invoice" becomes an email draft to yourself

[text-from](../triggers/text-from.md) + [email-draft](../actions/email-draft.md)

```
Flow beginning → 1

1. SMS received
   Phone number (output) → sender
   Message (output)      → msg
   OK → 2
2. Expression true
   Value: contains(lowerCase(msg), "invoice")   ← the word to look for
   YES → 3   NO → 1
3. Compose e-mail
   To: "you@example.com"                        ← your address
   Subject: "Text from " ++ sender
   Message: msg
   OK → 1
```
