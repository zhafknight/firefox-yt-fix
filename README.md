# Firefox YouTube fix

TWRP zips that make YouTube play smoothly in Firefox on tablets with a Mali-400 GPU.

Tested on a Galaxy Note 10.1 with LineageOS and Firefox 162: YouTube inside the page went from 4–11 fps to about 30 fps.

| File | What it does |
|---|---|
| `firefox-yt-fix.zip` | Installs the fix |
| `firefox-yt-fix-REMOVE.zip` | Removes it |

## Why YouTube is slow

1. **Rounded corners.** Firefox needs OpenGL ES 3.0 to draw pages on the GPU, but the Mali-400 only supports 2.0. A plain video can still go straight to the GPU. YouTube rounds the corners of its player, which blocks that, so the processor has to redraw every frame.
2. **Video format.** The hardware decodes H.264. VP9 and AV1 are decoded on the processor, which is too slow.

## What the zip does

It adds two small files to Firefox's profile in `/data/data/org.mozilla.firefox/files/mozilla/*.default/`.

**`user.js`** changes three Firefox settings:

```js
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true); // load userContent.css
user_pref("media.mediasource.vp9.enabled", false);                      // no VP9 for streaming
user_pref("media.av1.enabled", false);                                  // no AV1
```

With VP9 and AV1 off, YouTube sends H.264.

**`chrome/userContent.css`** makes the corners of YouTube's player square, and those of videos on other sites:

```css
video { border-radius: 0 !important; }
```

The zip also:

- gives both files the same owner and SELinux label as Firefox's own files, so Firefox can read them
- keeps a copy of your own `user.js` or `userContent.css` as `.bak`, if you already had one

It does not change the ROM, the kernel, the Firefox app, or your tabs and logins.

## Install

1. Open Firefox once, so that its profile exists.
2. Copy `firefox-yt-fix.zip` to the tablet and restart into TWRP.
3. Tap **Install**, choose the zip and swipe. Leave zip signature verification off.
4. It should end with `Done. Reboot and open Firefox.`

To check it, open a YouTube video. The player's corners should be square, and **Stats for nerds** should show a codec that starts with `avc1`.

## Remove

Flash `firefox-yt-fix-REMOVE.zip` in TWRP. It deletes the two files, puts your `.bak` files back and resets the three settings.

## Good to know

- It only works with the normal Firefox release (`org.mozilla.firefox`), and TWRP must be able to read `/data`.
- Clearing Firefox's data or reinstalling Firefox removes the fix. Flash it again.
- Video can be slow for the first few minutes after a restart, and while YouTube's buttons are showing.
- A site that only offers VP9 or AV1 may not play its videos.
- If you see `ERROR: open Firefox once first`, start Android, open Firefox and flash again.
