# Recipe: on home Wi-Fi, the ringer goes quiet

[on-wifi](../triggers/on-wifi.md) + [volume](../actions/volume.md) + [toast](../actions/toast.md)

```
Flow beginning → 1

1. Wi-Fi network connected
   Proceed: When changed
   Network name: "HomeNet"                    ← your Wi-Fi's name
   YES → 2   NO → 4
2. Audio volume set
   Audio stream: Ring    Volume: 1
   OK → 3
3. Toast show
   Message: "Home: quiet mode"
   OK → 1
4. Audio volume set                           left home: back up
   Audio stream: Ring    Volume: 5
   OK → 1
```
