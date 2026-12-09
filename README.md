[README.md](https://github.com/user-attachments/files/36093594/README.md)
# Ozwell Lobby Screen

The slideshow on the front desk lobby TV. Everything (text, photos, fonts) lives in one file: `index.html`.

## How to make a change

1. Open `index.html` here on GitHub and click the pencil icon (Edit).
2. Use **Ctrl/Cmd + F** to find the words you want to change (class names, times, instructor names, banner text).
3. Change only the words between the tags. Leave the `<` `>` parts alone.
4. Click **Commit changes** and write a short note, like "Update Thursday Hot Room times."
5. Netlify publishes the new version in about a minute. Refresh the TV.

Tip: the file is large because the photos are built in. If the editor feels slow, scroll with Find rather than by hand.

## Where things are

| What | Search for |
|---|---|
| New classes slide | `newcls` |
| PiLattes banner | `pil-banner` |
| Birthdays | `bday` |
| Slide captions (Train, Recover, Strength…) | the caption text itself |
| How long a slide stays up | `data-dur` (milliseconds, 25000 = 25 sec) |
| Slide that ends on a date | `data-until` (YYYY-MM-DD) |

## Rules

- Promotions and pricing need Gemi's approval before they go up.
- Don't change the logo.
- Brand colors: Dark Blue `#294359`, Cool Blue `#00ADC9`, Hot Red `#EF3755`.
- Made a mistake? Open **History**, find the last good version, and restore it.
