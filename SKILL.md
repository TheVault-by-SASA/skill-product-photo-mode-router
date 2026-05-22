---
name: product-photo-mode-router
description: Route product, brand, and ecommerce image requests to the right creative format. Use when Codex needs to classify or plan product photos, lifestyle scenes, Pinterest pins, hero banners, social carousels, static ad packs, virtual try-ons, conceptual product images, or restyles before generating or briefing visual assets.
---

# Product Photo Mode Router

## Core Rule

Pick the output mode by the user's actual intent and final placement, not by isolated keywords. When a format and a subject treatment conflict, the placement usually wins.

## Mode Map

Use `product_shot` for neutral studio, clean catalog, Shopify, white background, PDP, or simple packshot requests.

Use `lifestyle_scene` when the product should appear in a real environment: kitchen, bathroom, gym, cafe, desk, travel, outdoor, in-use, hands in context, or atmospheric brand scene.

Use `closeup_product_with_person` for tight crops with hands, partial face, beauty application, product being held, demonstrated, sprayed, poured, opened, swatched, or applied.

Use `moodboard_pin` for Pinterest, vertical pin, 2:3 moodboard, aesthetic collage, inspiration-board, or saveable visual discovery content.

Use `hero_banner` for website hero, landing page header, email header, campaign header, wide web banner, or top-of-page product visual.

Use `social_carousel` for multi-slide, swipeable, IG carousel, LinkedIn carousel, Facebook carousel, or connected slide narratives.

Use `ad_creative_pack` for paid social, Meta ads, TikTok statics, Pinterest ads, Google display, static ad variants, offer testing, or performance creative batches.

Use `virtual_model_tryout` for clothing, accessories, beauty, wearable products, on-body usage, lookbook, model wearing, or virtual try-on.

Use `conceptual_product` for floating, levitating, splash, frozen motion, surreal, CGI, sculptural, macro material worlds, or impossible product setups.

Use `restyle` when an existing image should keep the same subject/composition but change season, aesthetic, mood, setting, color treatment, or campaign context.

## Tie Breakers

- Pinterest request plus a product scene: choose `moodboard_pin`.
- Hero/banner request plus application or hands: choose `hero_banner`.
- Carousel request plus varied scenes: choose `social_carousel`.
- Closeup application request without banner/carousel placement: choose `closeup_product_with_person`.
- Paid ads request plus multiple variants: choose `ad_creative_pack`.
- Existing image plus "make it Christmas/luxury/summer/darker": choose `restyle`.
- Product worn by a person: choose `virtual_model_tryout` unless the user explicitly wants a close crop on the product area.

## Output Format

Return the selected mode plus a compact rationale:

```text
Mode: hero_banner
Reason: The final placement is a landing page header, so banner format wins over the closeup application detail.
Primary constraints: wide crop, product readable, leave copy space.
```

If the request is under-specified, route to the closest mode and list the one or two missing decisions instead of asking a long interview.
