# Recipe: when Mom texts, the phone says so and WhatsApp opens

[text-from](../triggers/text-from.md) + [say](../actions/say.md) + [open-app](../actions/open-app.md)

```
Flow beginning → 1

1. SMS received
   Phone number: "+15551234567"              ← Mom's number
   Phone number (output) → sender
   OK → 2
2. Speak
   Text: "Text from Mom"
   OK → 3
3. App start
   Package: "com.whatsapp"                   ← any app
   OK → 1
```
