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
| India | Reserve Bank of India (RBI) | Unauthorised forex / ETP platforms (alert list) | HTML, PDF (manual extraction) | [RBI Alert List](https://rbi.org.in/scripts/bs_viewcontent.aspx?Id=4235) | [PDF](https://rbidocs.rbi.org.in/rdocs/Content/PDFs/ALERTLIST10022023CC5FC4ACD619431497A56B6894188478.PDF) |
| Japan | Financial Services Agency (FSA) | Unregistered financial instruments business (warning list) | HTML, PDF, XLSX | [FSA unregistered firms](https://www.fsa.go.jp/ordinary/chuui/mutouroku.html) | [PDF (domestic)](https://www.fsa.go.jp/ordinary/chuui/mutouroku/01.pdf) · [HTML list](https://www.fsa.go.jp/ordinary/chuui/mutouroku/04.html) |
| Kuwait | Capital Markets Authority (CMA) | Unlicensed securities entities and sites | HTML (manual extraction) | [CMA unlicensed companies](https://www.cma.gov.kw/en/web/cma/unlicensed-companies) | [HTML list](http://cma.gov.kw/UnlicensedCompanies/UnlicensedCompanies.aspx) |
| Oman | Financial Services Authority (FSA) | Unauthorised securities companies | HTML (manual extraction) | [FSA unlicensed companies](https://fsa.gov.om/Home/Page/Listofcompaniesnotlicensed) | [HTML list](https://fsa.gov.om/Home/Page/Listofcompaniesnotlicensed) |
| Thailand | Securities and Exchange Commission (SEC) | Investor alert: unsupervised securities, derivatives and digital-asset providers | HTML (manual extraction) | [SEC Investor Alert](https://market.sec.or.th/public/idisc/th/InvestorAlert) | [HTML list](https://market.sec.or.th/public/idisc/th/InvestorAlert) |
| United Arab Emirates | Capital Market Authority (CMA) | Unlicensed regulated services (warnings) | HTML (manual extraction) | [CMA warnings](https://www.uaecma.gov.ae/en/open-data/warnings) | [HTML list](https://www.uaecma.gov.ae/en/open-data/warnings) |
| Vietnam | National Cyber Security Centre (NCSC), Tín Nhiệm Mạng | Impersonation and scam websites (blacklist) | HTML (manual extraction) | [Danh sách đen](https://tinnhiemmang.vn/website-lua-dao) | [HTML list](https://tinnhiemmang.vn/website-lua-dao) |

<details>
<summary>Hong Kong (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Securities and Futures Commission (SFC) | Suspicious websites, unlicensed entities, suspicious virtual-asset platforms (alert list) | HTML (manual extraction) | [SFC Alert List](https://www.sfc.hk/en/Alert_List) | [HTML list](https://www.sfc.hk/en/Alert_List) |
| Anti-Deception Coordination Centre (ADCC, Hong Kong Police) | Fraudulent investment platforms | HTML (manual extraction) | [ADCC list](<https://www.adcc.gov.hk/en-hk/虛假投資平台名單-(chinese-version-only).html>) | [HTML list](<https://www.adcc.gov.hk/en-hk/虛假投資平台名單-(chinese-version-only).html>) |

</details>

<details>
<summary>Malaysia (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Securities Commission Malaysia (SC) | Unauthorised websites, investment products, companies and individuals (investor alert) | HTML (manual extraction) | [SC Investor Alert](https://www.sc.com.my/investor-alert) | [HTML list](https://www.sc.com.my/investor-alert) |
| Bank Negara Malaysia (BNM) | Unauthorised companies and websites, clone entities (Financial Consumer Alert) | HTML (manual extraction) | [BNM Financial Consumer Alert](https://www.bnm.gov.my/financial-consumer-alert-list) | [HTML list](https://www.bnm.gov.my/financial-consumer-alert-list) |

</details>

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
- **Warning lists, not ISP blocklists:** India (RBI), Japan (FSA), Kuwait (CMA), Malaysia (SC, BNM), Oman (FSA), Thailand (SEC), the UAE (CMA) and Hong Kong (SFC) publish unauthorised-firm / investor-alert lists. They name entities and usually their websites, are explicitly non-exhaustive, and absence from a list does not mean an entity is licensed.
- **Hong Kong (ADCC):** website URLs are defanged with `[.]` and the page has some duplicates, so clean before use. Chinese version only.
- **India (RBI):** 95 unauthorised forex/ETP entities with websites, updated 2025-11-19. The PDF host may show a bot check to automated fetchers.
- **Japan (FSA):** Japanese only. Domestic and overseas warned firms are listed separately; the domestic PDF was updated 2026-12-24 and Excel files are linked from the source page. Listing reflects status at warning time.
- **Kuwait (CMA):** 134 entries with electronic addresses (websites and social accounts), Arabic table. Entities can be removed after pledging compliance.
- **Malaysia (BNM):** the list is JavaScript-rendered, so scraping needs a rendered page, not a plain fetch.
- **Oman (FSA):** most rows are Instagram handles rather than website URLs, and some websites are named without a URL.
- **Thailand (SEC):** Thai only, JavaScript table; the same data is in the SEC Check First app.
- **Vietnam (NCSC):** 125,608 impersonation addresses (125,169 websites + 439 social accounts) as of 2026-12-26, Vietnamese only, HTML lookup with no bulk download.

## Europe

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Austria | RTR | Piracy, EU sanctions, MiCA | CSV (semicolon) | [RTR Netzsperren](https://www.rtr.at/TKP/was_wir_tun/telekommunikation/weitere-regulierungsthemen/netzneutralitaet/nn_blockings.de.html) | [CSV](https://www.rtr.at/TKP/was_wir_tun/telekommunikation/weitere-regulierungsthemen/netzneutralitaet/netzsperren.csv) |
| Belgium | Belgian Gaming Commission (KSC) | Illegal gambling | HTML (manual extraction) | [KSC list](https://www.gamingcommission.be/nl/kansspelcommissie/illegale-kansspelen/lijst-illegale-goksites-geblokkeerd-door-de-ksc) | [HTML list](https://www.gamingcommission.be/nl/kansspelcommissie/illegale-kansspelen/lijst-illegale-goksites-geblokkeerd-door-de-ksc) |
| Bulgaria | National Revenue Agency | Unlicensed gambling | XLSX | [NRA Illegal Gambling](https://nra.web.egov.bg/bg/documents/200) | [XLSX](https://nra.web.egov.bg/upload/3773/798d0dd648c7b4c1ba0620d9d4b1adf8e0044b7b/%D0%A1%D0%BF%D0%B8%D1%81%D1%8A%D0%BA%20%D0%BD%D0%B0%20%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%20%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B8%20%D0%B1%D0%B5%D0%B7%20%D0%B8%D0%B7%D0%B4%D0%B0%D0%B4%D0%B5%D0%BD%20%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%20%D0%B2%20%D0%A0%D0%B5%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%20%D0%91%D1%8A%D0%BB%D0%B3%D0%B0%D1%80%D0%B8%D1%8F%20%28Blacklist%29_17.09.2026.xlsx) |
| Croatia | Ministry of Finance, Tax Administration (Porezna uprava) | Illegal gambling | HTML (manual extraction) | [Prohibited gambling web addresses](https://porezna-uprava.gov.hr/hr/Print/3984) | [HTML list](https://porezna-uprava.gov.hr/hr/Print/3984) |
| Cyprus | National Betting Authority | Illegal gambling and betting | TXT | [NBA illegal gambling](https://nba.gov.cy/en/illegalgambling/) | [BlockingListLatest.txt](https://nba.gov.cy/wp-content/uploads/BlockingListLatest.txt) |
| Czechia | Czech Telecommunication Office (ČTÚ) | Gambling, medicines, food safety, veterinary | CSV, XLSX | [ČTÚ blocked sites](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby) | [CSV](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby/csv) · [XLSX](https://ctu.gov.cz/vyhledavaci-databaze/blokovane-weby/xlsx) |
| Denmark | Danish Gambling Authority (Spillemyndigheden) | Illegal gambling | PDF (manual extraction) | [Spillemyndigheden](https://svmn.dk/aktuelt/presse-nyheder/pressemeddelelser/98-ulovlige-spilsider-blokeret-vaeddemaal-paa-krig-og-drab-vaekker-harme-hos-skatte-og-vaekstminister?utm_source=chatgpt.com) | [PDF](https://svmn.dk/media/j2kn1rlo/liste-over-blokerede-spilsider.pdf) |
| Estonia | Tax and Customs Board (EMTA) | Illegal remote gambling | CSV (index;domain), PDF | [EMTA blocked sites](https://www.emta.ee/ariklient/registreerimine-ettevotlus/hasartmangukorraldajale/blokeeritud-hasartmangu) | [CSV](https://ncfailid.emta.ee/s/Bb992coHp8bnCrS/download/blokeeritud_domeeninimed.csv) |
| Finland | FIN-FSA | Unauthorised financial firms (warning list) | HTML (manual extraction) | [FIN-FSA warnings](https://www.finanssivalvonta.fi/en/registers/warning-lists/warnings-concerning-unauthorised-service-providers/) | [HTML list](https://www.finanssivalvonta.fi/en/registers/warning-lists/warnings-concerning-unauthorised-service-providers/) |
| France | Autorité Nationale des Jeux (ANJ) | Illegal gambling (non-exhaustive) | CSV (semicolon) | [ANJ blockage list](https://anj.fr/lanj-publie-la-liste-des-sites-ayant-fait-lobjet-dun-ordre-de-blocage-et-de-dereferencement) | [CSV](https://ressources.anj.fr/blocage_sites_illegaux/blocage_sites_illegaux.csv) |
| Germany | BaFin | Unauthorised financial firms, fraudulent websites (warnings) | HTML (manual extraction) | [BaFin warnings](https://www.bafin.de/DE/verbraucherinnen-verbraucher/news-warnungen/warnmeldungen/warnmeldungen_node.html) | [HTML list](https://www.bafin.de/DE/verbraucherinnen-verbraucher/news-warnungen/warnmeldungen/warnmeldungen_node.html) |
| Greece | Hellenic Gaming Commission (HGC) | Illegal gambling (blacklist) | XLSX, HTML | [HGC blacklist](https://hgc.gov.gr/en/public-players/blacklist/) | [XLSX](https://hgc.gov.gr/wp-content/uploads/blacklist_en.xlsx) |
| Hungary | SZTFH | Gambling and gambling ads | HTML (manual extraction) | [Register](https://sztfh.hu/nyilvantartasok/szerencsejatekugyi-blokkolt-honlapok/) | [HTML list](https://sztfh.hu/nyilvantartasok/szerencsejatekugyi-blokkolt-honlapok/) |
| Ireland | Central Bank of Ireland | Unauthorised financial firms (warning list) | HTML (manual extraction) | [Unauthorised firms](https://www.centralbank.ie/regulation/how-we-regulate/authorisation/unauthorised-firms) | [HTML list](https://www.centralbank.ie/regulation/how-we-regulate/authorisation/unauthorised-firms) |
| Italy | Agenzia delle Dogane e dei Monopoli (ADM) | Illegal gambling (inhibited sites) | TXT, PDF | [Siti soggetti ad inibizione](https://www.adm.gov.it/portale/siti-web-inibiti-giochi) | [TXT · PDF (on source page)](https://www.adm.gov.it/portale/siti-web-inibiti-giochi) |
| Latvia | NEPLP | Piracy, security, EU sanctions, copyright | TXT | [NEPLP restrictions](https://www.neplp.lv/lv/piekluves-ierobezosana-timekla-vietnem) | [TXT](https://www.neplp.lv/lv/media/4991/download?attachment) |
| Lithuania | Gaming Control Authority (LPT) | Illegal gambling | HTML (manual extraction) | [Illegal gambling operators](https://lpt.lrv.lt/lt/nelegalios-losimu-veiklos-vykdytojai/nelegalios-losimu-veiklos-vykdytoju-sarasas) | [HTML list](https://lpt.lrv.lt/lt/nelegalios-losimu-veiklos-vykdytojai/nelegalios-losimu-veiklos-vykdytoju-sarasas) |
| Luxembourg | CSSF | Unauthorised financial firms, fraudulent websites (warnings) | HTML (manual extraction) | [CSSF warnings](https://www.cssf.lu/en/warnings/) | [HTML list](https://www.cssf.lu/en/warnings/) |
| Malta | MFSA | Unauthorised financial firms (warnings) | HTML (manual extraction) | [MFSA warnings](https://www.mfsa.mt/news/warnings/mfsa-warnings/) | [HTML list](https://www.mfsa.mt/news/warnings/mfsa-warnings/) |
| Moldova | Public Services Agency (ASP) | Unauthorized online gambling | TXT, XLSX | [Jocuri de noroc neautorizate – ASP Moldova](https://www.asp.gov.md/ro/date-deschise/jocuri-de-noroc-nu-autorizate) | [TXT](https://www.asp.gov.md/sites/default/files/date-deschise/data/blocklistweb.txt?v=23122026) · [XLSX](https://www.asp.gov.md/sites/default/files/date-deschise/data/lista-platforme-neautorizate-jocuri-de-noroc.xlsx?v=23122026) |
| Netherlands | ACM | Sanctioned Russian media (non-exhaustive) | XLSX, PDF | [ACM guidance](https://www.acm.nl/en/node/29524) | [XLSX](https://www.acm.nl/system/files/documents/praktische-lijst-met-gesanctioneerde-websites-acm_1.xlsx) |
| Norway | Lottstift | Illegal gambling | CSV | [Lottstift blocking](https://lottstift.no/for-spillere/blokkering-av-ulovlige-pengespillsider/) | [CSV](https://lottstift.no/app/uploads/2026/11/Blokkerte-nettsteder-februar-2026-2.csv) |
| Poland | Ministry of Finance | Illegal gambling | JSON, XML | [Register](https://hazard.mf.gov.pl/) | [JSON](https://hazard.mf.gov.pl/BlockedRegisterPositions?pageIndex=1&pageSize=100000) · [XML subscription](https://hazard.mf.gov.pl/Subskrybuj) |
| Romania | ONJN | Unauthorized gambling | TXT | [ONJN blacklist](https://onjn.gov.ro/lista-neagra/) | [TXT](https://onjn.gov.ro/wp-content/uploads/Onjn.gov.ro/Acasa/BlackList/Lista-neagra.txt) |
| Slovakia | URHH | Illegal gambling | CSV, XML, XLSX | [List page](https://www.urhh.sk/urad/dozor-a-kontrola/zakazane-ponuky/zoznam-zakazanych-ponuk/) | [CSV (latest)](https://www.urhh.sk/wp-content/uploads/urhh/8/zoznam_zakazanych_ponuk_21122026.CSV) |
| Spain | Ministry of Culture, S2CPI | Copyright piracy | PDF (manual extraction) | [S2CPI index](https://www.cultura.gob.es/cultura/propiedadintelectual/lucha-contra-la-pirateria/s2cpi/listadowebs.html) | [Weekly PDF](https://www.cultura.gob.es/dam/jcr:9170d298-e342-4a02-81f1-14f7045b02bc/listado-semanal-webs.pdf) |
| Sweden | Finansinspektionen (FI) | Unauthorised financial firms (warning list) | HTML (manual extraction) | [FI Warning List](https://www.fi.se/warning) | [HTML list](https://www.fi.se/warning) |
| Switzerland | Gespa (with ESBK) | Illegal online gambling | PDF (signed, manual extraction) | [Gespa page](https://www.gespa.ch/de/bekaempfung-illegaler-aktivitaeten/zugangssperre) | [Latest PDF](https://blocklist.gespa.ch/gespa_blocklist_20261124.pdf) |
| Ukraine | PlayCity / НКЕК | Illegal online casinos | CSV, JSON, XLSX | [Monitoring system](https://monitoring.pc.gov.ua/) | [Export](https://monitoring.pc.gov.ua/export-all) |
| United Kingdom | Financial Conduct Authority (FCA) | Unauthorised financial firms (warning list) | HTML (manual extraction), RSS | [FCA Warning List](https://www.fca.org.uk/consumers/warning-list-unauthorised-firms) | [HTML list](https://www.fca.org.uk/consumers/warning-list-unauthorised-firms) |

### Notes

- **Bulgaria (NRA):** the `Blacklist` sheet has 9,469 rows. A cell can hold several whitespace-separated URLs, so split before parsing. A whitelist PDF of licensed operators sits on the same page.
- **Czechia (ČTÚ):** ISPs must block these under §115b of Act No. 127/2005. The CSV has 4,377 rows (4,309 active) from the Ministry of Finance, SÚKL, SZPI and ÚSKVBL.
- **Moldova (ASP):** the TXT has 20,826 unique entries (version 2026-12-23), and the links carry a `?v=` date.
- **Norway (Lottstift):** updates are irregular; the hosted CSV is dated February 2026 (uploaded 2026-11-11), so it may lag.
- **Poland (Ministry of Finance):** the JSON endpoint needs `X-Requested-With: XMLHttpRequest`; `pageSize=100000` returned all 61,405 entries. The XML PULL/PUSH feed is available by subscription.
- **Romania (ONJN):** the TXT sits behind a JavaScript challenge; the page also ships a DNS update script for providers. 3,012 sites listed.
- **Slovakia (URHH):** ISPs must block within five days. Snapshots are weekly and the date is in the filename (`zoznam_zakazanych_ponuk_DDMMYYYY.CSV`), so swap the date each week; the list page always has the latest.
- **Ukraine (PlayCity / НКЕК):** export needs a reCAPTCHA token. 33,229 domains, ISP database downloads, and the site is marked as testing.
- **Croatia (Tax Administration):** web addresses under prohibition orders; blocking takes effect within 15 days of the order date shown in the list.
- **Greece (HGC):** the blacklist XLSX carries website, domain, owner and the HGC decision for each unlicensed provider.
- **Italy (ADM):** inhibited gambling sites under Art. 102 of Decree-Law 104/2020. The source page links the current list as PDF and TXT plus a SHA-256 control file; the version checked was updated 2026-11-10, valid from 2026-11-25. Blocked sites redirect to an ADM notice page.
- **Lithuania (LPT):** illegal gambling operators/domains with the court ruling per entry (version NLV-29, 2026-12-17); ISP and payment blocking.
- **Warning lists, not ISP blocklists:** Finland (FIN-FSA), Germany (BaFin), Ireland (Central Bank), Luxembourg (CSSF, 819 warnings), Malta (MFSA), Sweden (FI) and the United Kingdom (FCA) publish unauthorised-firm warning lists. Entries often name domains and clone firms, are non-exhaustive, and absence does not mean a firm is authorised. The FCA list also has an RSS feed linked from the source page; BaFin's page shows the latest 50 warnings with a full overview linked from it.
- **PDF/HTML-only sources:** Belgium (KSC), Croatia (Tax Administration), Denmark (Spillemyndigheden), Hungary (SZTFH), Lithuania (LPT), Spain (S2CPI), Switzerland (Gespa) and the financial warning lists above publish HTML or PDF lists only.

## North America

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Panama | Superintendencia de Bancos de Panamá (SBP) | Unauthorised financial entities (warning list) | HTML (manual extraction) | [SBP advertencia](https://www.superbancos.gob.pa/advertencia) | [HTML list](https://www.superbancos.gob.pa/advertencia) |

<details>
<summary>Canada (3 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Autorité des marchés financiers (AMF, Québec) | Unauthorised financial entities, high-risk platforms (investor warnings) | HTML (manual extraction) | [AMF investor warnings](https://lautorite.qc.ca/en/general-public/media-centre/investor-warnings) | [HTML list](https://lautorite.qc.ca/en/general-public/media-centre/investor-warnings) |
| BC Securities Commission (BCSC) | Unauthorised financial entities (Investment Caution List) | HTML (manual extraction) | [BCSC Investment Caution List](https://www.bcsc.bc.ca/enforcement/early-intervention/investment-caution-list) | [HTML list](https://www.bcsc.bc.ca/enforcement/early-intervention/investment-caution-list) |
| Ontario Securities Commission (OSC) | Unauthorised financial entities (investor warnings and alerts) | HTML (manual extraction) | [OSC investor warnings](https://www.osc.ca/en/investors/investor-warnings-and-alerts) | [HTML list](https://www.osc.ca/en/investors/investor-warnings-and-alerts) |

</details>

<details>
<summary>United States (3 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Securities and Exchange Commission (SEC) | Unregistered soliciting entities, impersonators, fictitious regulators (PAUSE) | HTML (manual extraction) | [SEC PAUSE](https://www.sec.gov/enforcement-litigation/public-alerts-unregistered-soliciting-entities) | [HTML list](https://www.sec.gov/enforcement-litigation/public-alerts-unregistered-soliciting-entities) |
| Commodity Futures Trading Commission (CFTC) | Registration-deficient foreign entities (RED List) | HTML (manual extraction) | [CFTC RED List](https://www.cftc.gov/LearnAndProtect/Resources/Check/redlist.htm) | [HTML list](https://www.cftc.gov/LearnAndProtect/Resources/Check/redlist.htm) |
| Office of the United States Trade Representative (USTR) | Piracy and counterfeiting (Notorious Markets List) | PDF (manual extraction) | [2024 Review of Notorious Markets](https://ustr.gov/about/policy-offices/press-office/ustr-archives/2007-2024-press-releases/ustr-releases-2024-review-notorious-markets-counterfeiting-and-piracy) | [PDF](https://ustr.gov/sites/default/files/2024%20Review%20of%20Notorious%20Markets%20of%20Counterfeiting%20and%20Piracy%20%28final%29.pdf) |

</details>

### Notes

- **Canada:** all three lists are provincial securities regulators, not federal. AMF (Québec), BCSC and OSC warnings name entities and their websites, are updated as warnings are issued, and are explicitly non-exhaustive.
- **Panama (SBP):** standing list of persons and companies with no banking licence in or from Panama and not authorised to use "banco" or derivatives.
- **United States (SEC PAUSE):** three sub-categories — unregistered soliciting entities, impersonators of genuine firms, and fictitious regulators. Inclusion is not a finding of a violation.
- **United States (CFTC RED List):** foreign entities that appear to require CFTC registration (forex, binary options, crypto, precious metals), ~300 entities. Inclusion is not a court or CFTC violation finding.
- **United States (USTR):** annual Notorious Markets report; the 2024 edition (released 2025-01-08) names 38 online and 33 physical markets in the report body. Non-exhaustive and not a legal-violation finding, so domains have to be extracted from the PDF text.

## South America

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Argentina | ENACOM | Piracy, gambling, mixed court orders | XLSX annex, PDF | [Index](https://www.enacom.gob.ar/bloqueo-de-sitios-web-y-lineas-telefonicas-2026_p6725) | [XLSX](https://www.enacom.gob.ar/multimedia/noticias/archivos/202608/archivo_20260826125529_3547.xlsx) |
| Brazil | Comissão de Valores Mobiliários (CVM) | Unauthorised financial entities, irregular offers (stop orders) | HTML (manual extraction) | [CVM alertas](https://www.gov.br/cvm/pt-br/assuntos/protecao/alertas/ofertas-atuacoes-irregulares) | [HTML list](https://www.gov.br/cvm/pt-br/assuntos/protecao/alertas/ofertas-atuacoes-irregulares) |
| Chile | Comisión para el Mercado Financiero (CMF) | Unauthorised financial entities (Alertas Ciudadanas) | HTML (manual extraction) | [CMF Alertas Ciudadanas](https://www.cmfchile.cl/portal/principal/613/w3-propertyvalue-43333.html#alerta_alertas_listado) | [HTML list](https://www.cmfchile.cl/portal/principal/613/w3-propertyvalue-43333.html#alerta_alertas_listado) |
| Ecuador | Superintendencia de Bancos (SB) | Unauthorised financial entities | HTML (manual extraction) | [Entidades no autorizadas](https://www.superbancos.gob.ec/bancos/listado-de-entidades-no-autorizadas-a-operar-en-el-pais/) | [HTML list](https://www.superbancos.gob.ec/bancos/listado-de-entidades-no-autorizadas-a-operar-en-el-pais/) |
| Uruguay | Banco Central del Uruguay (BCU) | Unauthorised financial entities (advertencias) | HTML (manual extraction), PDF | [BCU advertencias](https://usuariofinanciero.bcu.gub.uy//recomendaciones-y-advertencias/) | [HTML list](https://usuariofinanciero.bcu.gub.uy//recomendaciones-y-advertencias/) |

<details>
<summary>Colombia (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Coljuegos | Illegal gambling (blocked web pages) | ZIP (TXT, one domain per line) | [Gerencia Control Operaciones Ilegales](https://www.coljuegos.gov.co/documentos/212657/gerencia-control-operaciones-ilegales/) | [ZIP (latest on source page)](https://www.coljuegos.gov.co/documentos/212657/gerencia-control-operaciones-ilegales/) |
| Superintendencia Financiera de Colombia (SFC) | Unauthorised financial firms (Lista de firmas no autorizadas) | HTML (manual extraction) | [SFC lista de firmas no autorizadas](https://www.superfinanciera.gov.co/publicaciones/10108685/sala-de-prensaadvertencias-y-medidas-administrativas-por-ejercicio-ilegal-de-actividad-financieraactividad-no-autorizadalista-de-firmas-no-autorizadas-10108685/) | [HTML list](https://www.superfinanciera.gov.co/publicaciones/10108685/sala-de-prensaadvertencias-y-medidas-administrativas-por-ejercicio-ilegal-de-actividad-financieraactividad-no-autorizadalista-de-firmas-no-autorizadas-10108685/) |

</details>

### Notes

- **Argentina (ENACOM):** the index is mostly individual court-order PDFs; the XLSX annex has 300 domains in a `Sitios web` sheet. ISP blocking is mandatory once ordered by a court.
- **Brazil (CVM):** stop orders (Deliberações and Atos Declaratórios, linked from the source page) name the firm and website and order immediate suspension under a daily fine; covers irregular securities offers, forex, crypto and pyramids.
- **Chile (CMF):** alert registry of entities possibly raising funds or providing financial services without CMF authorisation; alerts name the entity and website and are updated several times a month.
- **Colombia (Coljuegos):** the strongest machine-readable list in the region — 74,125 domains in the 2026-12-15 ZIP, updated roughly monthly with dated, count-suffixed filenames (`Publicación_DD_MM_YYYY_<count>.zip`), with an archive of prior months and a separate ZIP for illegal social-media profiles on the same page. Absence does not mean a site is authorised.
- **Colombia (SFC):** reactive list built from citizen queries, table by year; absence proves nothing.
- **Ecuador (SB):** standing list of entities not authorised to perform financial activities, with impersonation disclaimers against similarly named legitimate institutions.
- **Uruguay (BCU):** dated warning index, individual warnings as PDFs, often naming websites.

## Africa

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Egypt | Financial Regulatory Authority (FRA) | Unlicensed non-bank financial entities and websites (Negative List) | HTML (manual extraction) | [FRA Negative List](https://services.fra.gov.eg/alerts) | [HTML list](https://services.fra.gov.eg/alerts) |

### Notes

- **Egypt (FRA):** public registry of unlicensed entities, websites and social-media pages identified through verified reports, updated periodically. Most other African regulators checked publish individual warning notices or licensed-operator registers rather than a consolidated list, so they are not listed here.

## Oceania

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| New Zealand | Financial Markets Authority (FMA) | Fraud, scams and unauthorised financial platforms (warnings and alerts) | HTML (manual extraction) | [FMA warnings and alerts](https://www.fma.govt.nz/library/warnings-and-alerts) | [HTML list](https://www.fma.govt.nz/library/warnings-and-alerts) |

<details>
<summary>Australia (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Australian Communications and Media Authority (ACMA) | Illegal gambling (blocked websites) | HTML (manual extraction) | [Latest illegal online gambling websites blocked](https://www.acma.gov.au/articles/2026-12/latest-illegal-online-gambling-websites-blocked) | [HTML list](https://www.acma.gov.au/articles/2026-12/latest-illegal-online-gambling-websites-blocked) |
| Australian Securities and Investments Commission (ASIC, via Moneysmart) | Unauthorised financial and investment platforms (Investor Alert List) | JSON, HTML | [Moneysmart Investor Alert List](https://moneysmart.gov.au/check-and-report-scams/investor-alert-list) | [JSON](https://static.moneysmart.gov.au/_data/investor-alert-list.json) |

</details>

### Notes

- **Australia (ACMA):** ISP blocking under the Interactive Gambling Act 2001; 1,864 illegal gambling and affiliate websites blocked since November 2019 as of 2026-12-10. Quarterly reports list each round's blocked domains and link the full blocked list, so the full set has to be aggregated from the reports and the linked list.
- **Australia (ASIC):** the JSON feed carries names, websites, emails, category and dates; the page was last updated 2026-10-26. The most machine-readable warning list in this catalog.
- **New Zealand (FMA):** paginated warning list; individual warning pages name scam and imposter websites and domains. No bulk download.

## Licensing and Commercial Use

- Austria (RTR, open data) and Taiwan (Open Government Data License v1.0) are the only sources with an explicit reuse licence; both require attribution.
- For every other source, commercial-use and redistribution terms are unknown. Get written permission before shipping the data in a product; a downloadable file is not automatically free to reuse.
- Several lists exist for ISP compliance (Czechia, Poland, Norway, Switzerland, Ukraine) and may be restricted by law or terms even when the file is public.
- Financial warning and investor-alert lists are not blocklists: inclusion is a regulator's warning, not always a court finding, and the lists are non-exhaustive. Treat a match as a risk signal, not proof of illegality.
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
