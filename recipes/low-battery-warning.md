# Recipe: under 20% and not charging: a notification, a buzz and a spoken warning

[battery-below](../triggers/battery-below.md) + [notify](../actions/notify.md) + [vibrate](../actions/vibrate.md) + [say](../actions/say.md)

```
Flow beginning → 1

1. Battery level
   Proceed: When changed
   Minimum level: 0   Maximum level: 20        ← the level
   Current level (output) → level
   YES → 2   NO → 1
2. Battery charging
   Proceed: Immediately
   YES → 1   NO → 3
3. Notification show
   Title: "Battery low"
   Message: "It's at " ++ level ++ "%. Time to charge."
   OK → 4
4. Vibrate
   OK → 5
5. Speak
   Text: "Battery at " ++ level ++ " percent"
   OK → 1
```
