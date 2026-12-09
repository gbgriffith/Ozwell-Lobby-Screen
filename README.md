# Ozwell Lobby Screen

The slideshow on the front desk lobby TV. The design (layout, fonts, colors, holiday decorations, animations) lives in `index.html`. **The content now comes from the Ozwell Hub**, so nobody has to edit this file for everyday changes.

## Everyday changes: use the hub

Hub → **Operations → Screens → Lobby TV** (Gemi and the managers: Grace, Becky, Tessa), or the **Lobby TV** tab on the front desk sign-in.

- **Slides**: photos and the caption beside each one, order, on/off, seconds on screen, start and end dates. Several photos on one slide = a different one each week; photos with dates (like holiday photos) show only in their dates.
- **Banners + QR**: the strip across the bottom. Paste a link and the QR code is made for you.
- **Schedule picture**: upload the new month's schedule.
- **Birthdays**: names and dates; the birthday slide shows on those days.
- **Greeting + look**: the line above "Good morning" and the design: Christmas, Winter, Valentine's, Spring, Summer, Fall or Plain, or Auto to switch with the calendar. The season styles are in the "Season designs" style block in `index.html`.
- **History**: every save, with who made it. "Put this back" restores any earlier version.

The hub shows a live preview before you save. After saving, the TV picks it up within 2 minutes. If the wifi drops, the TV keeps showing the last content it loaded.

Put `*stars*` around words to show them in the accent style (italic on captions, script on banners).

## Design changes: edit this file

Styles are in the `<style>` blocks at the top; the decorations (garland, ornaments, snow, plaid frame) are just inside `<div class="stage">`. The script at the bottom draws the slides from the hub content, so leave it as is unless you're changing how slides work.

The same file is also served by the hub at `ozwellfitness.com/staff/lobby-tv.html` for the editor's preview. After a design change here, ask Becky (or Claude) to copy it to the hub too (`public/lobby-tv.html` in the hub repo) so the preview matches.

Useful for testing: `?preview=1` (waits for the hub editor), `?feed=some-file.json` (shows content from a file instead of the hub).

## Rules

- Don't change the logo.
- Brand colors: Dark Blue `#294359`, Cool Blue `#00ADC9`, Hot Red `#EF3755`.
- Made a mistake in this file? Open **History** on GitHub, find the last good version, and restore it. Content mistakes are undone in the hub's History.
