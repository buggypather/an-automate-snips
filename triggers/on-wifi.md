# Trigger: the phone joins a Wi-Fi network

```
1. Wi-Fi network connected                   (Connectivity)
   Proceed: When changed
   Network name: "HomeNet"                   exactly as the phone shows it; empty for any
   Network name (output) → ssid
   YES → your action   (connected)
   NO  → 1             (disconnected: wait again)
```

- **Needs:** Location on, and Automate's location privilege (Android only tells apps the Wi-Fi's name then).
- **Gives:** `ssid`.
- For "when I leave home", use the **NO** dot for the action instead.
