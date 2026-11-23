# Recipe: when the Uber app says your ride is arriving, the phone says it out loud

[notification-from](../triggers/notification-from.md) + [say](../actions/say.md) + [vibrate](../actions/vibrate.md)

```
Flow beginning → 1

1. Notification posted
   Proceed: When transition
   Package: "com.ubercab"                     ← another app's package for other rides or deliveries
   Title (output) → title    Message (output) → text
   YES → 2   NO → 1
2. Expression true
   Value: contains(lowerCase(title ++ " " ++ text), "arriving")
   YES → 3   NO → 1
3. Speak
   Text: "Your ride is arriving"
   OK → 4
4. Vibrate
   OK → 1
```
