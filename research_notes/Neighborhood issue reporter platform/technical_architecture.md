# Technical Architecture Options: Civic Issue-Reporting Platform (late 2026)

Method note: WebFetch was blocked (supabase.com and other hosts did not resolve in this session), so all findings come from WebSearch result summaries only, not full-page reads. Primary pages are linked so the report writer or implementer can verify exact prices. Items from general engineering knowledge without a fetched source are placed under Inferences and labelled as such.

## 1. Photo capture and geotagging (EXIF, Geolocation API, PWA vs native, privacy, compression, storage)

### Takeaway
Do not rely on EXIF GPS from web camera capture: iOS Safari strips GPS from photos taken via the camera input (since iOS 16.4, per reports) while library picks may keep it. Capture coordinates with the browser Geolocation API at report time, store them as first-class DB fields, and treat EXIF as an optional hint. Store originals privately and serve resized copies.

### Cited Findings
- WebKit bug reports state that when a user takes a new photo with the camera via a web file input, GPS data is still stripped from EXIF, while photos selected from the library can retain metadata (the setting applies to pre-existing photos) — [WebKit Bug 207088](https://bugs.webkit.org/show_bug.cgi?id=207088); see also [WebKit Bug 257534](https://bugs.webkit.org/show_bug.cgi?id=257534)
- Reported version history: before iOS 16.4 GPS was preserved if the camera format was "Most Compatible"; since iOS 16.4 GPS is removed regardless of format — [Apple Developer Forums: iOS 14+ GPS EXIF from camera](https://developer.apple.com/forums/thread/698573) (forum report, not Apple documentation)
- On iOS 17 the photo picker has an "Options" control letting the user include/exclude location for library photos — [Apple Developer Forums](https://developer.apple.com/forums/thread/733292?answerId=758148022)
- Video captured via HTML Media Capture on iOS also lacked location metadata in a vendor test — [Addpipe blog](https://blog.addpipe.com/geolocation-metadata-ios-android-video-files/)
- Search found no source on installed-PWA-specific behaviour; assume same WebKit engine behaviour (unverified).
- Supabase Storage Image Transformations (resize/serve) are enabled on Pro plan and above, billed per 1,000 origin images; exact included quantity not confirmed — [Supabase image transformations docs](https://supabase.com/docs/guides/storage/image-transformations), [usage docs](https://supabase.com/docs/guides/platform/manage-your-usage/storage-image-transformations)
- Supabase Pro includes 100 GB file storage per billing docs; one pricing capture lists overage about $0.0213/GB — [Supabase billing docs](https://supabase.com/docs/guides/platform/billing-on-supabase.md), [pricing page capture](https://supabase.com/pricing?from=yinji.org)
- Egress: commonly reported 250 GB included on Pro then $0.09/GB (cached egress $0.03/GB on official capture); one aggregator disagrees (200 GB storage + 50 GB DB egress) — [Supabase pricing capture](https://supabase.com/pricing?from=yinji.org); contradicted by [Toolradar](https://toolradar.com/tools/supabase/pricing)

### Inferences
- Recommended capture flow: PWA with `<input type="file" accept="image/*" capture="environment">` (or getUserMedia), call `navigator.geolocation.getCurrentPosition` (HTTPS required, user permission prompt, request high accuracy, record accuracy radius and timestamp), let user adjust the pin on a map, and submit lat/lng separately from the photo. Native wrapper (Capacitor/Expo) only if needed for background upload, push on iOS, or reliable camera metadata.
- Compress client-side before upload (resize long edge ~1600 px, JPEG/WebP quality ~0.75; typical 3-6 MB phone photo falls to roughly 200-500 KB) using canvas or a library such as browser-image-compression. Re-encoding via canvas also drops EXIF, which doubles as privacy stripping (training knowledge, not sourced here).
- Privacy: strip EXIF (GPS, device serial, timestamps) from any publicly served image; keep the user-entered coordinates as the authoritative location. Consider server-side blur of faces/plates later.
- Use signed upload URLs / a private bucket for originals and a public or transformed bucket for approved images; limit file size and MIME types in bucket policy; rate-limit uploads per user/IP.

### Gaps
- No fetched confirmation of PWA-installed (standalone) vs Safari tab behaviour for EXIF/geolocation.
- Pro-plan included image transformation quantity and current overage price not confirmed.
- No benchmarks found for Android Chrome EXIF GPS reliability (commonly present only when the camera app has location enabled; unsourced).

## 2. Mapping and geospatial (PostGIS, map libraries and licensing, geocoding, duplicate detection)

### Takeaway
PostGIS (included in Supabase) with a GiST-indexed geography/geometry point column and `ST_DWithin` covers proximity/duplicate checks. MapLibre GL JS (BSD, no renderer fee) plus a low-cost tile provider is the cost-safe default; Mapbox bills per map load and Google gives only per-SKU free monthly allowances. The public Nominatim server is capped at 1 req/s for the whole app, so use it only lightly or use a paid/self-hosted geocoder.

### Cited Findings
- PostGIS `ST_DWithin` tests whether geometries are within a distance and is index-assisted when a GiST index exists on the column; without an index it is a sequential scan — [PostGIS ST_DWithin docs](https://postgis.net/docs/ST_DWithin.html), [DEV Community on spatial indexing](https://dev.to/philip_mcclarence_2ef9475/postgis-spatial-indexing-why-your-queries-are-doing-sequential-scans-6jl)
- Casting one side to geography in a join (`a.geom::geography`) can prevent use of a plain GiST index on geom; a forum suggestion is a functional index on the cast, verify with EXPLAIN — [PostGIS users list thread](https://lists.osgeo.org/pipermail/postgis-users/attachments/20190117/71901ba4/attachment.html) (forum, not official)
- Geography GiST index example: `CREATE INDEX ... USING gist (location)` — [Encore PostGIS nearby search](https://encore.dev/articles/postgis-nearby-search)
- Mapbox GL JS is billed per Map Load for Web; further pans/zooms do not add loads; free-tier figure not in docs excerpt (a third party says 50,000 loads/month then about $5 per 1,000 — secondhand); v3 recommended — [Mapbox GL JS pricing](https://docs.mapbox.com/mapbox-gl-js/guides/pricing), [Mapbox pricing](https://www.mapbox.com/pricing/)
- MapLibre GL JS is open-source (BSD) with no renderer fee but needs a tile source (self-hosted or providers such as MapTiler, Stadia) — [Mapbox docs on using Mapbox APIs in MapLibre](https://docs.mapbox.com/help/dive-deeper/mapbox-in-maplibre/); licence claim from search summary, verify at maplibre.org
- Google Maps Platform since 1 March 2025 replaced the $200 monthly credit with per-SKU free monthly usage: Essentials 10,000, Pro 5,000, Enterprise 1,000 billable events; geocoding is Essentials (10,000 free, then about $5 per 1,000 first tier); Dynamic Maps tier not confirmed; volume discounts up to 5M+ — [Google March 2025 changes](https://developers.google.com/maps/billing-and-pricing/march-2025), [Google billing FAQ](https://developers.google.com/maps/billing-and-pricing/faq)
- Public Nominatim (nominatim.openstreetmap.org): max 1 request/second summed over the whole application, custom User-Agent/Referer required, attribution and caching expected; policy does not apply to self-hosted or third-party instances; a forum claim of a 2,500/day soft limit is unverified — [OSMF Nominatim Usage Policy](https://operations.osmfoundation.org/policies/nominatim/), [OSM wiki Nominatim](https://wiki.openstreetmap.org/wiki/Nominatim)
- Policy also says code generated by LLMs must adhere to the policy terms — [OSMF Nominatim Usage Policy](https://operations.osmfoundation.org/policies/nominatim/)

### Inferences
- Schema sketch: `reports(id, location geography(Point,4326), category_id, status, created_at, ...)` with GiST index; duplicate check at submission = `SELECT ... WHERE category_id = $1 AND status NOT IN (closed) AND ST_DWithin(location, $pt::geography, 30-50)` (radius tuned per category; 25-50 m for potholes/streetlights is a reasonable starting guess, unsourced) plus optional time window; show candidates to user ("Is this the same issue? +1") rather than auto-merging. Expose via a Postgres RPC function since PostgREST cannot express ST_DWithin directly.
- Map rendering for clustering many pins: MapLibre built-in GeoJSON clustering for up to a few thousand points; beyond that use vector tiles (ST_AsMVT via RPC/edge function or pg_tileserv) (training knowledge).
- Cost ordering for MVP: MapLibre + free-tier tile provider (verify MapTiler/Stadia current limits, not researched) < Mapbox (generous free loads, vendor lock-in) < Google (strictest ToS, per-SKU billing). Reverse geocoding: call it once per report on submit (not per pin drag), cache the result in the row, and use a commercial geocoder or Photon/self-hosted Nominatim if volume exceeds ~1/s; a small MVP with debounce fits within public Nominatim limits but violating policy risks IP blocks.
- Add jurisdiction/ward lookup via `ST_Contains` on an imported boundary polygon table to route reports and reject out-of-area submissions.

### Gaps
- Current MapTiler, Stadia, Protomaps/PMTiles, Mapbox Geocoding and Google Geocoding exact prices and free tiers not retrieved.
- Official MapLibre licence/maintenance status page not fetched.
- Dynamic Maps (JS API) free allowance and exact post-free per-1,000 price not confirmed.

## 3. Workflow/status model, routing, SLAs, notifications, Open311

### Takeaway
Open311 GeoReport v2 has only two status values (open/closed) plus free-text status_notes, so keep a richer internal lifecycle and map it down on export. Many cities expose only read endpoints or require API keys for POST, so integration should be an adapter layer, not a core dependency.

### Cited Findings
- GeoReport v2 permits only `open` and `closed` as status values; extra detail goes in `status_notes`; spec is finalized and exposes single and multi-request GET endpoints — [Open311 GeoReport v2 wiki (archive)](https://webarchive.library.unt.edu/web/20170118233000mp_/http://wiki.open311.org/GeoReport_v2) (via search summary; page not fetched), [Bonn Open311](https://anliegen.bonn.de/open311)
- POST Service Request uses `application/x-www-form-urlencoded`; location must be given as lat/long, address_string or address_id; `service_code` comes from the Service List method; `attribute` needed only when service definition has required fields — [Open311 GeoReport v2 wiki (archive)](https://webarchive.library.unt.edu/web/20170118233000mp_/http://wiki.open311.org/GeoReport_v2), [Austin API docs](https://www.austintexas.gov/node/27677), [OpenAPI gist](https://gist.github.com/kinlane/a5a01830a96fe29948cdecbc62732349)
- Austin requires an API key for POST; St. Louis supports GeoReport v2 except POST (read-only); attachments are non-standard (`media`, `media_filepath` in Infor) — [Austin](https://www.austintexas.gov/node/27677), [St. Louis CSB API](https://stlouis-mo.gov/government/departments/information-technology/web-development/city-api/csb-api.cfm), [Infor Open311](https://docs.infor.com/pub/11.2.x/en-us/pubolh/cmo1441041515897.html)
- A GeoReport Bulk Data extension exists but is only a proposal/pilot — [Open311 bulk spec](https://wiki.open311.org/GeoReport/bulk)
- Example live implementation with discovery endpoint: [Boston 311 Open311](https://311.boston.gov/open311/v2/discovery.json)

### Inferences
- Suggested internal states: `submitted` -> `triaged/verified` -> `assigned` -> `in_progress` -> `resolved` -> `closed` with side exits `duplicate`, `rejected/not_actionable`, `reopened`, `needs_info`. Map: all non-terminal -> Open311 `open`; `resolved/closed/duplicate/rejected` -> `closed`, with internal state in `status_notes`. Keep an append-only `status_events` table (who, when, from, to, public note, optional resolution photo) driving the timeline UI and notifications.
- Routing: category -> department table plus geometry (ward/jurisdiction) lookup; SLA = per-category target hours, computed `due_at`, with a scheduled job (pg_cron / Supabase scheduled edge function) flagging breaches. (Training knowledge; no source retrieved.)
- Notifications: email first (Resend/Postmark/SES via edge function or database webhook), web push for PWA (works on iOS only for installed home-screen PWAs, training knowledge), SMS (Twilio) opt-in only due to per-message cost and consent rules. Trigger on `status_events` inserts.
- Integration: design export as Open311-compatible GET endpoints (services, requests) on day one; implement POST forwarding to a city system through a worker with retry and storing the external `service_request_id`.

### Gaps
- Official wiki not fetched; exact field list (e.g. `agency_responsible`, `service_notice`, `expected_datetime`) unverified here.
- No source retrieved for the Open311 successor/status of the spec in 2026, vendor integrations (SeeClickFix/CivicPlus, Salesforce, Accela) or SLA benchmarks from real cities.
- No pricing retrieved for email/SMS/push providers.

## 4. Backend (Supabase), moderation/spam, anonymous vs authenticated, scaling and cost

### Takeaway
Supabase (Postgres + PostGIS + Auth + RLS + Storage + Edge Functions) is a good fit for a small team: Pro is about $25/month with 100k MAU included. Allow low-friction reporting via anonymous sign-ins but add CAPTCHA/rate limits and RLS; keep moderation as a status gate before public display.

### Cited Findings
- Supabase Pro: $25/month, 100,000 MAU then about $0.00325 per MAU; 8 GB DB included then $0.125/GB; $10 compute credit; egress 250 GB commonly cited — [Supabase pricing capture](https://supabase.com/pricing?from=yinji.org), [Makerkit](https://makerkit.dev/blog/saas/supabase-pricing); captures dated July-Nov 2026; official page not directly read, verify before budgeting
- Anonymous sign-ins: RLS applies to anonymous users like any user; Supabase suggests restricting sensitive actions to users with identifiable sign-ins — [Supabase: Security of anonymous sign-ins](https://supabase.com/docs/guides/troubleshooting/security-of-anonymous-sign-ins-iOrGCL)
- Production checklist lists anonymous sign-in rate limit of 30 per hour per IP (configurable) and CAPTCHA on sign-up/sign-in/password reset endpoints — [Supabase production checklist](https://supabase.com/docs/guides/deployment/going-into-prod)
- Realtime Postgres Changes are filtered by RLS per subscriber, which adds load and can delay events at scale; Realtime has per-plan limits — [Supabase Realtime benchmarks](https://supabase.com/docs/guides/realtime/benchmarks), [Realtime settings](https://supabase.com/docs/guides/realtime/settings.md)

### Inferences
- Pattern: public read via a view/RPC that exposes only `approved` reports with fuzzed/trimmed fields (no reporter id, no private contact); owners read own rows by `auth.uid()`; staff via a `role` claim or `staff_members` table checked in RLS; service-role key only in Edge Functions.
- Spam controls (layered): CAPTCHA (Turnstile/hCaptcha) on anonymous session creation, per-IP and per-user submission rate limits in an Edge Function or DB trigger, duplicate-photo hashing, geofence check against city boundary, new-account holdback queue, user flagging + staff moderation, optional email/phone verification to unlock "trusted" auto-publish. Optionally automated image moderation API (cost per image, not researched).
- Anonymous reporting trade-off: higher participation but harder follow-up and abuse; compromise = anonymous submit with optional email for status updates, upgrade path from anonymous to a permanent account via linking identity.
- Cost for MVP: free tier suitable for prototyping but projects pause after inactivity (training knowledge, not verified here); move to Pro before launch. Main variable costs are storage/egress from photos, so compress, resize and cache. Add a CDN or Cloudflare R2 (zero egress fees, training knowledge, unverified) if photo traffic grows.
- Lock-in mitigation: standard Postgres/PostGIS plus Open311-shaped API keeps a path to self-hosting or another managed Postgres.

### Gaps
- Official Supabase pricing page and free-plan limits (pausing, 50k MAU, 500 MB DB) not directly verified.
- No data found on Supabase PostGIS/Auth scaling limits for civic-scale traffic, or real-world civic-app load figures.
- Turnstile integration with anonymous sign-in not confirmed (search could not verify); check Supabase Auth CAPTCHA guide.
- No sourced comparison of Firebase, Appwrite, or custom stacks.
