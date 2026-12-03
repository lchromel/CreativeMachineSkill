# Performance banner animatics

Use the Creative Machine MCP renderer. This route decomposes the approved performance
layout into photo, title, subtitle and badge layers, then returns MP4 files. It does
not infer those layers from a flattened finished banner. Obtain the original source
and saved builder state; if only a flattened image exists, rebuild editable layers
with the banner workflow before offering an equivalent animatic.

## Existing rendered banner

1. Call `get_banner_capabilities` and read `performance_animatics`.
2. Reuse the banner result's `edit_url` and prepared `source_image_url`. Prefer the
   per-asset prepared source for the selected image; do not substitute the finished
   banner PNG or discard a returned uncrop.
3. Call `animate_banner_from_edit_link` with these two URLs. Select one
   `text_set_index` and `image_index` (both zero-based), one `template` and the
   selected banner `sizes` (one to four). Duration is fixed at 10 seconds;
   set `duration=10` and do not ask for duration. When style is open, use `kinetic`;
   reuse requested banner sizes.
   The tool retains brand, logo, Go service lockup, copy, legal controls and all
   per-size crop/text/badge overrides. It returns the source editor link unchanged.
4. A queued response is not ready media. Retain `operation_id`,
   `operation_client_id` and `request_id`; poll `wait_for_operation` until succeeded.
   Recheck an unknown outcome with those IDs instead of submitting another render.
5. Show every returned `videos[].url` with its size/style/duration and the editor
   link. The normal response also has `video_url` for the first output.
   `create_videos_zip` is a separate export operation, only after a download request.
   Yandex Disk sharing uses `share_videos_to_yandex_disk` only when requested.

Templates:

| ID | Motion |
| --- | --- |
| `kinetic` | Banner comes alive; words rise and highlights pass through the title |
| `type` | Minimal type stack and rolling number, then the banner |
| `story` | Title sequence and offer assembly, then a capsule opens into the banner |
| `crop` | Large words and macro letter crops |
| `picker` | Scrolling headline word list |
| `frame` | Copy around a photo card that grows into the banner |
| `reveal` | Bar wipes uncover headline lines and banner |
| `zoom` | Fly through the photo-filled key word |
| `slit` | A photo slit opens between headline halves |
| `inline` | Phrase screens with a photo card opening between the final words |
| `stomp` | Phrase beats and brand/photo background cuts |
| `brand` | Repeating headline rows, clean copy block and brand end card |
| `card` | A floating brand card flips and resolves into the banner |

One call animates one image/text combination at these performance sizes:
`1200x1200`, `1200x1500`, `1200x628`, `1080x1920`. Process separate sets separately.
The final typography follows generator motion rules, including uppercase Yango
headlines. CRM is outside this endpoint's contract.

## Native payloads

Call `get_operation_contract(tool_name="render_performance_animatic")` before using
the native tool. Pass `payload` with one `imageUrl` (or one `imageSets` item), one
`textSets` item, `sizes`, `brand`, `logoVariant`, `layoutType`, `imageScale`,
`imageShiftX/Y`, plus the original `bannerImageOverrides`, `bannerBadgeOverrides`
and `bannerTextOverrides`. Remap the selected set to `textSetIndex: 0`.
Add `animaticSourceUrl` (prepared photo), `animaticTemplate` and `animaticDuration`.
Use native field units from [advanced API](advanced-api.md). Local `/output/`
paths and same-origin absolute media URLs are accepted. External media and
multiple image/text combinations are rejected before submission.

## Optional living photo through Seedance

Only when the user requests AI motion inside the photo, create a separate paid clip:

1. Discover `get_operation_contract(tool_name="start_video_generation")`. Use the
   native route with `mode="performance-animatic"`, the original saved library photo
   as `imageUrl`, a complete English `prompt`, `promptIsFinal=true`,
   `durationSeconds=10`, `headlines=[]`, `brand="none"`. The backend resolves
   the photo's cached uncrop. Only `@Image1` is attached; never reference extra media.
2. Retain IDs and wait for the clip to succeed. It must belong to this same source
   library image. Passing a different video is rejected upstream.
3. Supply the returned clip as `motion_video_url` to `animate_banner_from_edit_link`
   (native `animaticMotionVideoUrl`). The generator composes it inside the photo
   region with the graphic layers. Do not run Seedance on the complete banner.

Without this clip the renderer uses a virtual photo camera. Describe that result
accurately; it does not create new subject motion. Neither path calls local
rendering tools or a replacement provider outside Creative Machine MCP.
