# Fable Loop

> Interner Projektname (vorher Arbeitstitel „DramaWave-ähnlich“). Kein finaler Markenname, siehe [docs/naming.md](docs/naming.md).

**Gründer:** Anton und Justus · **Phase:** Ideenphase / Validierung · **Stand:** 29.11.2026

## Die Idee in 3 Sätzen

Wir bauen eine **B2C-App für KI-produzierte Microdramas**: vertikale Kurzserien mit 60–80 Sekunden pro Folge, auf **Deutsch und Englisch**, mit **europäischen Geschichten und Settings**. Die ersten 2–3 Folgen sind gratis, danach zahlen Nutzer **pro Folge mit Tokens**. Marken zahlen zusätzlich für **Product Placement** in Serien. Nutzer finden uns über **Teaser auf TikTok/Reels**, die eigentliche Serie läuft nur in unserer App („TikTok ist der Trailer, die App ist das Kino“).

**Was wir nicht machen:** B2B-Auftragsproduktion für Marken, Kinderserien (vorerst), nutzergenerierte Serien (vorerst).

## Aktueller Stand

| Thema | Stand |
|---|---|
| Fokus | B2C entschieden (Anton, 14.11.), B2B-Studio verworfen |
| Bewertung | ca. **2,9 / 5**, wenn organische Reichweite trägt; ca. **2,35**, wenn wir Ads kaufen müssen |
| Märkte | „DACH first, global-ready“: jede Serie DE + EN, DE/US-Split im Test |
| Prototyp | Klickbarer Entwurf in [prototyp/index.html](prototyp/index.html), **keine echte Demo-App** |
| Serien | 2 Pilotserien ausgewählt: **„Die Praktikantin“** und **„Mallorca Nights“**, je 10 Folgen geplant |
| Name | Intern „Fable Loop“, Marke vor Launch prüfen |
| Validierung | Noch nicht gestartet |

## Dokumente

| Datei | Inhalt |
|---|---|
| [docs/businessplan.md](docs/businessplan.md) | Stand der Idee & Mini-Businessplan: Produkt, Markt, Unit Economics, Go-to-Market, Risiken, Roadmap |
| [docs/bewertung.md](docs/bewertung.md) | Grobbewertung, Challenge mit Fakten, Devil's Advocate, Entscheidungsverlauf |
| [docs/validierungsplan.md](docs/validierungsplan.md) | Content-Test, Paywall-Test (Stripe), zweite Serie, Kill-Kriterien |
| [docs/finanzierung-5-10k.md](docs/finanzierung-5-10k.md) | Kleinfinanzierung 5–10k € ohne VC: Top 3, EXIST, Alumni-Programme (WHU/LSE/INSEAD), Next Steps |
| [docs/finanzierung-5-10k.xlsx](docs/finanzierung-5-10k.xlsx) | Excel für die Ideen-Liste: 27 Finanzierungsoptionen mit Betrag, Voraussetzungen, Dauer, Verwässerung, Fit, Fristen, Quellen (herunterladen, GitHub zeigt keine Vorschau) |
| [docs/serien.md](docs/serien.md) | Serienideen (6) und Folgenpläne der 2 Pilotserien |
| [docs/demo-app.md](docs/demo-app.md) | Prototyp, Feed-UX, Konzept für die echte Web-App |
| [docs/naming.md](docs/naming.md) | Namenssuche, geprüfte Namen, Ergebnis |
| [docs/offene-fragen.md](docs/offene-fragen.md) | Offene Entscheidungen und Fragen |
| [docs/quellen.md](docs/quellen.md) | Alle Quellen gesammelt |
| [prototyp/README.md](prototyp/README.md) | Anleitung zum Prototyp und Erklärung der Referenzdatei [feed-prototyp.dc.html](prototyp/feed-prototyp.dc.html) |
| [prototyp/index.html](prototyp/index.html) | **Klickbarer App-Entwurf**: herunterladen und im Browser öffnen, oder online: [Fable Loop Prototyp](https://claude.ai/artifact/9y4X7gGRfSRGQQHuwd28Vn) (privat, nur nach Freigabe sichtbar) |

**Konvention:** In allen Dokumenten sind **Fakten mit Quelle** verlinkt. Alles ohne Quelle oder mit „(Annahme)“ markiert ist unsere Einschätzung und muss der Test bestätigen.

## Next Steps

1. **Pilotserien final auswählen** (Vorschlag: „Die Praktikantin“ + „Mallorca Nights“) und Drehbuch Folge 1–3 schreiben.
2. **Figuren-Look festlegen**, damit KI-Gesichter über alle Folgen gleich bleiben.
3. **Kill-Kriterien schriftlich festlegen**, bevor der Test startet.
4. **Feed-Check** bei ReelShort, DramaBox und Pinedrama: Ist unsere Feed-UX wirklich neu?
5. **Content-Test** auf TikTok/Reels starten (ca. 150 €), danach Paywall-Test per Stripe.
6. **Web-App** (PWA) erst aufsetzen, wenn die Folgen da sind.

## Worauf achten

- Der Markt wird über **Marketing/Reichweite** gewonnen, nicht über Produktion. Immer **Kosten pro Zahler** messen, nicht Views.
- Freunde und Familie testen nur die Bedienung, nicht die Nachfrage.
- **Keine API-Keys, Stripe-Schlüssel oder Passwörter** in dieses Repo committen.
- KI-Kennzeichnung (EU AI Act), Product-Placement-Kennzeichnung und Persönlichkeitsrechte prüfen.
