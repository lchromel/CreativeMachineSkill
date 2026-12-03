# Яндекс Еда · Yandex Eats

Read `get_banner_capabilities` first. Check `yandex_eats_images` for photo controls and `crm_controls.yandex_eats` for placements. If these are missing, report which server capability is unavailable. Yango Food video equipment and the standalone 3D Icons workspace have their own brand assets.

## Source photos

Use a supplied or saved photo directly for CRM when the user asks to lay it out. For a new shoot, upload 1–6 distinct dish photos via `upload_source_image(service="yandex-eats", country="Yandex Eats")` or reuse generator photos. Ask for a food photo if none is available. Each photo contributes to the same scene. For separate meals, group inputs by intended scene. Use the FOOD library's Yandex Eats group even for People scenes shot in a particular country.

Call `generate_source_image` with `service="yandex-eats"`, a style below and `food_options.source_image_urls`. Put camera IDs in `food_options.angles` and set top-level `count` to their number (1–4). Each selected angle yields one 3:2 landscape result. Send the requested set in one call. Match results by `images[].metadata.angle`, keep each prompt, and check warnings for partial results.

- `food-studio` accepts `top`, `top-three-quarter`, `side`, `close-up`. Use `background_color` (#RRGGBB, default #FCE000), `background_treatment` (solid or gradient), `detail_level` (0–3), `light_level` (0–100) and `wishes`. The brand palette is `yandexEatsBackgroundColors` in `get_source_catalog(catalog="food-image-styles")`.
- `food-people` accepts `people-portrait`, `people-table`, `people-sharing`, `people-close-up`. Supply `people_country` and `people_description` covering each person's age, appearance and clothing. Use `people_city` and `people_scene` when relevant. The generator plans the setting and wardrobe using the market and brief.
- Use English for generation and edit directions. Keep the requested banner copy in its original language. Leave generic brief, Hero and Situation fields unset. For a correction use `edit_source_image` with the generated `source_image_url`, service and `edit_prompt`. It recovers the original food references. For a rerun use `regenerate_source_image` with that URL, service and the complete final prompt.

## Editable CRM

Use `render_in_app_pack(brand="yandex-eats", service="food", ...)`. Choose exact IDs from `editor_placements`. The live `get_source_catalog(catalog="crm-yandex-eats")` gives Russian labels, export dimensions, formats and section order. Mixed sets can include Go and courier formats. Omitted placements give the three carousel banners. Match the placement by name and role even when dimensions coincide.

| Request | Placement |
| --- | --- |
| Карусель | `eats-banner-1x1`, `eats-banner-2x1`, `eats-banner-3x1` |
| Фул-скрин Еды, Царь, трекинг | `eats-fullscreen`, `eats-king-old`, `eats-tracking` |
| Поплавок, по стороне текста | `eats-float-right`, `eats-float-middle`, `eats-float-left` |
| Поп-ап, обложка, медийный | `eats-popup-old`, `eats-collection`, `eats-media-light`, `eats-media-dark` |
| WhatsApp Еды, Go, курьеры | `eats-whatsapp` (1920×1080), Go carriers such as `feed` or `fullscreen`, courier `drivers-*` IDs such as `drivers-whatsapp` |
| Секси-полка, промо-карусель, пипка, информер | `eats-shelf`, `eats-carousel`, `eats-pip`, `eats-informer` |
| Промострайп, объект на карте | `eats-promo-stripe` (40 px), `eats-map-object` (80 px) |

Use the default paired preview workflow. Use `revise_banner_from_edit_link` for changes. Keep the latest edit URL. Eats CRM appears in Yandex Go history.

- Set `badge_mode` to `icon` for the Eats token, `none` to hide it, or `logo` with `badge_logo_url` for a partner. Set `eats_options.logo_background` to a HEX tile or an empty string for transparency.
- Supply a campaign discount through `go_offer`, e.g. `{"mode":"offer","type":"percent","value":"-20"}`. Use `type="currency"` with a supported symbol or 3–8 letter code and optional `previousPrice`. Promo fields `promoEnabled`, `promoCode`, `promoCaption` apply to compatible Go fullscreen, promo-card and feed. The renderer shares the offer across eligible slots.
- Use `eats_options.photo_mode` of `photo` or `cutout`. Override a placement via `variants`, e.g. `{"eats-fullscreen":"guide","eats-banner-1x1":"master"}`. A guide with `guideForeground` uses automatic extraction or a same-size transparent PNG uploaded with `preserve_alpha=true` and supplied as `foreground_url`. For the cutout fullscreen use `clip_left` and `clip_right` independently. For media guides the layout suppresses logo and subtitle. Preserve the master draft.
- Use `image_overrides` for individual crops. Text fade defaults off. Set `eats_options.text_fade_enabled` and `fade_color` when requested. Text color Auto can differ with crop. Use `disclaimer_case` and `disclaimer_opacity_percent` inside `eats_options`. Native disclaimers are per placement. Patch with `in_app_text_updates`. Respect `hasDisclaimer`, `hideSubtitle` and `textless` in the catalogue. The host app supplies interface copy and buttons on graphic-only placements.
- A `partial` or `failed` response includes `render_errors`. Preserve successful rows and the link. For `eats_headline_overflow`, shorten only affected copy with the user's copy constraints. Confirm both variants before exporting.

## Generated artwork and advanced matrices

The first render of a dish or icon can incur generation charges. The dish workflow creates top and side masters, then uses the placement's `dishView`. Reuse the source and cached artwork. Map and promo icons have fixed positioning. To revise one finished icon, send only the current `edit_url` and `eats_icon_edit` with `placement`, zero-based `image_index` and an English `comment`. This returns the changed asset pair and a link retaining the other previews. Export the selected CRM previews via `export_banner_pack(category="crm", ...)`. The backend expands each icon to five Android and three iOS PNG densities, including in requested Disk packages.

For multiple sources, custom text options, positioning previews or `matrix_only` formats use `get_operation_contract(tool_name="render_crm_matrix")` and the [advanced workflow](advanced-api.md). Matrix-only formats can be rendered and exported, but the web editor filters them out. Explain this limitation when relevant.

Use native `brand="yandex-eats"`, `service="food"`, `imageSets`, `placements` and `goOffer.eatsCampaign=true`. Each placement carries `placement`, `textOptionIndex`, supported copy, `nativeBadgeMode`, `eatsVariant`, `priceBadgeEnabled` for supported offer slots and `eatsDishArtwork=true` for dish views. Use `eatsForegroundUrl` and `eatsIconRevisions` on each image set. Use `crmImageOverrides` for transforms and `eatsClipLeft` / `eatsClipRight`. For geometry use `preparePreviewOnly=true` with `includePositionLayouts=true`. Select individual cells with `crmRenderTargets`. For a native icon edit send `crmIconEdit={"comment":"Keep the plate and add sesame seeds."}` and exactly one target at text option 0. Store the returned `icon_revision` under the source and placement for subsequent calls. Omit the edit command on the clean pass. Always finish the first render before requesting `hideTextAndBadges=true`. Keep both queue IDs and check the existing job after a timeout.
