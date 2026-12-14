# What to send to each generator mode

Use the generator's existing prompt-writing pipeline. The agent supplies the user's content and selects supported controls; the generator supplies its mode's visual language, reference roles and final production prompt. These are different inputs from the finalized `prompt` accepted by regeneration and video submission tools.

## Text fields, not a universal photography prompt

Prefer the explicit web fields in `generate_source_image`:

| MCP field | Web/native field | Purpose |
| --- | --- | --- |
| `hero_description` | Hero / `modelDescription` | Who appears: relevant identity, clothes and accessories. |
| `situation_description` | Situation / `situationDescription` | For passenger/business/scooter Photo: the life context or purpose of the trip. Other modes use this field for their object/idea or service-specific story. |
| `scene_wish` | Drive Wish / `driveWish` | Optional automotive scene wish for Drive, Motors and Garage. |
| `brief` | Compatibility fallback | Used only if explicit fields are omitted; goes to the one field listed below, never both. |

An explicit empty string stays empty. When either Hero or Situation is provided, the unspecified other field stays empty and `brief` is not copied into it. Automotive uses `scene_wish` (or `brief` if omitted) and leaves Hero/Situation empty. Descriptions are optional where the web permits it; do not invent filler text to satisfy a universal required brief.

For photographic trip scenes, Hero describes who the person is; Situation describes why they travel or what is happening in their life: late for a meeting, going to a child’s school performance, returning from shopping. The composition preset supplies boarding, sitting inside, being beside the car and other physical staging. Leave Situation empty if no context is needed; do not fill it by paraphrasing the preset. Preserve an explicitly requested action without inventing extra staging.

Use concise ordinary language. A time of day, weather, place or action can be meaningful content. Photographic light direction, softness, rim light, color temperature, lens, exposure, framing and empty space are already developed by the selected pipeline; add them only for an explicit user request. Keep campaign copy, badges, logos and banner positioning in render fields. Dedicated offer-in-image styles are the exception described below.

Country, tariff, car, color, composition and references have their own controls. Use exact catalogue values; do not replace a preset label or a color name with a paragraph. Descriptions can remain in the user's language: the generator writes its final prompt in English where required.

## Image services

| Service / style | Agent supplies | Generator already supplies | `brief` fallback |
| --- | --- | --- | --- |
| Ride-hailing / `photo` | Exact country/tariff/car, composition; optional Hero and Situation, face reference if requested. Both descriptions may be empty. | Urban Fashion / Documentary guide, casting defaults, local architecture/clothes, composition rules and reference, vehicle/livery reference where available, road geometry and photographic treatment. | Hero only. |
| Ride-hailing / `drivers` | Country/tariff/car, a driver composition, required Situation describing the driver and work context together; the driver preset supplies physical staging. | Driver-only documentary guide, practical clothing defaults, local context, car as supporting context, composition reference and photography. | Situation only. |
| `rides-for-business` / `photo` | Country/tariff/car, business composition, optional Hero and Situation. Put the business task in Situation. | Business editorial guide; Situation is the dominant story. It decides whether a car belongs in an office/lunch/meeting scene rather than forcing a taxi into every scene. | Situation only. |
| `yango-drive` / `photo` | Country/city and car, paint if wanted, supported automotive angle(s), optional scene wish. Countryside uses terrain description instead of a required city. | Vehicle classification/year, local scene selection and references, automotive prompt structure, camera/road logic and lighting. | Drive Wish only; optional. |
| `yango-motors` / `photo` | Car, optional supported angle, `weather`, scene wish and location mode. Default market/city is Cote d'Ivoire / Abidjan. | Model reference and paint from that reference, Abidjan location reference, weather guide, cinematic automotive treatment. | Drive Wish only; optional. |
| [`yandex-eats`](yandex-eats.md) / `food-studio`, `food-people` | 1–6 food photos, selected angles, studio controls or people and location in `food_options`. | One 3:2 photo per selected view. | `wishes` or `people_scene`. |
| `garage` / `photo` | Exact country/city/car from Garage catalogue, supported angle(s), optional scene wish or countryside description. | A deterministic production prompt, exact car and paint from the combined reference sheet, geometry, local setting and lighting. Wishes do not change the reference model/paint. | Drive Wish only; optional. |
| Ride-hailing / `3d` | Required Situation naming an object or small related object set. | Red backdrop, tactile materials, close product composition, studio/rim lighting and style references. | Situation only. |
| Ride-hailing / `yandex-pro` | Required Situation, selected ingredients and supported background color. | Illustration master prompt, selected ingredient references and visual style. | Situation only. |
| Ride-hailing / `yango-pro-illustrations` | Required Situation, exactly one focus, selected scene reference and skin tone. | Mandatory style guide, style anchor, scene/transport construction, anatomy and skin reference card. | Situation only. |
| Ride-hailing / `lucky` | Required message/idea, country/tariff/car, Lucky styles and optional split/feedback. | Creative concept, metaphor, palette, light, composition and full image prompt. Let this service invent the concept instead of prescribing a full photographic scene. | Situation only. |
| Ride-hailing / `reference-scene` | Required new scenario and uploaded references in order; state which reference supplies which requested content when needed. | Image 1 as primary style authority by default, reference analysis and roles, structured final prompt. It preserves the reference medium, rather than defaulting to photography. | Situation only. |
| `rida` / `photo` | One short idea per `rida_items` entry, with independent role (`user`, `driver`, `none`) and transport (`car`, `moto`, `none`). | Selected zebra/vehicle identity, role-specific references, solid RIDA blue `#006BFF`, 3D materials, composition and lighting. | One item's idea; omit when items are supplied. |
| `scooters` / `scooter-photo` | Supported country, photo composition(s), optional Hero and Situation; requested face/location/composition/screen references. | Exact country scooter model, photo guide, reference manifest, casting, helmet/riding rules and composition staging. Both descriptions may be empty. | Hero only. |
| `scooters` / `scooter-3d-2` | Required scene/idea, creative mode and concept count. | Dedicated soft graphic 3D guide, approved yellow scooter and style references, concept development and lighting. | Situation only. |
| `scooters` / cinematic or legacy 3D | Required scene/idea, selected style; exact `scooter_options.offer` for an `*-offer` style. | Approved scooter identity and that style's environment/material/light rules. Offer styles place the exact supplied offer in the image. | Situation only. |

Photo/Drivers/Business compositions are preset labels, not free-text instructions. Read `source_compositions` in capabilities. `free composition` is the passenger Photo option for a custom scene, whose content still belongs in the description. Automotive angles use `preferred_angle`/`preferred_angles`. Scooter Photo uses `scooter_options.photo_compositions`; the same-named passenger presets do not apply.

Face references are used by passenger/business Photo and Scooter Photo. Drivers does not pass a face reference through its current pipeline. General `reference_image_urls` are for Reference Scene; use a mode's dedicated reference control elsewhere rather than assuming every service reads every URL field.

## Complete short description examples

Keep each example as short as shown unless the user supplied more necessary content. Preserve their actual people and life context rather than reusing these examples for every request.

| Mode | Exact description fields |
| --- | --- |
| Passenger Photo | Hero: `Мужчина с небольшой дорожной сумкой.` Situation: `Опаздывает на совещание.` Composition: `getting into the car`. |
| Drivers | Situation: `Водитель около 35 лет начинает рабочую смену.` Composition: `driver inside car`. |
| Business | Hero: `Сотрудница компании с ноутбуком.` Situation: `Едет на встречу с новым клиентом.` Composition: `back-seat work`. |
| Drive / Motors / Garage | Scene wish: `Машина припаркована возле офиса вечером.` Car, city and angle are separate controls. |
| 3D | Situation: `Открытый дорожный чемодан с наушниками внутри.` |
| Yandex Pro illustration | Situation: `Водитель проверяет заказы в телефоне.` Select the corresponding ingredients separately. |
| Yango Pro illustration | Situation: `Водитель помогает пассажиру с сумкой.` Select one matching focus/reference separately. |
| Lucky | Situation: `Экономия на первых поездках даёт больше свободы для планов на день.` Select Lucky styles separately. |
| Reference Scene | Situation: `Герой из Image 2 отдыхает на скамейке в визуальном стиле Image 1.` Upload the two authorized references in that order. |
| RIDA | Item brief: `Пользователь выбирает удобную цену поездки.` Role `user`, transport `car`. |
| Scooter Photo | Hero: `Две подруги.` Situation: `Спешат на встречу с друзьями после учёбы.` Photo composition `two-riders`. |
| Scooter 3D | Situation: `Самокат среди крупных весенних цветов.` Select the 3D style separately. |

## Counts and predefined outputs

Match the requested count to the selected service, rather than assuming every mode expands the same `count` field:

- Photo, Drivers and Business distribute a total of up to four images across compositions. Drive/Garage support one to four variants.
- Motors, object 3D and Reference Scene each produce one source per call. Their backend does not turn `count=3` into three outputs.
- RIDA produces one image per item. Yango Pro Illustration produces one image, Yandex Pro produces two; their counts do not come from the generic `count` argument.
- Lucky uses its requested count (one to six). The web normally requests four.
- Scooter Photo and `scooter-3d-2` use `scooter_options.concept_count`; photo planning may need at least one output per selected composition. Cinematic/legacy 3D modes currently generate one concept. Do not select more compositions than the authorized total.

## Video and existing-image operations

See [video workflows](video-workflows.md) for actual fields and submission. UGC and Story have their own prompt writers: send character/role, action/location, speech and authorized references. The returned final prompt includes scene timing, movement and reference numbering. Preserve that prompt and the same manifest during submission; do not replace it with a new agent-written superprompt.

Automotive video prompt generation needs its source image and car identity. Text-first Story needs `characterDescription`, `location`, `country` and `storyIdea`, without an image from the Image tab. Legacy image-based Story still uses `sourceImageUrl`. These are distinct input paths.

Image Edit takes an existing image plus the specific requested change; it does not use Hero/Situation. Regeneration takes a previously finalized production `prompt`; it does not expand a new short scene description. Banner experiments have their own analysis/concept pipeline. Do not apply the short-description rule to a final prompt returned by one of these generator operations.

## Audit basis

Checked against the generator's `/api/generate-image` handler and its mode-specific services, `app.js` request construction, `call_openai`, `call_driver_openai`, automotive/illustration/scooter/RIDA/Lucky prompt writers and `garage_catalog.garage_prompt`. The runtime capability response's `source_input_contract` is the compact field map. Visual quality remains stochastic; matching input fields proves routing parity, not identical pixels across runs.

## Yango Delivery Photo

Use `service="yango-delivery"`, `style="photo"` and the exact `country` from `get_source_catalog(catalog="delivery")`. Choose one approved vehicle ID per scenario in `delivery_options.vehicles_by_scenario`. Express (`express`, `express-with-clients`, `express-only-couriers`) uses an Express vehicle. Cargo (`cargo`, `cargo-with-clients`, `cargo-only-couriers`) uses a Cargo vehicle. `free-composition` accepts either kind available in the market and requires `situation_description`. For named scenarios, the Situation is optional. Treat `brief` as the Situation fallback.

`count` is the total number of photos, 1–4. A single call can mix scenarios. The generator assigns photos in catalogue scenario order. If there are more selected scenarios than photos, it uses the first `count` scenarios. Split requests into batches if every selected scenario needs a photo. The generator applies the approved livery, courier outfit, packaging and photography guide. For a character reference, upload through `upload_source_image` with `service="yango-delivery"` and the selected country, then pass the returned URL as `face_reference_image_url`.

Example for two different scenes in Azerbaijan:

```json
{
  "service": "yango-delivery",
  "style": "photo",
  "country": "Azerbaijan",
  "count": 2,
  "delivery_options": {
    "vehicles_by_scenario": {
      "express-with-clients": "azerbaijan-306",
      "cargo-only-couriers": "azerbaijan-314"
    }
  }
}
```

For delivery-specific variations, make a new Delivery Photo request with the selected market, scenarios and approved vehicle references. The generic regenerate tool has no Delivery reference manifest. A Yango performance render uses `brand="yango"` with the selected source URL.

## Places, Transport, Heetch, Food and Taxi 3D

| Web service | MCP service and style | Choose before generation |
| --- | --- | --- |
| Места (Yandex Go) | `places-go` / `places-photo` or `places-3d` | Select a Places market and describe the scene in `situation_description`. Photo also accepts `hero_description` and an uploaded `face_reference_image_url`. Both accept an uploaded `generation_reference_image_url`. Count is 1–4. |
| Транспорт / Transport | `transport-go` or `transport-yango` / `transport-photo` or `transport-3d` | Supply country, `transport_options.scenes` and count 1–4. Go markets are Kazakhstan, Kyrgyzstan and Uzbekistan. Photo scenes include waiting, boarding, payment, window, interior, event and bus. For 3D select Simple geometry or Cinematic. The coins scene uses Simple geometry. Add a situation for event and choose enough images to cover every requested scene. |
| Heetch | `heetch` / `heetch-photo` | Set `heetch_options.market` to `cote-divoire` or `zambia`, choose passenger, driver or couple, and select role-specific compositions from capabilities. One image per composition. Add Hero, Situation and up to one face reference, or two for a couple. |
| Yango Food / Yandex Eats | `yango-food` or `yandex-eats` / `food-studio` or `food-people` | Upload 1–6 dish images using the matching service. Put their URLs in `food_options.source_image_urls` and choose 1–4 angles matching count. Use Studio for food and background direction, or People for country, people description and scene. Both use 3:2 landscape. See [Food photos and Eats CRM](yandex-eats.md). |
| Ride-hailing / Такси | `ride-hailing` or `ride-hailing-go` / `ridehail-3d` | Set `ridehail_3d_options` for vehicle, paint, background, look, light and per-image angle. Put the object/story in Situation. For Price mode give the exact price or discount in `price`. Count is 1–4. |
| 3D Objects, Lucky, Reference Scene | `three-d-objects` / `3d`, `lucky` / `lucky`, `reference-scene` / `reference-scene` | Use each mode's existing controls. The service IDs follow the web menu. |
| Seedream Layers / Image Edit | `separate_seedream_layers` → `edit_seedream_layer` → `compose_seedream_layers`, or `edit_source_image` | See [image workflows](image-workflows.md) and look up the tool's request fields with `get_operation_contract`. |

For regular Go taxi Photo and Drivers, use `ride-hailing-go` with the full market ID and tariff from `get_source_catalog("vehicles")`. The market catalogue includes Madagascar for Yango, and Turkey uses city-specific entries for Go Taxi. For standalone Go banners, specify `brand="yandex-go"` and the matching `go_service` when needed.

For a Driver Challenge illustration select only `driver-challenge` in the relevant Yango Pro or Yandex Pro field. Give the prize and an approved example from `driver-challenge-examples` in `driver_challenge_options`. For Yango Pro select the car, moto or tuk-tuk reference in `yango_pro_illustration_reference`.

## Additional service modes

All these services use stable service keys, not translated UI labels. Read
`additional_image_modes`, `business_3d`, `icons` and `power_stations` in capabilities.

| Service / style | Required inputs and dedicated controls | Brief fallback |
| --- | --- | --- |
| `rides-for-business` / `3d` | Subject in Situation, approved CIS Business country; `business_background_color` is `#FFFD72` or `#081331`. No tariff/car required. | Situation. |
| `ride-hailing` / `3d-icon`, `3d-icon-playful` | Object in Situation; required `icon_placement`: `map` fixes isometric, `promo` fixes straight level near-side. One transparent PNG per placement per call; no default two-angle pair. Up to four uploaded PNG content refs in `icon_reference_image_urls`; generator supplies style refs. Edit with original `style` + `icon_placement`; export through `export_3d_icons` at the same placement/angle/style and native density sizes. | Situation. |
| `beri-zaryad-go` / `beri-zaryad-3d`, `beri-zaryad-photo` | Approved markets include Turkey for Photo. Set `beri_zaryad_options.station_id` for Turkish station scenes. Use solid/gradient and a supported background preset for 3D. 3D requires Situation; Photo Hero/Situation optional. | Photo Hero; 3D Situation. |
| `power` / `power-3d`, `power-photo` | Oman/UAE/Colombia. Select `power_options.station_id` for station compositions. Oman offers `relink-6`, `relink-8` and `relink-8-pedestal`. Use solid/gradient for 3D. 3D requires Situation. | Photo Hero; 3D Situation. |
| `scooters-yango` / `scooter-3d-2`, `scooter-photo` | Colombia/Peru/UAE; existing `scooter_options` for creative mode and photo references/compositions. Required 3D Situation. `count` controls total, rather than CIS `scooter_options.concept_count`. | Photo Hero; 3D Situation. |
| `city-to-city-cis` / `city-to-city-3d`, `city-to-city-photo`, `city-to-city-cinematic-3d` | Kazakhstan/Kyrgyzstan/Uzbekistan/Georgia/Armenia; required Situation for all styles. `city_to_city_options` sets yellow/yellow-gradient/purple-gradient, photo compositions and refs. | Situation. |

Beri/Power/Yango Scooters/City to City accept 1–4 images per call. For Photo,
select distinct compositions and enough images to cover them; never silently
increase the requested count. The typed options list their exact presets.
Beri/Power photo composition/location refs are not Reference Scene inputs.
For `scooters` Photo, Turkey is available. For Go 3D use `scooter-3d-go` and `scooter_options.go_scene_type`, with an optional `go_background_color` from `get_source_catalog("scooter-go-backgrounds")`. The `offer` scene requires the exact offer text.

Vehicle/tariff data, including Mauritania and Electro options, comes from the live
catalogue; do not copy an old static list into a brief. Kazakhstan ordinary taxi
wordmark/emblem and Electro use distinct approved references; backend composition
and selected tariff decide which applies. Do not attach ordinary taxi branding to
Electro or force vehicle branding into a composition where the vehicle is absent.
