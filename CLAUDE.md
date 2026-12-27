# martincarlsson.se

## Vad det här är
Personlig ensidessajt för Martin Carlsson, Tierp. Syftet är att Google ska koppla
sökningar på "Martin Carlsson" (särskilt "Martin Carlsson Tierp" och "Martin Carlsson
Länsförsäkringar") till rätt person. Namnet är vanligt; sida 1 på Google ägs idag av en
läkare, en hockeyspelare och en Sweden Rock-redaktör. Sajten är det tydliga "hemmet"
för just den här Martin Carlsson.

Live på https://martincarlsson.se sedan 2026-09-26 (GitHub Pages, egen domän, https).

## Om Martin (den du jobbar med)
- Bakgrund: växte upp i Gävle (gick i Söderskolan), bodde i Stockholm 2007–2012,
  bor i Tierp sedan 2012. Står i bio-texten på sajten sedan 2026-11-01.
- Kallas "Chefen". Senior inom IT men inte utvecklare: kan läsa kod, skriver den inte.
- Vill ha korta, tydliga steg-för-steg-instruktioner när han ska göra något själv.
- Gillar rak kommunikation, humor och att bli motsagd när något låter för bra.
- Dagtid: Chef Trygghetstjänster på Länsförsäkringar Gävleborg, ansvarig för Alf
  (proaktiv trygghetstjänst för smarta hem).
- Kvällar och helger: medgrundare av Successifier AB tillsammans med huvudgrundaren
  Rickard Collander. Fokus just nu: supportifier.se (AI-kunskapsbas för kundservice
  hos små och medelstora företag). Sajter: successifier.com, successifier.se.
- Politik: Moderaterna i Tierps kommun. Efter valet 2026 andra ersättare i
  kommunfullmäktige. Politikkortet länkar till kommunens webb-tv från fullmäktige.
- LinkedIn: https://www.linkedin.com/in/martincarlsson/ (nyligen bytt från
  martincarlsson1; publik profil är påslagen). Instagram: @martinizi.
  Facebook: https://www.facebook.com/martin.carlsson. E-post: martin.carlsson@gmail.com
  (visas på sajten, men aldrig i klartext i källkoden, se Teknik).

## Teknik
- Ren statisk HTML, ingen byggprocess, inga ramverk, inga npm-paket. Håll det så.
- Filer: index.html (allt innehåll, CSS, JavaScript och schema.org Person-markering i
  en fil), martin-carlsson.jpg (porträtt 880x1100, ~145 KB), martin-carlsson-og.jpg
  (delningsbild 1200x630 för og:image), robots.txt, sitemap.xml, .nojekyll, CNAME.
- Flikikon (sedan 2026-12-27): favicon.ico (16/32/48), favicon-192.png och
  apple-touch-icon.png i roten: "MC" i krämvitt på mörk rundad kvadrat med orange
  streck. Länkas från alla tre sidorna. Ritad med Pillow och typsnittet Inter.
- sitemap.xml: uppdatera <lastmod> till datumet för den senaste innehållsändringen
  i samma PR som ändrar index.html (inte för ändringar som bara rör CLAUDE.md).
- CNAME innehåller `martincarlsson.se` och skapades av GitHub när domänen kopplades.
  Ta inte bort den, då slutar domänen fungera.
- Hostas på GitHub Pages från branchen main, mappen / (root). Enforce HTTPS är på.
  DNS ligger hos one.com: fyra A-poster för @ till GitHubs IP-adresser
  (185.199.108–111.153) och CNAME för www till martinizi81.github.io.
- Fonter från Google Fonts (Bricolage Grotesque, Source Sans 3, IBM Plex Mono).
- Design (sedan 2026-09-26): stor typografi i hjälten med "Carlsson" som kontur,
  porträttet i bågform med flytande skylt, rullande textremsa (ticker), "Fel Martin?"-
  ruta, de tre rollerna som bento-kort, quiz, kontaktlänkar som chips. Mjuka
  färgfläckar i bakgrunden animeras långsamt. Sektioner tonas in vid skroll via
  IntersectionObserver; utan JavaScript visas allt direkt.
- Sidan har ljust och mörkt tema via CSS-variabler i :root. Behåll båda.
- All rörelse stängs av vid prefers-reduced-motion. Behåll det.
- Quizet "Vilken Martin Carlsson letar du efter?": fyra frågor, svar i slumpad ordning,
  tangenter A–D, resultat via aria-live. Ingen data sparas eller skickas. Inga påståenden
  om de andra Martin Carlsson utöver yrke (läkare, hockeyspelare, Sweden Rock-redaktör).
- E-post och telefon (sedan 2026-11-04) ligger krypterade i data-x på li#mail och
  li#phone under "Hitta mig". Klick på "Klicka för att visa ..." öppnar en kontrollfråga
  ("vilken kommun bor Martin i?"). Svaret normaliseras (gemener, "kommun" och tecken
  bort, "tierps" blir "tierp") och nyckeln är SHA-256 av
  "martincarlsson.se|<mail|phone>|<svar>"; värdet är XOR med nyckeln, base64. Rätt svar
  ("tierp") låser upp båda. "Gävle" ger ett skämtsvar. Ny adress eller nytt nummer:
  räkna fram ny data-x med samma formel (Python hashlib räcker). Kopiera-knapp med
  kvittens; markeringsförsök ger en knuff mot knappen; Ctrl+C kopierar ändå rätt.
  Lägg aldrig adressen eller numret i klartext (inte heller baklänges) i HTML,
  CLAUDE.md eller schema.org. Medvetet ingen riktig captcha: sajten har ingen server,
  och reCAPTCHA skulle kräva kakruta.
- "I media" (#media, sedan 2026-11-01, mellan rollerna och Mitt Tierp, rubrik
  "Martin Carlsson i media." med namnet för Googles skull): artiklar om
  Martin. Samma kortformat som Läsvärt, men citatet är Martins egna ord ur artikeln
  (ordagrant), inte en kommentar. Första: Gefle Dagblad 2025-12-25 "Så ska
  barndomsvännerna få fler att svara i telefon" (Angelica Ränttilä; LF Gävleborg och
  Truecallers företagstjänst). Varje artikel läggs även i schema.org som subjectOf
  (NewsArticle). Artikeln kallar honom "affärsansvarig för trygghetstjänster"; sajten
  behåller titeln Chef Trygghetstjänster.
  Annonsartiklar (Ljusnan, under /brandstudio/, rubrik "ANNONS:") får vara med men
  märks "Annons" i källraden, beskrivs som annonsartikel och läggs i schema.org som
  AdvertiserContentArticle, aldrig som NewsArticle. Två finns sedan 2026-11-01:
  Ljusnan 2026-07-20 och 2026-09-21 om Alf. Ordning: nyast först.
  Sveriges Radio P4 Gävleborg 2026-11-03 "Experten: Då gäller hemförsäkringen vid
  hackerattack" (radioinslag, 1:28 min; foto Tomas Forsman). Saknar direktcitat i
  texten, så kortet har inget citat (klassen read-card solo). Datumet 3 november är
  bekräftat av Martin (gissningen 2 nov från "På måndagen" var fel). sverigesradio.se svarar 403 mot
  molnmiljön, så be Martin om text eller skärmdump för SR-artiklar.
- "Mitt Tierp" (sedan 2026-10-02): tre ställen Martin själv valt ur en lista från
  Upplev Norduppland: Leufstabruk Bryggeri, Tierp Arena, Central Hotellet Tierp
  (centralhotellettierp.se; sajten svarar 403 på curl/robotar men 200 med vanlig
  webbläsar-User-Agent, så testa med -A "Mozilla/5.0 ..."). Plus "Lokala nyheter" med vanliga
  länkar till Nya Tierpsposten och tierp.se. Lägg aldrig till ställen Martin inte
  själv valt, och skriv bara fakta om dem, inte påhittade omdömen.
- Läsvärt har egen sida sedan 2026-11-01: lasvart/index.html (alla artiklar, nyast
  först) och lasvart/rss.xml (RSS 2.0). Startsidans #lasvart visar bara den senaste
  artikeln plus länk till /lasvart/ och RSS. Ny artikel = uppdatera tre ställen:
  kortet på startsidan (byt till den nya), kortet överst i lasvart/index.html och ett
  nytt <item> överst i rss.xml; samt <lastmod> för båda sidorna i sitemap.xml.
  lasvart/index.html har en egen kopia av CSS:en (ingen byggprocess), så designändringar
  i read-card behöver göras på båda ställena.
- "Läsvärt just nu" (#lasvart, mellan Mitt Tierp och quizet): källa och datum,
  rubrik med länk, en neutral faktarad om artikeln, och Martins kommentar som citat.
  Första artikeln: EFN 2026-09-30 "AI-boomens 100 miljarder fastnar i elnätet"
  (Vantages planerade AI-datacenter vid Mehedeby). Artikeln ligger delvis bakom
  betalvägg; författaren anges inte eftersom EFN:s metadata är motsägelsefull.
  Andra artikeln (överst, nyast först): UNT 2026-10-20, ledarkrönika av Johan Rudström,
  "Tierpslistan förde sina väljare bakom ljuset". Faktaraden anger att det är en
  ledarkrönika och återger skribentens påstående som hans, inte som fakta. Kommentaren
  är Martins eget ord: "Läsvärt."
  Tredje och fjärde artikeln (2026-10-30, mellan UNT och EFN): TierpsNytt 2026-10-12
  "Tierp planerar tillägg om energiproduktion i översiktsplan" och SiliconANGLE
  2026-10-07 "Customer service shifts toward agentic AI" (engelska; rubriken behålls,
  Martins svenska mening står i faktaraden). Kommentarerna till dessa två är förslag
  från Claude som Martin själv valt bland, inte hans egna formuleringar.
  Ordning: nyast först.
- "Tips" (tips/index.html, sedan 2026-11-17): prylar Martin själv köpt och köper igen,
  med reklamlänkar till amazon.se (Amazons partnerprogram, spårnings-ID martinizi-21).
  Länkformat: https://www.amazon.se/dp/<ASIN>?tag=martinizi-21 med
  rel="sponsored nofollow noopener". Varje kort märks "Reklamlänk", och överst står
  Amazons upplysningstext ("Som Amazon-associate tjänar jag pengar på kvalificerande
  köp"). Inga priser och inga produktbilder (Amazons regler). Citaten är Martins egna
  ord, ordagrant; faktaraden är neutral och hämtad från produktsidan. Sidan har
  noindex och finns inte i sitemap.xml. Sedan 2026-12-27 länkas den från startsidans
  sidfot ("Tips"), på Martins begäran; inga andra länkar dit från startsidan. Lägg bara till produkter Martin själv skickar. Martin har sagt att
  LF är ok med detta (2026-11-17). Egen kopia av CSS:en, som lasvart/.
  Överst (sedan 2026-11-29): Martins egen bok "Lust and Desire" (erotisk novell,
  "tantsnusk" med hans ord; engelska, pocket, 25 sidor, utgiven 2023-10-07, Amazons
  kategori Erotica; författarnamn Martin Carlsson; finns bara på Amazon,
  ASIN B0CKW3PXCN; uppgifterna bekräftade via Martins skärmdump av boksidan). Den ligger medvetet bara på /tips/ (noindex), nämns inte på startsidan
  och inte i schema.org, så att titeln inte kopplas till hans namn i Google. Ändra
  inte det utan att Martin uttryckligen ber om det.
  Omslaget (tips/lust-and-desire.jpg, 640x800, utan EXIF) är högra halvan av Martins
  egen omslagsfil (fram- och baksida i en bild). Enda bilden på /tips/; övriga kort
  får bara bilder om Martin skickar egna foton.
- Sidtitel och og:title (sedan 2026-11-01): "Martin Carlsson, Tierp – LF Gävleborg
  och Supportifier" (Martins val av förkortning), så att Google-resultatet skiljer
  honom från andra Martin Carlsson. Ordet "Länsförsäkringar" finns kvar i
  meta-beskrivningen. Tidigare bara "Martin Carlsson".
- Språk: svenska. lang="sv" på html-elementet.

## Arbetssätt (viktigt)
- Gör de ändringar Martin ber om, i den omfattning han ber om dem. Jobba på en egen
  gren och skapa en pull request, så att varje ändring syns och kan backas. Pusha
  aldrig direkt till main. Mergea själv när ändringen är klar och kontrollerad
  (sedan 2026-11-01: Martin vill inte behöva skriva "mergea"). Kolla efteråt att
  sajten är uppdaterad och berätta vad som gått live.
- Förklara vad du ändrat i vanlig svenska, inte i kodtermer.
- Uppfinn inga fakta om Martin. Om något saknas (datum, titlar, resultat): fråga.
- Rör inte schema.org-blocket (<script type="application/ld+json">) utan att säga
  till; det är det som talar om för Google vem sidan handlar om. Uppdatera det när
  länkar eller titlar ändras i synligt innehåll (sameAs ska spegla länkarna under
  "Hitta mig", utom e-post).
- Visa förhandsbilder innan Martin godkänner. Skärmdumpar kan tas med den
  förinstallerade Chromium (/opt/pw-browsers/chromium-*/chrome-linux/chrome,
  --headless=new --screenshot). Chromium vägrar fönster smalare än 500 px, så
  mobilvy testas genom att ladda sidan i en 390 px bred iframe. Google Fonts laddas
  inte i sandlådan, så skärmdumpar visar ersättningstypsnitt. Använd
  --force-prefers-reduced-motion så att intoningar inte fångas halvvägs.
- Bilder till sajten hämtas enklast via Google Drive med "Alla som har länken" och
  curl mot https://drive.google.com/uc?export=download&id=... (bilder som klistras
  in i chatten sparas inte som filer). Ta bort EXIF-data när bilder sparas om.

## Klart sedan lanseringen (2026-09-27)
- Google Search Console: domänegendomen martincarlsson.se verifierad (TXT hos one.com),
  sitemap.xml inskickad och läst av Google samma dag ("Lyckades", 1 sida). En gammal
  egendom http://www.martincarlsson.se (från 2012) ligger kvar och kan tas bort; den
  visar att domänen har historik hos Google sedan 2012.
- Bing Webmaster Tools: importerad från Search Console. Sidan indexerad, inga SEO-fel,
  Bing läser både JSON-LD och OpenGraph.
- Inlänkar: martincarlsson.se är inlagd på LinkedIn, Facebook och Instagram.
- LinkedIn-inlägg om sajten publicerat 2026-09-27:
  https://www.linkedin.com/feed/update/urn:li:activity:7509898090208927744/
- GitHub: kontot mc1successifier (det Claude jobbar som) har skrivrättighet på repot.

## Öppna punkter
- Avstämning 2026-10-11 (påminnelse satt i Claude): syns sajten på "Martin Carlsson
  Tierp" och "Martin Carlsson Länsförsäkringar" i Google och Bing?
- "Läsvärt": startar som rutan "Läsvärt just nu" på startsidan (sedan 2026-10-02) med
  en artikel och Martins egen kommentar. Flyttad till egen sida /lasvart/ med RSS
  2026-11-01 (fyra artiklar). Kommentarerna ska vara
  Martins egna ord (lätt putsade), aldrig skrivna åt honom, särskilt i politiska frågor.
  Automatiskt nyhetsflöde från andra sajter är medvetet bortvalt (okontrollerade
  rubriker bredvid Martins namn, kräver byggprocess, ger inget på Google).
- Framtida idéer, ej beslutade: länka Rickard Collander, en kort "Skrivet"-sektion
  med länkar till inlägg, egen e-postadress på domänen (martin@martincarlsson.se)
  i stället för Gmail.
