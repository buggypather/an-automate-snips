# Trigger: the battery drops under a level

```
1. Battery level                             (Battery & power)
   Proceed: When changed
   Minimum level: 0
   Maximum level: 20                         the level to warn under
   Current level (output) → level
   YES → 2   (it's now 20 or under)
   NO  → 1   (it went back above: wait again)

2. Battery charging                          (Battery & power) not if it's charging
   Proceed: Immediately
   YES → 1
   NO  → your action
```

Join the action's last OK back to **1**: it then waits for the level to go up and down again, so it
fires once per drop, not over and over.

- **Gives:** `level` (the percentage).
