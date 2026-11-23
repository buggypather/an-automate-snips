# Recipe: a text asking "where are you" offers a reply; tap the notification to send it

[text-from](../triggers/text-from.md) + [notify](../actions/notify.md) + [send-text](../actions/send-text.md).
Nothing is sent unless you tap.

```
Flow beginning → 1

1. SMS received
   Phone number (output) → sender
   Message (output)      → msg
   OK → 2
2. Expression true
   Value: contains(lowerCase(msg), "where are you")
   YES → 3   NO → 1
3. Notification show
   Proceed: When dismissed
   Title: sender ++ " asks where you are"
   Message: "Tap to reply: On my way, see you soon."
   YES → 4   (tapped)
   NO  → 1   (swiped away: nothing sent)
4. SMS send
   Phone number: sender
   Message: "On my way, see you soon."        ← your reply
   OK → 1
```
