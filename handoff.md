# Handoff: «Тепла скибка» bakery page

Updated: 30 December 2026

## Goal

A one-page website in Ukrainian for the bakery «Тепла скибка». The main thing a visitor should do is phone +38 (000) 000-00-00 and place an order. The page must look like `prototype.html`, use only facts from `brief.md`, and work on a phone 375 px wide.

This is a class exercise: the bakery, prices, address and phone number are made up.

## What is done

- `index.html` is built with all the blocks from the brief, plus a photo gallery and a photo of a map.
- The bakery name is next to the logo, and the opening hours are above the first button.
- On tablets (768–1023 px) the menu has its own row, because the longer header squeezed it.
- The page title, description and tab icon (the logo) are in place.
- All photos are in place: three cakes and two gallery photos were added from Unsplash on 30 December.
- The page uses lighter photo copies, 995 KB for 12 photos. Photos below the first screen load as the visitor scrolls.

Checked in a preview on the computer:

- All 11 links and buttons work. The five phone links use `tel:+380000000000`.
- Everything fits at 375 px, with both the real font and the backup font.
- Prices, weights, order times, address, hours and phone match the brief.

Not checked: a real phone, a real call, loading speed on a mobile connection, and the font loading from Google Fonts on the page itself. The font link responds, and the font was tested from a built-in copy.

## Files

| File | Status |
|---|---|
| `index.html` | new, the finished page |
| `img/light/` | new, lighter copies of all 12 photos; `map.jpg` there is also cropped |
| `cake-berry.jpg`, `cake-chocolate.jpg`, `cake-honey.jpg`, `dough.jpg`, `loaves.jpg`, `map.jpg` in `img/` | new, larger copies from Unsplash, 1200–1600 px wide |
| `handoff.md` | new, this file |
| `brief.md`, `img/design.md`, `prototype.html` | not changed |
| original photos and `logo.png` in `img/` | not changed |

To publish, upload `index.html` and the `img` folder together, including `img/light`.

## Decisions

1. **Photos are linked from the `img` folder**, not stored inside the page.
2. **The added photos are stock photos from Unsplash**, like the ones in the brief. They do not show this bakery's own cakes.
3. **The second button says «Подивитися випічку»**, as in the brief. The prototype says «Подивитися меню».
4. **The gallery and map stay**, to match the prototype, although the brief doesn't list them.
5. **The font loads from Google Fonts**, as `design.md` says. Without internet, Georgia shows instead.
6. **Spacing follows the list in `design.md`.**
7. **A few sizes from the prototype stay, although they differ from `design.md`**: contacts text on a computer (20 px), phone menu links and header phone number (20 px), the «Меню» button (52 px high), the phone number in «Контакти» shown as a link on a computer, and the first screen's top and bottom space on a phone.
8. **The steps in «Як замовити» have large numbers, line icons and arrows.** The icons are drawn in the page code (SVG) and use only the colors from `design.md`. The steps stand in a row from 1024 px and in a column below that.
9. **«Контакти» has a photo of an old map** (Berlin, 1884) with the label «Карта для прикладу», because the address is made up and has no city.
10. **Page sections have patterned backgrounds** (wheat, croissant, bread, cupcake) in cream, sand and dark brown, with a scalloped top edge. This was the user's request, because the page looked too plain. The colors come from `design.md`; the pattern is SVG inside the page code.
11. **Delivery is not mentioned**, because the brief marks it as unconfirmed.

## Open questions

1. Is there delivery? The brief says «[ПЕРЕВІРИТИ]».
2. Which city is the bakery in? The address has no city.
3. Will there be a real map later? It needs a real address.
4. Should the header stay visible while scrolling? On a phone the page is about seven screens long, and the menu is only at the top.
5. Will the page be published? If so, it needs a real phone number and address, and photos of the real cakes.

## Photo credits for the added photos

All are free to use under the Unsplash License, except the map, which is CC0 (public domain).

| File | Author | Page |
|---|---|---|
| `cake-berry.jpg` | Aneta Voborilova | https://unsplash.com/photos/mlcm6qi9Bu8 |
| `cake-chocolate.jpg` | Umesh Soni | https://unsplash.com/photos/LDnmyOaA-ew |
| `cake-honey.jpg` | Diliara Garifullina | https://unsplash.com/photos/diVU8-tGO0U |
| `dough.jpg` | Theme Photos | https://unsplash.com/photos/Hx7xdwhj2AY |
| `loaves.jpg` | DDP | https://unsplash.com/photos/HJ3tXZpY1Qw |
| `map.jpg` | Max Noß, 1884; Museum of Architecture, Berlin Institute of Technology, via Europeana | https://unsplash.com/photos/6Miezu978Z0 |

## Next step

Open the page on a real phone and try the call button. Nobody has checked this yet.
