# Recipe: at 7:30 every morning, a greeting, the battery and the weather

[daily-at](../triggers/daily-at.md) + [say](../actions/say.md) + [open-link](../actions/open-link.md)

```
Flow beginning → 1

1. Time await
   Proceed: Exact
   Time of day: 27000                         ← 7:30 (seconds after midnight)
   OK → 2
2. Battery level
   Proceed: Immediately
   Current level (output) → level
   YES → 3   NO → 3
3. Speak
   Text: "Good morning. The battery is at " ++ level ++ " percent."
   OK → 4
4. Content view
   Content URI: "https://wttr.in/"            ← a weather page for your town
   OK → 1
```
