# Action: an email, filled in, in your email app

```
Compose e-mail                               (Messaging)
   To: "you@example.com"
   Subject: "Text from " ++ sender
   Message: sender ++ " wrote: " ++ msg
   OK → next
```

Nothing is sent: your email app opens with it filled in. Tap Send, or go Back to keep it as a
draft. (Automate's **E-mail send** and **Gmail send** do send by themselves; they're left out here
on purpose.)
