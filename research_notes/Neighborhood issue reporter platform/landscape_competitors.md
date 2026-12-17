# Civic Issue-Reporting Landscape: Competitors and Gaps

Method note: research was done via web search snippets only. Direct page fetches (Wikipedia, mysociety.org, wiki.open311.org, route-fifty.com) failed because those hosts are outside the session's allowed network domains. Several figures are therefore dated snippets, flagged below.

## Who are the main products, who pays, and what do they cost municipalities?

### Takeaway
The market is B2G SaaS: cities pay (CivicPlus SeeClickFix, Salesforce, Accela, Cityworks, Tyler, etc.), residents use free apps. Pricing is almost never public, so a new entrant should assume quote-based, wide-ranging contracts. FixMyStreet (mySociety, UK) is the notable nonprofit-origin exception, with a council-paid "Pro" tier. Nextdoor is free social media, not a work-order system.

### Cited Findings
- SeeClickFix was acquired by CivicPlus in October 2019; it kept its brand and was to work alongside CivicPlus's CP Connect 311 product, and CivicPlus later combined them in a "CivicService" division — [Wikipedia via search](https://en.wikipedia.org/wiki/CivicPlus); [GovTech](https://www.govtech.com/biz/CivicPlus-Acquires-311-Software-Company-SeeClickFix.html); [GovTech division](https://www.govtech.com/biz/civicplus-debuts-new-division-to-integrate-seeclickfix.html)
- At acquisition, SeeClickFix had 400+ government customers (per co-founder Ben Berkowitz); CivicPlus had about 30 CP Connect customers. No current SeeClickFix-only count was found. CivicPlus company-wide claims 100,000+ government users and 13,000+ customers (undated, not SeeClickFix-specific) — [GovTech](https://www.govtech.com/biz/CivicPlus-Acquires-311-Software-Company-SeeClickFix.html); [CivicPlus history](https://www.civicplus.com/history/)
- SeeClickFix pricing is not published. Capterra labels it usage-based, "contact for pricing"; GetApp shows a possible "$19 per user per month" (unclear); a third-party estimate (Software Finder) is $2,500-$950,000/yr, which is too wide to use — [Capterra](https://www.capterra.com/p/202342/SeeClickFix/); [GetApp](https://www.getapp.com/customer-service-support-software/a/seeclickfix/); [Software Finder](https://softwarefinder.com/facility-management-software/civicplus-seeclickfix-311-crm)
- CivicPlus sells a "SeeClickFix 311 CRM Starter Package" fact sheet (tiered packaging exists; price not seen) — [CivicPlus](https://www.civicplus.com/fact-sheets/crm/seeclickfix-311-crm-starter-package)
- CivicIQ says 311 CRM pricing falls into tiers by community size and features, and cites a Madison, WI 311 Center and CRM contract at $950,000 (citywide implementation with county partnership). Tier figures not retrievable. Tyler Technologies is listed as per-module licensing — [CivicIQ](https://civiciq.com/blog/how-much-does-government-311-crm-software-cost-2025-pricing-analysis-vendor-guide)
- Comcate buying guide advises asking about per-seat vs population-based pricing and add-on charges (server, maintenance, extra products) — [Comcate](https://www.comcate.com/blog/a-guide-to-selecting-crm/311-software-in-2021)
- Back-end integrations: SeeClickFix pushes to Accela (needs Accela 7.3.2+ and an Accela Mobile Office license; photos attached, comments sync both ways) and to Cityworks (needs Cityworks 15+ and a Citizen Engagement API license; can create service requests or work orders and closes the issue when the work order closes) — [CivicPlus help: Cityworks](https://www.civicplus.help/seeclickfix/docs/seeclickfix-connect-for-cityworks); [Cityworks requirements](https://www.civicplus.help/seeclickfix/docs/seeclickfix-connect-for-cityworks-requirements-configuration); [Accela comparison](https://www.rfp.wiki/erp/cloud-erp-us-local-government/government-crm-software/civicplus-seeclickfix-311-crm/accela)
- Accela markets connecting service requests to work-order systems so crews get assignments — [Accela](https://www.accela.com/service-request). Chicago is a Salesforce 311 customer case study — [Salesforce](https://www.salesforce.com/customer-success-stories/city-of-chicago/). Elgin, IL pairs Salesforce intake with AssetOptics work orders — [Salesforce press](https://www.salesforce.com/news/?p=21525). I found no packaged Salesforce-to-Cityworks/Accela connector in results.
- Procurement signal: an Asheville solicitation sought a pre-built Cityworks-PublicStuff connector and said custom-built was not preferred — [BidNet](https://www.bidnetdirect.com/public/supplier/solicitations/statewide/443260005227/abstract)
- FixMyStreet (mySociety, UK): free public site for residents; councils can buy FixMyStreet Pro, run by mySociety subsidiary SocietyWorks, which integrates with council back-end systems. A 2019 mySociety post counted 21 authorities on Pro. Also sold through UK G-Cloud — [mySociety 2019](https://www.mysociety.org/2019/06/28/measuring-the-savings-brought-by-fixmystreet-pro/); [G-Cloud listing](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/437525671679682); [mySociety tag](https://www.mysociety.org/tag/street-fault-reporting/page/2/)
- Street Bump (Boston): built 2012 with Public Works, IDEO and Connected Bits; passive accelerometer/GPS detection; not a commercial product — [Boston.gov](https://boston.gov/transportation/street-bump)
- SF311: city-run app launched August 2013; 2.5M+ requests via app since launch; ~800k requests/year with over half self-service via web or app, and one page says 75%+ via web or app (undated); city exposes an Open311 API — [SF.gov](https://sf.gov/node/9844); [SF.gov channel data](https://sf.gov/data/311-service-requests-intake-channel); [DataSF](https://docs.datasf.org/jz25-nkm4)
- Nextdoor for Public Agencies is free to agencies and residents; agencies broadcast posts, polls and alerts, and only see replies to their own posts or direct messages. No issue-tracking workflow found — [Nextdoor FAQ](https://blog.nextdoor.com/2020/07/17/frequently-asked-questions-about-nextdoor-for-public-agencies); [Nextdoor 2025](https://blog.nextdoor.com/nextdoor-for-public-agencies-enhanced-features-for-better-community-engagement)
- Many city-branded apps (ACT Chula Vista, Fix It! Portland, A2 Fix It, MyMilpitas, Renton Responds, SeeClickFix Topeka) appear to be white-label SeeClickFix or similar apps on app stores — [App Store: Chula Vista](https://apps.apple.com/us/app/act-chula-vista/id895919321); [Portland](https://apps.apple.com/us/app/fix-it-portland/id948488230)

### Inferences
- Revenue comes from municipal subscriptions, likely scaled by population or modules, with integration add-ons; residents are the free supply side.
- Incumbents sell to city IT/public works with long procurement cycles, so small cities (under about 50k) and neighborhood groups are likely underserved by quote-only pricing. Unverified.
- White-label city-branded apps mean residents in a metro may need a different app per city, a fragmentation point.

### Gaps
- No public price lists for SeeClickFix, Salesforce Public Sector, Accela, Cityworks, Tyler; no current SeeClickFix customer count; current FixMyStreet Pro council count; PublicStuff/Qscend/Comcate/GovPilot details not researched.
- Improve SF specifically (SF311 predecessor) not separately verified.

## What do users and city staff complain about (reviews, studies)?

### Takeaway
Reviews are mostly positive on vendor sites but app-store reviews cite failed photo uploads, tickets closed without a fix, curt responses, and poor integration between phone and app channels. Research shows reporting skews toward wealthier, digitally connected residents, so usage data misrepresents need.

### Cited Findings
- Capterra rates SeeClickFix 311 CRM 4.4 from 46 reviews; Software Advice shows 1 one-star review of 46. Vendor review sites skew favorable — [Capterra reviews](https://www.capterra.com/p/202342/SeeClickFix/reviews/?page=2); [Software Advice](https://www.softwareadvice.com/crm/seeclickfix-profile/reviews/)
- Worcester, MA: residents had complaints closed on the app without resolution because 311 calls and app complaints were not integrated — [Patch](https://patch.com/massachusetts/worcester/year-after-worcester-311-launch-officials-plan-grow-service)
- Stacker analysis: officials not as timely in communicating with residents as they wished, prompting complaints; a St. Petersburg reviewer found replies curt — [Stacker](https://stacker.com/government/most-common-complaints-filed-your-local-government); [App Store St. Pete](https://apps.apple.com/us/app/id895974601)
- A Topeka reviewer said photo uploads mostly failed or took many tries and 20 minutes — [App Store Topeka](https://itunes.apple.com/us/app/id1153097608)
- Equity: NYC 311 research (Kontokosta and Hong) finds socioeconomic and demographic differences in propensity to complain, with no ground truth to separate need from reporting; a Kansas City study compared pothole repair in under- and over-reporting neighborhoods; transportation studies find lower-income and minority areas generate fewer complaints — [arXiv 1710.02452](https://arxiv.org/pdf/1710.02452); [NYU Marron](https://marroninstitute.nyu.edu/blog/equity-in-311-reporting); [NSF PAR](https://par.nsf.gov/servlets/purl/10314387)
- A 2026 Route Fifty piece on a Boston report says app channels benefit those with privileged digital access and that higher-income neighborhoods file more simultaneous enforcement requests (snippet only) — [Route Fifty, Oct 2026](https://www.route-fifty.com/digital-government/2026/10/equity-must-be-considered-when-building-resident-311-services-expert-says/416952/)
- Street Bump: a Harvard piece says it did not gain much traction among residents; potholes were about 8% of detected bumps (sunk manhole covers were bigger; 1,250 manhole covers fixed); an early MIT Technology Review piece said it cannot tell a pothole from a train track — [Harvard D3](https://d3.harvard.edu/platform-digit/submission/street-bump-crowdsourcing-better-streets-but-many-roadblocks-remain/); [Boston.gov](https://boston.gov/departments/new-urban-mechanics/street-bump); [MIT TR](https://www.technologyreview.com/2011/05/13/88309/road-repair-via-crowdsourcing/)
- FixMyStreet data can be skewed by a few high-volume reporters, and some councils refuse third-party-submitted reports — [Oxfordshire doc](https://mycouncil.oxfordshire.gov.uk/%28S%2800fjalf1nzbrxm3owxfipj55%29%29/documents/s79374/Fixmystreet.pdf?txtonly=1); [FixMyStreet](https://osm.fixmystreet.com/about/understanding-report-data)
- FixMyStreet Pro outcomes (Buckinghamshire, council-reported): 13% fewer calls, 40% fewer emails on street faults, 19% fewer misrouted reports — [mySociety 2019](https://www.mysociety.org/2019/06/28/measuring-the-savings-brought-by-fixmystreet-pro/)

### Inferences
- Staff pain is mostly routing, duplicate reports and back-end sync, not the front-end form.
- Resident pain is no feedback loop and closed-without-fix tickets, making transparent resolution tracking a clear differentiator.

### Gaps
- No staff-side survey or academic study of SeeClickFix staff complaints found; app-store star averages and review counts per city app not collected; Albany County SeeClickFix study findings not confirmed.

## What does the Open311 GeoReport v2 standard cover and how widely is it adopted?

### Takeaway
GeoReport v2 is a small REST API (six methods) for non-emergency, location-based requests, with JSON/XML. Adoption was real in 2011-2017 but the public server list is stale; it is a de facto interop layer used by SF, Boston, Chicago, DC, FixMyStreet and CivicPlus rather than a growing movement.

### Cited Findings
- Six methods: list services, get service definition by service_code, post request, list requests, get request by service_request_id (plus tokens lookup); format picked by extension (.json/.xml) — [GeoReport v2 archive](https://webarchive.library.unt.edu/web/20170118233000mp_/http://wiki.open311.org/GeoReport_v2); search summary of FixMyStreet's endpoint [FixMyStreet Open311](https://www.fixmystreet.com/open311)
- Scope: non-emergency location-based issues such as graffiti, potholes, street cleaning — [data.gov](https://federation.data.gov/open311)
- media_url is a URI to attached media; a convention for parsing it was not established, so handling is jurisdiction-specific. Response fields include service_request_id, description, lat, long, status, service_code — [GeoReport v2 archive](https://webarchive.library.unt.edu/web/20170118233000mp_/http://wiki.open311.org/GeoReport_v2)
- Auth: reads can be open; writes typically use an api_key query parameter (e.g., SF-style definitions). Exact token semantics unverified — [Cacher snippet](https://snippets.cacher.io/snippet/d5e2ab939d04d9c72936)
- Early adopters: Helsinki, Bonn, Lamia, Chicago, Toronto, San Francisco, Washington DC; a 2017 post counted 21 cities on the official servers list; Boston has a discovery file (2022 changeset); St. Louis exposes a read-only subset; Austin, Bloomington also publish endpoints — [Open311.org](https://www.open311.org/2012/07); [API Evangelist](https://apievangelist.com/2017/08/02/when-cities-use-a-common-api-definition-to-report-non-emergency-issues/); [Boston discovery](https://311.boston.gov/open311/v2/discovery.json); [St. Louis](https://stlouis-mo.gov/government/departments/information-technology/web-development/city-api/csb-api.cfm); [Austin](https://austintexas.gov/page/get-service-requests)
- FixMyStreet and CivicPlus both support/publish Open311 APIs — [FixMyStreet](https://www.fixmystreet.com/open311); [CivicPlus API listing](https://apis.io/apis/civicplus/civicplus-services-api/)

### Inferences
- A new product should implement GeoReport v2 client and server so it can submit to city 311 systems and ingest status, avoiding a rip-and-replace sale.
- Limited spec (no rich workflow, no duplicate handling, no standard media handling) leaves room for extensions.

### Gaps
- Current (2026) count of GeoReport v2 endpoints not found; wiki.open311.org servers page not reachable; Open311 GeoReport v3 / TMF status not researched.

## What are the go-to-market strategies and key gaps/differentiators?

### Takeaway
Incumbents go top-down via city procurement, bundling 311 CRM, work-order integrations and branded apps. Open lanes are resident-side transparency, equity, small-jurisdiction affordability, and cross-city UX; the hard parts are getting cities to respond and integrate.

### Cited Findings
- SeeClickFix origin was resident-first (free public reporting, then selling to governments); sale to CivicPlus in 2019 folded it into a government software bundle — [New Haven Independent](https://www.newhavenindependent.org/article/seeclickfix); [GovTech](https://www.govtech.com/biz/CivicPlus-Acquires-311-Software-Company-SeeClickFix.html)
- FixMyStreet followed a free-for-citizens plus paid Pro for councils model, with measured savings used as the sales argument — [mySociety](https://www.mysociety.org/2019/06/28/measuring-the-savings-brought-by-fixmystreet-pro/)
- Integrations (Cityworks, Accela, Salesforce) and Open311 are the main buying criteria cited in RFPs — [BidNet](https://www.bidnetdirect.com/public/supplier/solicitations/statewide/443260005227/abstract); [CivicPlus integrations](https://www.civicplus.com/seeclickfix-311-crm/integrations/)
- Nextdoor is free to agencies and offers no ticket workflow — [Nextdoor FAQ](https://blog.nextdoor.com/2020/07/17/frequently-asked-questions-about-nextdoor-for-public-agencies)

### Inferences
- Gaps to exploit: (1) public, per-ticket resolution timeline and SLA visibility; (2) duplicate detection and "me too" upvotes to cut staff noise; (3) reliable photo upload with offline queue and EXIF geotag; (4) equity-aware outreach (multi-language, phone/SMS, non-app channels) given the reporting bias studies; (5) cross-jurisdiction single app via Open311 discovery; (6) transparent pricing for small cities; (7) closing the loop when work order closes with verification photo.
- Go-to-market options: resident-first growth in neighborhoods then city outreach (SeeClickFix, FixMyStreet path); Open311 bridge for cities with no new procurement; free tier for towns. Risk: unresponsive cities cause churn and bad reviews, which are the most common complaint.

### Gaps
- No data on CAC, sales cycles, or churn for incumbents; no 2026 market share data; Improve SF, PublicStuff (now Tyler), Qscend and Comcate not profiled; legal/privacy (photo of people, public records) not researched.
