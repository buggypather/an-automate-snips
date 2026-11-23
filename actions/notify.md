# Action: a notification

```
Notification show                            (Interface)
   Title: "Battery low"
   Message: "It's at " ++ level ++ "%"
   OK → next
```

**Tap to do something:** set Proceed to **When dismissed**. Then **YES** goes on when it's tapped,
and **NO** when it's swiped away, so it works as a "do it?" button (see the
[where-are-you recipe](../recipes/where-are-you-reply.md)).
