---
name: page-rules
description: Rules for the «Тепла скибка» bakery page. Use every time you add, change or check anything on index.html, such as text, prices, colours, fonts, pictures, buttons, phone numbers or links, even for a one-line edit.
---

# Page rules

Before you edit, read `brief.md` and `img/design.md`. After you edit, check the page against all six rules.

## Rules

1. **Facts come only from `brief.md`.** This covers prices, weights, order times, address, opening hours, phone number and what the bakery offers. If a fact is missing or marked `[ПЕРЕВІРИТИ]`, don't guess: ask the user.
2. **Colours and fonts come only from `img/design.md`.** Use the colour variables, such as `var(--crust)`, and follow the table of text sizes. Don't add new colours or fonts.
3. **Every picture has a clear description in Ukrainian.** Write in `alt` what the picture shows: `alt="Рум’яні круасани на пергаменті"`, not `alt="фото"` and not an empty `alt`.
4. **A button says what it does.** Write «Замовити телефоном» or «Подивитися випічку», not «Натисніть тут» or «Далі».
5. **A phone number opens a call.** Every phone number on the page is a link with the full international number and no spaces: `<a href="tel:+380000000000">+38 (000) 000-00-00</a>`.
6. **File paths are relative.** Write `img/light/bread.jpg`, not `/img/light/bread.jpg`, `C:\...` or a full web address of this site. Capital letters must match the file name exactly, because GitHub Pages treats `Bread.jpg` and `bread.jpg` as different files.

## If a request breaks a rule

Say which rule it breaks and suggest an option that follows it. Break the rule only if the user confirms.

## When you finish

Tell the user in one or two sentences what you checked, and list anything that still breaks a rule.
