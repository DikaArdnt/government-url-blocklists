# Government URL Blocklists

Official government and regulator URL/domain blocklists, with the official dataset page and a direct download where one exists. Made for URL shorteners, link managers, hosting and moderation systems.

## Contents

- [Asia](#asia)
- [Europe](#europe)
- [North America](#north-america)
- [South America](#south-america)
- [Africa](#africa)
- [Oceania](#oceania)
- [Licensing and Commercial Use](#licensing-and-commercial-use)
- [Contributing](#contributing)

## Asia

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Indonesia | Komdigi (TrustPositif) | General prohibited content | TXT (partially redacted) | [TrustPositif](https://trustpositif.komdigi.go.id/) | [TXT](https://trustpositif.komdigi.go.id/assets/db/domains) |

<details>
<summary>Taiwan (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| National Police Agency, Criminal Investigation Bureau (165 hotline) | Fraud and scam domains | CSV (UTF-8) | [data.gov.tw](https://data.gov.tw/dataset/176455) | [CSV](https://opdadm.moi.gov.tw/api/v1/no-auth/resource/api/dataset/29E8E643-88ED-4952-B21E-BD42A3B7108C/resource/8A92FCD2-C311-4DA8-8E72-DF3B51430B8A/download) |
| Ministry of Digital Affairs, Digital Industry Agency | Scam URLs and domains | JSON, XML | [data.gov.tw](https://data.gov.tw/dataset/165027) | [JSON](https://www-api.moda.gov.tw/OpenData/Files/16352) · [XML](https://www-api.moda.gov.tw/OpenData/Files/12998) |

</details>

### Notes

- **Indonesia (TrustPositif):** the public TXT is ~246 MB / 10.5M lines, and every line is partially redacted (e.g. `p**********nisindonesia.wordpress.com`), so it can't be used for exact matching. The site's single-domain lookup needs a CAPTCHA; no public API.
- **Taiwan:** the NPA list is monthly and covers domains whose DNS resolution was suspended under Art. 42 of the Fraud Crime Prevention Act. MODA's list is irregular (latest 2026-10-08); the Digital Industry Agency is a TWNIC RPZ trusted reporter, so these are suspension requests, not court orders.

## Europe

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Austria | RTR | Piracy, EU sanctions, MiCA | CSV (semicolon) | [RTR Netzsperren](https://www.rtr.at/TKP/was_wir_tun/telekommunikation/weitere-regulierungsthemen/netzneutralitaet/nn_blockings.de.html) | [CSV](https://www.rtr.at/TKP/was_wir_tun/telekommunikation/weitere-regulierungsthemen/netzneutralitaet/netzsperren.csv) |
| Belgium | Belgian Gaming Commission (KSC) | Illegal gambling | HTML (manual extraction) | [KSC list](https://www.gamingcommission.be/nl/kansspelcommissie/illegale-kansspelen/lijst-illegale-goksites-geblokkeerd-door-de-ksc) | [HTML list](https://www.gamingcommission.be/nl/kansspelcommissie/illegale-kansspelen/lijst-illegale-goksites-geblokkeerd-door-de-ksc) |
| Bulgaria | National Revenue Agency | Unlicensed gambling | XLSX | [NRA Illegal Gambling](https://nra.web.egov.bg/bg/documents/200) | [XLSX](https://nra.web.egov.bg/upload/3773/798d0dd648c7b4c1ba0620d9d4b1adf8e0044b7b/%D0%A1%D0%BF%D0%B8%D1%81%D1%8A%D0%BA%20%D0%BD%D0%B0%20%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%20%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B8%20%D0%B1%D0%B5%D0%B7%20%D0%B8%D0%B7%D0%B4%D0%B0%D0%B4%D0%B5%D0%BD%20%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%20%D0%B2%20%D0%A0%D0%B5%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%20%D0%91%D1%8A%D0%BB%D0%B3%D0%B0%D1%80%D0%B8%D1%8F%20%28Blacklist%29_17.09.2026.xlsx) |
| Cyprus | National Betting Authority | Illegal gambling and betting | TXT | [NBA illegal gambling](https://nba.gov.cy/en/illegalgambling/) | [BlockingListLatest.txt](https://nba.gov.cy/wp-content/uploads/BlockingListLatest.txt) |
| Czechia | Czech Telecommunication Office (ČTÚ) | Gambling, medicines, food safety, veterinary | CSV, XLSX | [ČTÚ blocked sites](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby) | [CSV](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby/csv) · [XLSX](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby/xlsx) |
| Denmark | Danish Gambling Authority (Spillemyndigheden) | Illegal gambling | PDF (manual extraction) | [Spillemyndigheden](https://svmn.dk/aktuelt/presse-nyheder/pressemeddelelser/98-ulovlige-spilsider-blokeret-vaeddemaal-paa-krig-og-drab-vaekker-harme-hos-skatte-og-vaekstminister?utm_source=chatgpt.com) | [PDF](https://svmn.dk/media/j2kn1rlo/liste-over-blokerede-spilsider.pdf) |
| Estonia | Tax and Customs Board (EMTA) | Illegal remote gambling | CSV (index;domain), PDF | [EMTA blocked sites](https://www.emta.ee/ariklient/registreerimine-ettevotlus/hasartmangukorraldajale/blokeeritud-hasartmangu) | [CSV](https://ncfailid.emta.ee/s/Bb992coHp8bnCrS/download/blokeeritud_domeeninimed.csv) |
| France | Autorité Nationale des Jeux (ANJ) | Illegal gambling (non-exhaustive) | CSV (semicolon) | [ANJ blockage list](https://anj.fr/lanj-publie-la-liste-des-sites-ayant-fait-lobjet-dun-ordre-de-blocage-et-de-dereferencement) | [CSV](https://ressources.anj.fr/blocage_sites_illegaux/blocage_sites_illegaux.csv) |
| Hungary | SZTFH | Gambling and gambling ads | HTML (manual extraction) | [Register](https://sztfh.hu/nyilvantartasok/szerencsejatekugyi-blokkolt-honlapok/) | [HTML list](https://sztfh.hu/nyilvantartasok/szerencsejatekugyi-blokkolt-honlapok/) |
| Latvia | NEPLP | Piracy, security, EU sanctions, copyright | TXT | [NEPLP restrictions](https://www.neplp.lv/lv/piekluves-ierobezosana-timekla-vietnem) | [TXT](https://www.neplp.lv/lv/media/4991/download?attachment) |
| Moldova | Public Services Agency (ASP) | Unauthorized online gambling | TXT, XLSX | [Jocuri de noroc neautorizate – ASP Moldova](https://www.asp.gov.md/ro/date-deschise/jocuri-de-noroc-nu-autorizate) | [TXT](https://www.asp.gov.md/sites/default/files/date-deschise/data/blocklistweb.txt?v=23122026) · [XLSX](https://www.asp.gov.md/sites/default/files/date-deschise/data/lista-platforme-neautorizate-jocuri-de-noroc.xlsx?v=23122026) |
| Netherlands | ACM | Sanctioned Russian media (non-exhaustive) | XLSX, PDF | [ACM guidance](https://www.acm.nl/en/node/29524) | [XLSX](https://www.acm.nl/system/files/documents/praktische-lijst-met-gesanctioneerde-websites-acm_1.xlsx) |
| Norway | Lottstift | Illegal gambling | CSV | [Lottstift blocking](https://lottstift.no/for-spillere/blokkering-av-ulovlige-pengespillsider/) | [CSV](https://lottstift.no/app/uploads/2026/11/Blokkerte-nettsteder-februar-2026-2.csv) |
| Poland | Ministry of Finance | Illegal gambling | JSON, XML | [Register](https://hazard.mf.gov.pl/) | [JSON](https://hazard.mf.gov.pl/BlockedRegisterPositions?pageIndex=1&pageSize=100000) · [XML subscription](https://hazard.mf.gov.pl/Subskrybuj) |
| Romania | ONJN | Unauthorized gambling | TXT | [ONJN blacklist](https://onjn.gov.ro/lista-neagra/) | [TXT](https://onjn.gov.ro/wp-content/uploads/Onjn.gov.ro/Acasa/BlackList/Lista-neagra.txt) |
| Slovakia | URHH | Illegal gambling | CSV, XML, XLSX | [List page](https://www.urhh.sk/urad/dozor-a-kontrola/zakazane-ponuky/zoznam-zakazanych-ponuk/) | [CSV (latest)](https://www.urhh.sk/wp-content/uploads/urhh/8/zoznam_zakazanych_ponuk_21122026.CSV) |
| Spain | Ministry of Culture, S2CPI | Copyright piracy | PDF (manual extraction) | [S2CPI index](https://www.cultura.gob.es/cultura/propiedadintelectual/lucha-contra-la-pirateria/s2cpi/listadowebs.html) | [Weekly PDF](https://www.cultura.gob.es/dam/jcr:9170d298-e342-4a02-81f1-14f7045b02bc/listado-semanal-webs.pdf) |
| Switzerland | Gespa (with ESBK) | Illegal online gambling | PDF (signed, manual extraction) | [Gespa page](https://www.gespa.ch/de/bekaempfung-illegaler-aktivitaeten/zugangssperre) | [Latest PDF](https://blocklist.gespa.ch/gespa_blocklist_20261124.pdf) |
| Ukraine | PlayCity / НКЕК | Illegal online casinos | CSV, JSON, XLSX | [Monitoring system](https://monitoring.pc.gov.ua/) | [Export](https://monitoring.pc.gov.ua/export-all) |

### Notes

- **Bulgaria (NRA):** the `Blacklist` sheet has 9,469 rows. A cell can hold several whitespace-separated URLs, so split before parsing. A whitelist PDF of licensed operators sits on the same page.
- **Czechia (ČTÚ):** ISPs must block these under §115b of Act No. 127/2005. The CSV has 4,377 rows (4,309 active) from the Ministry of Finance, SÚKL, SZPI and ÚSKVBL.
- **Moldova (ASP):** the TXT has 20,826 unique entries (version 2026-12-23), and the links carry a `?v=` date.
- **Norway (Lottstift):** updates are irregular; the hosted CSV is dated February 2026 (uploaded 2026-11-11), so it may lag.
- **Poland (Ministry of Finance):** the JSON endpoint needs `X-Requested-With: XMLHttpRequest`; `pageSize=100000` returned all 61,405 entries. The XML PULL/PUSH feed is available by subscription.
- **Romania (ONJN):** the TXT sits behind a JavaScript challenge; the page also ships a DNS update script for providers. 3,012 sites listed.
- **Slovakia (URHH):** ISPs must block within five days. Snapshots are weekly and the date is in the filename (`zoznam_zakazanych_ponuk_DDMMYYYY.CSV`), so swap the date each week; the list page always has the latest.
- **Ukraine (PlayCity / НКЕК):** export needs a reCAPTCHA token. 33,229 domains, ISP database downloads, and the site is marked as testing.
- **PDF/HTML-only sources:** Belgium (KSC), Denmark (Spillemyndigheden), Hungary (SZTFH), Spain (S2CPI) and Switzerland (Gespa) publish HTML or PDF lists only.

## North America

No sources listed yet.

## South America

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Argentina | ENACOM | Piracy, gambling, mixed court orders | XLSX annex, PDF | [Index](https://www.enacom.gob.ar/bloqueo-de-sitios-web-y-lineas-telefonicas-2026_p6725) | [XLSX](https://www.enacom.gob.ar/multimedia/noticias/archivos/202608/archivo_20260826125529_3547.xlsx) |

### Notes

- **Argentina (ENACOM):** the index is mostly individual court-order PDFs; the XLSX annex has 300 domains in a `Sitios web` sheet. ISP blocking is mandatory once ordered by a court.

## Africa

No sources listed yet.

## Oceania

No sources listed yet. Australia's ACMA publishes an HTML list of blocked illegal gambling sites.

## Licensing and Commercial Use

- Austria (RTR, open data) and Taiwan (Open Government Data License v1.0) are the only sources with an explicit reuse licence; both require attribution.
- For every other source, commercial-use and redistribution terms are unknown. Get written permission before shipping the data in a product; a downloadable file is not automatically free to reuse.
- Several lists exist for ISP compliance (Czechia, Poland, Norway, Switzerland, Ukraine) and may be restricted by law or terms even when the file is public.
- Lists can be non-exhaustive, stale or redacted, and a listed URL isn't illegal everywhere. Check the current law with the authority; nothing here is legal advice.

## Contributing

Pull requests welcome. For a new source, include:

- the official dataset page and a direct file or API URL;
- country, authority, list name and category;
- verified format, plus a short redacted sample;
- access restrictions, update frequency and legal scope;
- licensing or commercial-use terms, or `Unknown`;
- the date you verified it.

See [CONTRIBUTING.md](CONTRIBUTING.md).
