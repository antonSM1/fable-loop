# Stand der Idee & Mini-Businessplan

Stand: 14.11.2026 (Original als Claude-Doc „KI-Microdrama: Stand der Idee & Mini-Businessplan“), übernommen am 29.11.2026.

## Die Idee in 3 Sätzen

Wir bauen eine B2C-App für KI-produzierte Microdramas: vertikale Kurzserien mit 60–80 Sekunden pro Folge, auf Deutsch und Englisch, mit europäischen Geschichten und Settings. Die ersten 2–3 Folgen sind gratis, danach zahlen Nutzer pro Folge mit Tokens; Marken zahlen zusätzlich für Product Placement in Serien. Nutzer finden uns über Teaser auf TikTok/Reels, die eigentliche Serie läuft nur in unserer App.

**Was wir nicht machen:** B2B-Auftragsproduktion für Marken, Kinderserien (vorerst), nutzergenerierte Serien (vorerst).

## Produkt

Das Produkt ist ein Feed, in dem jeder Beitrag eine Mini-Serie ist.

| Baustein | Stand |
|---|---|
| Feed-UX | Vertikal scrollen = neue Serie, seitlich wischen = nächste Folge |
| Format | 60–80 s pro Folge; Start mit 10–15 Folgen, bei Erfolg automatisch weitere Staffeln |
| Inhalte | Universelle Tropes (Rache, verbotene Liebe, Milliardär) in europäischem Setting; gemeinfreie Stoffe erlaubt, geschützte nur mit Lizenz |
| Sprachen | Deutsch und Englisch ab Tag 1, per KI-Stimmen/Dubbing |
| Produktion | Voll KI: Skript (LLM), Video (z. B. Seedance, Kling, Veo), Stimmen (ElevenLabs), Schnitt (CapCut) |
| Plattform | Start als Web-App (PWA), native App erst bei Traktion |
| Später | Nutzer erstellen eigene Serien und verdienen mit; separate Kids-App mit Altersfreigabe |

## Markt & Wettbewerb

Der Markt ist groß und wächst; Europa und DACH sind von den großen Playern kaum erschlossen.

**Fakten (mit Quelle)**
- Weltweit ca. 11 Mrd. $ Microdrama-Umsatz 2025, davon 83 % China ([Omdia via RevenueCat](https://www.revenuecat.com/blog/growth/short-drama-mobile-acquisition-monetization)).
- Außerhalb Chinas ca. 3,6 Mrd. $ 2026, Wachstum 21 % pro Jahr bis 2031; USA ca. 1,5 Mrd. $ ([MPA via TechTimes](https://www.techtimes.com/articles/323399/20260806/reelshort-hits-1-billion-microdrama-revenue-first-profit-driven-app-store-bypass.htm)).
- Deutschland: keine harten Zahlen; grob 1 Mio. Deutsche haben das Format probiert, etwa die Hälfte der App-Nutzer zahlt ([OMR](https://omr.com/de/daily/micro-drama-teil-1)).
- Europa ist früh: selbst in Spanien haben erst 7 % der Internetnutzer ein Mini-Drama gesehen ([VideoWeek/Ampere](https://videoweek.com/2026/02/04/therell-definitely-be-a-backlash-microdramas-come-to-europe-as-studios-bet-on-short-form-video/)).
- USA = 49 % des Umsatzes außerhalb Chinas ([Sensor Tower](https://sensortower.com/blog/state-of-short-drama-apps-2025)); ReelShort macht ca. 59 % seines Umsatzes in Nordamerika ([TechTimes/MPA](https://www.techtimes.com/articles/323399/20260806/reelshort-hits-1-billion-microdrama-revenue-first-profit-driven-app-store-bypass.htm)).

| Wettbewerber | Was sie sind | Relevanz für uns |
|---|---|---|
| ReelShort, DramaBox, DramaWave, ShortMax, GoodShort | Chinesische Marktführer, ReelShort ca. 1 Mrd. $ Umsatz 2026 | Stark in USA, laut [OMR](https://omr.com/de/daily/micro-drama-teil-2) wenig Interesse an DE |
| Pinedrama (TikTok) | Kostenlose Microdrama-App, Start Anfang 2026 ([OMR](https://omr.com/de/daily/micro-drama-teil-2)) | Gefährlichster Gegner: gratis plus TikTok-Reichweite |
| My Drama (Holywater) | Europäischer Player, DE unter Top-5-Märkten ([VideoWeek](https://videoweek.com/2026/02/04/therell-definitely-be-a-backlash-microdramas-come-to-europe-as-studios-bet-on-short-form-video/)) | Direkter Konkurrent in Europa |
| Snäxx/Black Forest Studios, Eilin, Candyjar, Badaboom, Constantin Creators, Red Pony, Banijay | Deutsche Studios/Apps, gerade im Aufbau ([OMR](https://omr.com/de/daily/micro-drama-teil-1)) | Lokale Welle, Wettlauf um DACH |

**Unser Unterschied (Annahme):** europäische Geschichten zweisprachig, Feed-UX mit Seitwärts-Swipe, sehr niedrige Produktionskosten per KI. Ob die Feed-UX wirklich neu ist, ist noch zu prüfen.

## Geschäftsmodell & Unit Economics

Das Modell trägt nur, wenn ein neuer Nutzer weniger kostet, als er über mehrere Serien einbringt. Zielgröße: unter ca. 0,40 € pro Nutzer (Annahme, Rechnung unten).

**Erlösquellen**
1. Tokens pro Folge, z. B. 0,30–0,50 € (ReelShort: 0,30–0,50 $, [TechTimes](https://www.techtimes.com/articles/323399/20260806/reelshort-hits-1-billion-microdrama-revenue-first-profit-driven-app-store-bypass.htm)).
2. Product Placement: Marken zahlen für Auftritte in Serien, erst ab nennenswerter Reichweite.
3. Später optional: Abo, Werbung für Nicht-Zahler.

**Benchmarks (Fakten)**
- 5,5 % der Installs zahlen innerhalb von 35 Tagen (andere Entertainment-Apps: 1,6 %); ein Zahler bringt im ersten Monat ca. 24 $; nach 6 Monaten sind nur 1,8 % noch aktiv ([RevenueCat](https://www.revenuecat.com/blog/growth/short-drama-mobile-acquisition-monetization)).
- ReelShort gibt ca. 55 % des Umsatzes für Marketing aus, 2025 ca. 12 Mio. $ Verlust, 2026 erstmals profitabel ([TechTimes/MPA](https://www.techtimes.com/articles/323399/20260806/reelshort-hits-1-billion-microdrama-revenue-first-profit-driven-app-store-bypass.htm)).
- 77 % der Zuschauer entdecken Serien über Paid Social, nur 5 % über Mundpropaganda (Holywater via [OMR](https://omr.com/de/daily/micro-drama-teil-2)).
- KI-Produktion in China: Preis pro Minute fiel von 800–1.000 auf ca. 200 Yuan (ca. 25 €) ([Caixin](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html)).

**Beispielrechnung (Annahmen)**

| Größe | Wert |
|---|---|
| Serie | 15 Folgen à 70 s, 3 gratis, 12 bezahlt à 0,40 € |
| Umsatz pro Zahler und Serie | ca. 2,40 € (kauft im Schnitt 6 Folgen) |
| Umsatz pro Zahler gesamt | ca. 7 € (schaut 3 Serien) |
| Zahlungsquote | 5,5 % der Nutzer |
| Umsatz pro neuem Nutzer | ca. 0,39 € |
| Produktionskosten pro Serie | ca. 500–1.500 € inkl. Ausschuss |
| Zahlungsgebühr | Web ca. 3 % statt bis zu 30 % im App Store |

**Folgerung:** Ein Nutzer darf maximal ca. 0,40 € kosten. Mit Paid Ads ist das schwer; organische Teaser-Reichweite ist deshalb Pflicht. Hebel sind längere Serien bei Hits, ein Katalog zum Weiterschauen und Product Placement.

**Wichtiger Einwand (Annahme):** Bei nur 5–10 Folgen und 3 gratis bleiben ca. 1–2 € pro Zahler und Serie. ReelShort-Serien haben 60–100 Folgen. Deshalb: Hits verlängern (Staffeln) und Katalog-Effekt (Serie zu Serie) aufbauen.

## Go-to-Market

TikTok und Reels sind der Trailer, unsere App ist das Kino. So wachsen auch die Marktführer: 77 % der Zuschauer entdecken Serien über Paid Social ([OMR](https://omr.com/de/daily/micro-drama-teil-2)).

1. Auf TikTok/Reels nur Folge 1 oder einen Teaser mit Cliffhanger posten, nie die ganze Serie.
2. Link führt direkt in unsere Web-App zu Folge 2.
3. Gleiche Serie parallel auf Deutsch (DACH) und Englisch (USA) testen, je ca. 75 €; Markt-Fokus danach anhand der Daten entscheiden („DACH first, global-ready“).
4. Marken erst ansprechen, wenn eine Serie mindestens ca. 100.000 Views schafft (Annahme).

**Warum nicht USA + Europa gleichzeitig voll launchen:** Die USA sind das Heimspiel der Großen (Budget-Wettlauf gegen 55 % Marketingquote), englischer Content ist dort kein USP, und Europa ist kein einzelner Markt. Aber: Investoren wollen eine globale Story, deshalb US-Test von Anfang an mitlaufen lassen.

**Sprache:** Jede Serie zweisprachig ab Tag 1. Die Sprache ist nicht der USP, sondern **europäische Geschichten und Settings** (Berlin, Mallorca, Alpen, Adelsfamilien, Fußballwelt), die in DE vertraut und in den USA exotisch wirken (Annahme). Schlechtes KI-Dubbing war ein Kritikpunkt bei „Aminho“ ([OMR](https://omr.com/de/daily/micro-drama-teil-2)), Stimmqualität ist also kein Nebenthema.

## Größte Risiken

Das größte Risiko ist Reichweite, nicht Produktion.

| Risiko | Warum | Gegenmaßnahme |
|---|---|---|
| Nutzerakquise zu teuer | Markt wird über Marketing gewonnen; ReelShort: 55 % Marketingquote | Organische Teaser, Web statt App Store, Kosten pro Zahler messen |
| KI-Akzeptanz in DE | KI-Serien „Aminho“ (Skechers) und „Zimmermädchen“ floppten ([OMR](https://omr.com/de/daily/micro-drama-teil-2)) | Gute Stimmen, Hybrid-Variante testen, Kommentare auswerten |
| KI ist kein Burggraben | In China fiel die Vergütung pro View um 80–90 %, nur 1,3 % der KI-Dramen erreichen Break-even ([Yage](https://yage.ai/share/ai-micro-drama-cost-revisited-en-20261013.html)) | Vorsprung über Stories, UX und Daten statt über Kosten |
| Konkurrenz zieht nach | Pinedrama ist gratis; Große können lokalisieren | Schnell starten, europäische Nische besetzen |
| Kurze Haltedauer | Nur 1,8 % nach 6 Monaten aktiv | Laufender Nachschub, Staffeln für Hits |
| Recht | KI-Kennzeichnung (EU AI Act Art. 50, ab Aug. 2026, zu prüfen), Kennzeichnung von Product Placement (Medienstaatsvertrag, zu prüfen), Urheber- und Persönlichkeitsrechte | Nur gemeinfreie oder eigene Stoffe, keine echten Gesichter/Stimmen ohne Einwilligung |

## Roadmap

| Phase | Inhalt | Weiter, wenn |
|---|---|---|
| 1. Test (2–4 Wochen) | 2 Serien à 10–15 Folgen, DE + EN, Teaser auf TikTok/Reels, Web-Paywall, ca. 150 € Teaser-Budget | Kill-Kriterien nicht gerissen (siehe [validierungsplan.md](validierungsplan.md)) |
| 2. MVP (2–3 Monate) | 10+ Serien, Staffel-Pipeline, erste Markenkooperation | Kosten pro Zahler kleiner als Umsatz pro Zahler |
| 3. Skalierung | Native App, Investoren-Pitch, Fokusmarkt nach Daten, später Creator-Serien und Kids-App | Klare Traktion |

## Exit vs. Langfrist

- **Exit:** braucht ein US-Signal und VC. Mögliche Käufer: Holywater, ReelShort, RTL/P7 (Annahme).
- **Langfrist:** erst eine profitable Nische, dann expandieren. So hat es auch Holywater von Osteuropa aus gemacht (Interpretation).

**Bewertung aktuell:** ca. 2,9 von 5, wenn organische Reichweite trägt; ca. 2,35, wenn wir Ads kaufen müssen. Details in [bewertung.md](bewertung.md).
