# Trigger: an app shows a notification

```
1. Notification posted                       (Interface)
   Proceed: When transition
   Package: "com.ubercab"                    the app (the ⋯ next to the box picks it from a list)
   Title (output)   → title
   Message (output) → text
   YES → 2   (posted or updated)
   NO  → 1   (removed: wait again)

2. Expression true                           only notifications with these words
   Value: contains(lowerCase(title ++ " " ++ text), "arriving")
   YES → your action
   NO  → 1
```

- **Needs:** Notification access for Automate (it opens the setting the first time).
- **Gives:** `title`, `text`.
