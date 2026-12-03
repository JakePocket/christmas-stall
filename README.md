# Christmas Spin & Win

A till and prize wheel for Link and Marcus's stall at the pub Christmas fair. Plain HTML, no internet needed once it is on the iPad.

## Run it on the Mac

`python3 -m http.server 8816 --directory christmas-stall` (or the `christmas-stall` entry in Localhosts), then open http://localhost:8816.

## How it works

0. It opens on a **holding screen** (fairy lights, a sleigh, Link and Marcus in Santa hats, TOUCH TO START). It comes back by itself after 60 seconds with no taps and an empty basket, or tap the title on the till to show it. It plays sleigh bells and a bit of "We Wish You a Merry Christmas" as it appears.
1. Tap the item buttons to fill the basket (tap more than once for more of the same, the minus button takes one off). Items: Santa glasses £2.50, hair band £2, music box £3, pen £1, straw £1.50, coffee cup £4.
2. **Paid! Spin time** shows the total, a change helper, and asks who is spinning: a kid (ice cream wheel) or a grown-up (drink wheel).
3. Tap SPIN or flick the wheel. The golden slice wins the prize.
4. Tap the name at the top to switch who is serving. Each kid's sale count shows next to their name.

## Odds

- The golden slice is sized by spend: `chance = prize budget % × spend ÷ prize cost`, capped (default 50%).
- Default prize budget is 20%, so on average about 20p of every £1 goes on prizes.
- Each spin picks a random point on the wheel and the slice under it is the result, so what people see is the real chance.
- Prize stock is the hard limit. When it runs out the golden slice disappears. Worst case = stock × cost for both prizes (shown in settings).

## Grown-ups' settings

Hold the ⚙️ cog for about a second, then enter the PIN (default **1225**). Change prices, prizes, costs, stock, odds, wheel slices, names, holding screen timer and PIN. Add a photo of each seller under **Photos** (camera or photo library); photos are cropped square and kept on the iPad only, never in this repo. See takings, prizes given and per-kid totals, remove mistaken sales, run practice spins, or start a new day.

Everything is saved on the iPad itself (browser storage). Nothing is sent anywhere.

## Getting it onto the iPad (offline)

The iPad needs to load it once over HTTPS, then it works with no connection:

1. Put this folder on any HTTPS static host (for example Netlify Drop or GitHub Pages).
2. On the iPad, open the link in Safari, tap Share, then **Add to Home Screen**.
3. Open it from the Home Screen icon once while still online so it caches.
4. Turn on Airplane Mode and open it again to check it works offline.

On the day: Settings > Display & Brightness > Auto-Lock > Never, and consider Guided Access (triple-click) so the kids can't leave the app.

If you change any file after installing, bump `CACHE` in `sw.js` so the iPad picks up the new version next time it is online.
