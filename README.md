# Jessy JAQ's · Landing page

Demo landing page for **Jessy JAQ's**, a pizza place in Aguascalientes ("Simply Better Pizza").
Static site: a single `index.html` plus `assets/logo.jpg`, with no build step and no dependencies.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FCristobal-Rivera-Moreno%2Fjessy-jaqs&project-name=jessy-jaqs&repository-name=jessy-jaqs)

> The button works once the repository `Cristobal-Rivera-Moreno/jessy-jaqs` exists on GitHub.

## What's on the page

| Section | Content |
|---|---|
| Top bar | Live open/closed status (Aguascalientes time zone), WhatsApp number and Instagram handle |
| Hero | Launch of the new **Pepperoni Extra Queso**: "Aguascalientes, el antojo tiene nuevo nombre" |
| Menu | 4 pizzas and 2 sides with photo carousels and category filters. "Lo quiero" opens WhatsApp |
| Promo | Martes de Pepperoni: 2x1 on medium pizzas |
| Order builder | Pizza, crust, size and quantity give a live total, sent by WhatsApp |
| Videos | Video player with a playlist and an Instagram call to action |
| How to order, FAQ, Location | 4 steps, frequently asked questions, hours, and a Google Maps embed for Av. Universidad #737-A, Col. Fátima |
| Chat | Assistant that **takes the order step by step** (pizza → size → quantity → side → name), shows the total and hands off to WhatsApp |

## How orders reach the business

The business takes orders by **WhatsApp at 449 439 0780** (`WHATSAPP_NUMBER = "524494390780"` at the top of the `<script>` in `index.html`). Every order button opens WhatsApp with the order already written; the customer just presses send.

The number also appears in the top bar, the contact section, the footer and the structured data (`telephone`). Instagram (`@jessy.jaqs`) stays linked as a social profile.

To switch orders back to Instagram DM, set `WHATSAPP_NUMBER` to `""`. Instagram can't prefill a DM, so the buttons then copy the order to the clipboard, open `ig.me/m/jessy.jaqs` and show a notice telling the customer to paste it. The button labels and texts would need to say "DM" again.

## Placeholder content to replace

All of this is sample content for the client presentation:

- **Prices, pizzas and sides:** the `MENU` and `PHOTOS` constants in the script
- **Size multipliers:** `SIZES`
- **Hours:** `SCHEDULE`, plus the hours table, FAQ and footer. Sample hours: Tue–Sun 13:00–22:30
- **Promotion:** the 2x1 on Tuesdays
- **Photos and videos:** Wikimedia Commons (Creative Commons licences). Replace them with the business's own material.

## Deploy

**Credentials and access you need**

| What | For |
|---|---|
| A GitHub account with access to `Cristobal-Rivera-Moreno` | Create the `jessy-jaqs` repo and push this folder |
| A Vercel account (sign in with that GitHub account) | Import the repo. Vercel asks for permission to read it |
| *(Optional)* Access to the domain's DNS | Point a custom domain at Vercel |

No environment variables, API keys or secrets are needed: it's a static site.

**Steps**

1. Create an empty repo named `jessy-jaqs` on GitHub.
2. From this folder:
   ```bash
   git init && git add . && git commit -m "feat: Jessy JAQ's landing page"
   git branch -M main
   git remote add origin git@github.com:Cristobal-Rivera-Moreno/jessy-jaqs.git
   git push -u origin main
   ```
3. Click **Deploy with Vercel** above, or go to Vercel → *Add New → Project* → import `jessy-jaqs`.
   - Project name: keep **`jessy-jaqs`**. Vercel project names must be lowercase (letters, digits, `.`, `_`, `-`).
   - Framework preset: **Other**. Leave the build command and output directory empty.
4. Every push to `main` redeploys automatically.

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000. Copying to the clipboard needs `localhost` or HTTPS; it already works on Vercel.
