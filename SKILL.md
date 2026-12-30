---
name: immersive-storefront
description: Build playful, interactive product websites with a working order flow, exploded product views, physics and tray builders. Use for restaurant, food or product sites that should feel 3D or immersive.
---

# Immersive storefront

Build a site where people play with the product and end up ordering it. Two things make this kind of site work: one physical idea that runs through every section, and a real shop underneath. Without the first it is a pile of effects. Without the second it is a demo nobody can buy from.

It suits a small range with strong product photos: food, drinks, cosmetics, sneakers, gadgets. It is the wrong choice for large catalogues, repeat buyers in a hurry, or a shop with no good photos. Say so if that is the case, and offer a fast, plain shop with one signature moment.

## Workflow

1. **Get the facts.** Products, prices, photos, brand, how orders are paid for and fulfilled. Use only real products and prices, or mark them clearly as samples. Never invent reviews, awards or ingredient claims.
2. **Pick the physical idea.** One property of the product that every section can use: weight, temperature, layers, pour, crunch, stacking. For example, if the idea is weight, products show grams, the tray sits on a scale, and the receipt totals it. Only use figures the owner can back up.
3. **Build the plain shop first.** Menu, cart, checkout and confirmation, working on a phone with no animation at all. Everything after this is an enhancement, so a failed script never blocks an order.
4. **Choose three to five interactive sections** from the menu below. More than that and none is remembered.
5. **Build them one at a time**, checking speed after each.
6. **Test and report** as described at the end.

If an existing site or video is given as inspiration, **watch it all the way through and list its scenes before designing anything**: what fills the screen, what moves, what the visitor touches, and what happens after. Working from memory or from a general idea of the style gives something that only partly matches. Then take the structure and the level of care. Make the name, logo, copy, photos and products the client's own.

If the user wants it to match the reference closely, small frames are not enough:

- Take sharp, full-size frames of every scene, including the opening. Early scenes are easy to miss.
- Put your scene beside the reference frame, one scene at a time, and list what differs: wall colour and texture, light, lettering, object size, where the text sits, what moves.
- Match the strength of the colours. Quietly toning them down to something safer is the change people notice first.
- Say plainly what will still differ, such as fewer products or no photos of people, before they find it themselves.

## Section menu

Each section needs one interaction and one clear way to buy. Treat each as a full-screen set with its own colour and its own object, not as another band of cards on the same background. That change of set is most of what makes these sites feel like a place.

A flat colour looks like a slide. Give each wall a material (plaster, tiles, wood, paper), one light from one side, and a soft shadow such as leaves or a window frame. Every object on it then takes its light from the same side and has a shadow where it touches the ground.

| Section | What happens | Leads to | Watch out for |
|---|---|---|---|
| **Hero carousel** | Large product in front of a huge word, one combo at a time | Add this combo | The first product must show without waiting for scripts |
| **Exploded view** | Scrolling separates the product into layers, each with a name and detail | Add this product | Keep it to about three screens of scrolling. Normal scroll, never hijacked |
| **Menu tabs** | Categories with simple cards | Add from the card | This is the most used section. Keep it plain and fast |
| **Tray builder** | Tapping an item drops it on a tray, and the total responds | Add all, with a bundle suggested when it is cheaper | Offer a list with plus and minus buttons too |
| **Portion picker** | Slices or pieces lift away as they are chosen | Add this many | Show the count and price as text |
| **Tear-off offers** | Deals peel or flip like coupons | Apply the deal | Work out the saving from real prices, never type it in |
| **Photo mosaic** | Tiles expand to show a product with a short line | Add from the tile | Do not style these as customer reviews unless they are |
| **Receipt checkout** | The order prints as a receipt beside a short form | Place order | Ask only for what delivery needs |
| **Packed bag** | The order is packed and stamped with its number | Track, or start again | Show it only after the server confirms |
| **Weigh it** | Items fall onto a kitchen scale, and the needle and total respond | Add all | The weight comes from product data, not from the physics |
| **Spin it** | Drag to turn a 3D product on a plate, and change its colour | Add this one | A set of rendered frames looks more real than a live model. Arrow keys must turn it too |
| **Turning wall** | A grid of blocks flips together to show the next photo | Add this one | Check that the blocks lie flat when still, with no gaps in the picture |
| **Playful footer** | Product shapes that can be knocked about | Order now | Decoration only, so it loads last |

## Choosing the technique

Start at the top and move down only when the effect needs it.

1. **Cut-out photos with CSS transforms.** Transparent images moved, scaled and stacked. This covers most "3D" food and product sites, and real photos look more appetising than most models.
2. **2D physics** (Matter.js or similar) for dropping, stacking and knocking things about. Draw with cut-out photos and use simple circles and boxes for collisions.
3. **Rendered frames** when the product must look real and only turns or comes apart in a planned way. Render it once in Blender, then show the pictures. This is usually the better answer for shoes, cloth, food and metal, which look like plastic in live 3D.
4. **Real 3D** (Three.js or React Three Fiber) only when people need to turn the object freely in any direction and a good model exists. A poor model looks worse than a photo. If the client has none, look for a model with a licence that allows it, such as Creative Commons Attribution, and put the credit on the page. Rendering all product images from the same model keeps colours and light consistent, but say clearly that they are not photos of the real product.

**Photos.** The exploded view needs each layer as its own cut-out, shot or edited from the same angle and light. Check this early, because it is what most often stops the effect. Use the client's photos or licensed ones, record the source, and credit where the licence asks. If images are AI-generated, tell the client: a picture that does not match what arrives is a complaint waiting to happen.

### Rendered frames

A browser has to draw a model in a few milliseconds, so it skips most of what makes a material look real. A render can take a minute over the same picture.

- **Fix the material before the lighting.** Weave, tiny fibres, stitching and slightly uneven edges do more than extra lights. Fibres that are too long look like fur.
- **Soft light plus a floor.** One large light, a weaker one opposite, and a surface below that bounces light back up. Without that bounce, white soles turn grey.
- **Turning:** 36 frames, one every 10 degrees, is smooth enough to drag. Load the first at once and the rest when the section is near.
- **Coming apart:** 36 frames tied to scroll. Keep the part names as real text over the picture.
- **Colours:** render one neutral version with a mask for each part, then colour the frames afterwards. Changing a colour then takes seconds instead of a new render.
- **Transparent WebP** at the size shown, with the contact shadow saved in the picture.
- **Check at full size on the real background.** Cropped toes, see-through parts and hard edges hide in small previews.

One model in many colours still looks like one product. If the range needs variety, it needs more models or real photos.

### Exploded view

Layers sit in one sticky stage and spread as the section scrolls. `--rest` is the layer's normal offset in pixels, and `--from-middle` is its distance from the centre layer (-2, -1, 0, 1, 2).

```css
.explode { height: 300vh; }
.explode__stage { position: sticky; top: 0; height: 100vh; height: 100svh; display: grid; place-items: center; overflow: clip; }
.layer { grid-area: 1 / 1; transform: translateY(calc(var(--rest) * 1px + var(--from-middle) * var(--p, 0) * 60px)); }
```

```js
const section = document.querySelector('.explode');
const still = matchMedia('(prefers-reduced-motion: reduce)');
let queued = false;
function update() {
  queued = false;
  const room = section.offsetHeight - innerHeight;
  const p = still.matches ? 1 : Math.min(1, Math.max(0, -section.getBoundingClientRect().top / room));
  section.style.setProperty('--p', p.toFixed(3));
}
addEventListener('scroll', () => { if (!queued) { queued = true; requestAnimationFrame(update); } }, { passive: true });
addEventListener('resize', update);
update();
```

With many layers, scale the 60px spread so the whole stack fits a phone screen. With reduced motion, show the layers already separated and shorten the section. Keep names and details as real text in the page, not inside the image. Do not put `overflow: hidden` on a parent, because it stops the sticky stage from sticking.

**From a 3D model:** split it into named parts, such as sole, upper and laces, and move each along one axis. Put it back together before the scene ends, so the last thing people see is the product. Check the widest spread on a short screen, because loose parts run off the top first.

### Physics

- Step the simulation at a fixed 1/60 second and keep the leftover time for the next frame. Uneven steps make things jump and bounce off by themselves.
- Make floors and walls thick, and drop items inside the walls. Fast objects pass straight through thin ones.
- Turn on sleeping, so settled objects stop using the processor.
- Create the scene when it is near the screen. Pause it when it leaves or the tab is hidden.
- Limit the number of objects (about 25 on phones) and cap the canvas pixel ratio at 2.
- The cart is the truth and the tray is a picture of it. Never count the objects in the scene to get a price.
- Let vertical swipes scroll the page. A physics area that traps the thumb is the most common fault on these sites.

## The shop underneath

- **One cart** shared by every section, so adding from the tray, menu or offer behaves the same. Save it so a refresh does not empty it.
- **Money as whole numbers** in the smallest unit (paise, cents). Format only for display.
- **The server decides the price.** The browser sends product IDs and quantities. The server looks up prices, applies offers, and returns the total. A price sent by the browser can be changed by anyone.
- **Placing an order** uses an idempotency key, so a double tap makes one order. Show success only after the server confirms, and after payment is verified if there is one.
- **Admin panel:** products, prices, photos, availability, offers, opening hours and order status. Protect it on the server, not only by hiding the link. Sold-out items must disappear from the tray builder and the offers too.
- **If it is a demo,** say so before checkout, take no payment, and do not collect real addresses or phone numbers.

## Speed and access

Heavy scenes lose orders on mid-range phones, so set limits and check them:

- The first screen is readable and the first "Add" button works before any physics or 3D loads. Aim for LCP of 2.5 s or less on a mid-range phone profile.
- Load each scene's code only when its section is near. Serve cut-outs as WebP or AVIF at the size shown.
- Every action also works by keyboard and with a plain button. Dragging is never the only way.
- Announce cart changes politely to screen readers. Treat decorative canvases as hidden.
- Reduced motion gives still images and the same shop.
- No sound unless the visitor turns it on.
- If WebGL or a scene fails, show the photo and keep the Add button.

## Before handing over

Test on a phone-sized screen: order from each interactive section, refresh with a full cart, double tap Place order, go offline midway, use only the keyboard, and turn on reduced motion. Change a price in the browser's request and confirm the server ignores it.

Report:

- **The idea** and which sections use it
- **What works for real** and what is still a demo
- **Measured speed**, and on what device or profile
- **Photos:** source and licence of each, and which are placeholders
- **Needs you:** photos, prices, payment account, delivery area
- **Not verified:** anything not seen running, such as feel on a real phone
