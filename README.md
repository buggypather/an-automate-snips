# an-automate-snips

Ready-made pieces for **[Automate](https://llamalab.com/automate/)** (LlamaLab's free Android app
where you build automations by joining blocks, no typing of code). Each piece is a few blocks,
written out block by block: which block, what to put in each box, which dot joins to what.
**Triggers** wait for something (a text from someone, the battery low, getting home); **actions**
do something (open an app, start an email, speak). Join a trigger to an action and you have your
own automation, like "when Mom texts, open WhatsApp".

Rather type a little? The same ideas as Termux scripts are in
[an-bash-snips](https://github.com/buggypather/an-bash-snips).

## Why it's safe to try

- A flow only runs when you start it, and **stops with one tap** (the flow's Stop, or ⋮ → Stop all in
  Automate). A flow that's stopped does nothing.
- **Nothing here sends anything by itself.** Emails open in your email app filled in, for you to send
  or keep as a draft; the one recipe that texts back asks you first with a notification button.
- Nothing here needs root, changes system settings, or deletes files.
- Automate asks before it gets each permission ("privileges"): reading texts, notifications and so
  on. You can take them back in its settings.
- Try a piece with a **Toast show** block in place of the real action first, to see when it fires.

## How to read a piece

```
1. SMS received                        ← the block's name, as in Automate's block list
   Phone number: "+15551234567"        ← what to type in its boxes (text goes in quotes)
   Message → msg                       ← an output: tap the box, give the variable a name
2. Expression true    msg contains "call me"
   YES → 3   NO → 1                    ← which dot joins to which block
```

Blocks have dots: **OK** (go on), and decision blocks have **YES** and **NO**. Join a dot to the next
block by dragging it. The **Flow beginning** block (every new flow has one) joins to block 1.

**Variables** carry things from one block to the next: `msg` from SMS received can go in an action's
box, like `"Text from " ++ sender ++ ": " ++ msg` (`++` joins text).

## Putting pieces together

1. In Automate, **+** for a new flow. It has a Flow beginning block.
2. Add the trigger's blocks and join them as its page says. Its last **OK** (or YES) dot is "it
   happened".
3. Add the action's blocks and join that dot to the first one.
4. Join the action's last **OK** dot back to the trigger's first block, so it waits for the next time.
5. Save, then **Start**. Automate shows a notification while flows run.

Several actions: join them in a row (one's OK to the next's start), then back to the trigger.

## Triggers

| Piece | Fires when | Gives |
|---|---|---|
| [text-from](triggers/text-from.md) | a text comes in (from someone, with some words) | `sender`, `msg` |
| [notification-from](triggers/notification-from.md) | an app shows a notification | `title`, `text` |
| [battery-below](triggers/battery-below.md) | the battery drops under a level | `level` |
| [on-wifi](triggers/on-wifi.md) | the phone joins a Wi-Fi network | `ssid` |
| [daily-at](triggers/daily-at.md) | a time of day | |
| [call-from](triggers/call-from.md) | someone is calling | `caller` |

## Actions

| Piece | Does |
|---|---|
| [open-app](actions/open-app.md) | opens an app |
| [email-draft](actions/email-draft.md) | your email app with a new email filled in |
| [notify](actions/notify.md) | a notification (with a button, optionally) |
| [send-text](actions/send-text.md) | sends a text, after asking you |
| [say](actions/say.md) | says something out loud |
| [vibrate](actions/vibrate.md) | buzzes |
| [toast](actions/toast.md) | a short message on screen |
| [open-link](actions/open-link.md) | a web page, map, phone number… |
| [torch](actions/torch.md) | the flashlight on or off |
| [volume](actions/volume.md) | ringer, notification or music volume |
| [log](actions/log.md) | a dated line in a text file |

## Recipes (whole flows)

- [Mom texts → WhatsApp opens](recipes/text-from-mom-opens-whatsapp.md)
- [A text about an invoice → an email draft to yourself](recipes/text-keyword-to-email-draft.md)
- [Battery low → notification, buzz, spoken warning](recipes/low-battery-warning.md)
- [Home Wi-Fi → quieter ringer](recipes/home-wifi-quiet.md)
- [Every morning at 7:30 → greeting and weather](recipes/morning-briefing.md)
- [Ride arriving → said out loud](recipes/ride-arriving.md)
- [A text asking "where are you" → a reply, if you tap Yes](recipes/where-are-you-reply.md)

Block names and boxes are from Automate's own documentation
([llamalab.com/automate/doc/block](https://llamalab.com/automate/doc/block/)); if a box is named a
little differently in your version, the block's ⓘ help says what it's for. Something wrong or
missing? Open an issue.

## License

MIT. Use, change and share them.
