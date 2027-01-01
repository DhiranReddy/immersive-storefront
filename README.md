<h1 align="center">Immersive Storefront</h1>

<p align="center">
  <b>Interactive product websites that people play with, and can actually order from.</b>
</p>

<p align="center">
  <a href="SKILL.md"><b>Read the skill</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="https://dhiranreddy.cyou">Portfolio</a>
</p>

<p align="center">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-Skill-D97757">
  <img alt="Sections: 13" src="https://img.shields.io/badge/Sections-13-0a5c36">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-000">
</p>

---

## What it does

Most 3D product sites are a pile of effects with no shop behind them. This skill has Claude pick one physical idea, such as weight or layers, build a plain shop that works without animation, and then add three to five interactive sections that each lead to an order.

> By **Dhiran Reddy**.

## Before and after

![SnapKart, first the original plain shoe shop, then the rebuilt one: a shoe in front of a giant word, a shoe that comes apart, a menu book, shoes piled on a red scale, a pair turning on a steel tray, posters that tear in half, and a packed box.](examples/before-after.webp)

[SnapKart](https://github.com/DhiranReddy/e-commerce-website), my practice shoe shop, before and after.

- **One idea:** weight. Shoes are sold by the gram, so the scale, the receipt and the cart all show it.
- **Ten full-screen scenes,** each with its own colour and one thing to do. Every one leads to the same cart.
- **A real shop underneath.** It works with the keyboard and with reduced motion.
- **Rendered, not live 3D.** The shoes are pictures rendered in Blender, so knit, stitching and rubber look like themselves. They are not photos.

It is a demo: prices and weights are samples, and no payment is taken. The rebuilt version is not in the SnapKart repo yet. Shoe model: "Materials Variants Shoe" by Shopify, from the Khronos glTF Sample Assets, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), split into parts, given new materials and recoloured.

## What it covers

| Area | Included |
|---|---|
| **Sections** | Hero carousel, exploded view, menu tabs, tray builder, portion picker, tear-off offers, photo mosaic, receipt checkout, packed bag, weigh it, spin it, turning wall, playful footer |
| **Technique** | Cut-out photos first, then 2D physics, then rendered frames, and live 3D only when it is needed |
| **The shop** | One cart, server-side prices, safe ordering, admin panel |
| **Speed and access** | Scenes load late, keyboard and reduced motion supported, photo fallback |

## Install

**Claude Code, for all your projects**

```bash
git clone https://github.com/DhiranReddy/immersive-storefront ~/.claude/skills/immersive-storefront
```

**With the skills CLI**

```bash
npx skills add DhiranReddy/immersive-storefront
```

**Claude app:** download this repo as a ZIP and upload it where you manage your skills.

## Use it

Ask in plain words:

- "Build an immersive website for my burger place"
- "Make my sneaker product page feel 3D"
- "Add an exploded view of this product that opens on scroll"

## Limits

It needs good product photos, and the exploded view needs each layer as a separate cut-out. It suits small ranges, not large catalogues.

## More skills

[Design Polish](https://github.com/DhiranReddy/design-polish) ·
[Production Ready](https://github.com/DhiranReddy/production-ready) ·
[Site Legal Check](https://github.com/DhiranReddy/site-legal-check) ·
[Premium Interactions](https://github.com/DhiranReddy/premium-interactions) ·
[Remove AI Tells](https://github.com/DhiranReddy/remove-ai-tells) ·
[Design Translator](https://github.com/DhiranReddy/design-translator) ·
[SEO Launch](https://github.com/DhiranReddy/seo-launch) ·
[Site Motion](https://github.com/DhiranReddy/site-motion) ·
[UI Library Picker](https://github.com/DhiranReddy/ui-library-picker) ·
[Archive Film](https://github.com/DhiranReddy/archive-film) ·
[Animation Toolkit](https://github.com/DhiranReddy/animation-toolkit)

## License

[MIT](LICENSE) © 2026 Dhiran Reddy
