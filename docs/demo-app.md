# Demo-App & Prototyp

> **Stand 29.11.2026:** Es gibt einen **klickbaren Design-Prototyp**, aber **noch keine echte Demo-App**. Dieses Dokument beschreibt das Konzept.

## 1. Klickbarer Prototyp (16.11.2026)

Ein Design-Mockup des Feeds (390×844, Handy-Format).

**Zum Durchklicken:** [`../prototyp/index.html`](../prototyp/index.html) herunterladen und im Browser öffnen (Doppelklick). Eigenständige Datei ohne Build und ohne externe Abhängigkeiten, funktioniert am Laptop (Maus, Mausrad, Pfeiltasten) und am Handy (Wischen). Online-Version (privat, nur nach Freigabe über „Teilen“ sichtbar): https://claude.ai/artifact/9y4X7gGRfSRGQQHuwd28Vn

Der Original-Quelltext aus dem Claude-Design-Canvas liegt zusätzlich in [`../prototyp/feed-prototyp.dc.html`](../prototyp/feed-prototyp.dc.html) (läuft nicht eigenständig, nur Referenz).

**Bedienung:**
- **Hoch/runter wischen oder scrollen:** nächste/vorherige Serie.
- **Seitlich wischen** oder Pfeile: nächste Folge.
- **Folge 1–3 gratis**, ab Folge 4 Paywall. Start mit 10 Willkommens-Tokens, danach Token-Shop (Demo, keine echte Zahlung).
- **DE/EN** oben rechts umschaltbar.
- Serie 3 („Zweite Halbzeit“) zeigt eine **Marken-Platzierung**.

**Serien im Prototyp:** Das Erbe von Falkenau (Familiendrama · Alpen), Mallorca Nights (Rache · Mallorca), Zweite Halbzeit (Liebe · Fußball).

**Annahmen im Prototyp:** 5 Tokens pro Folge, 50 Tokens = 2,99 € (Beispielpreise). Videos sind Platzhalter für KI-Szenen. Serien und Marke sind erfunden.

**Bewusste Abweichung:** Die nächste Folge kommt per Wischen *nach links*, also von rechts herein, wie bei Instagram Stories. Antons ursprüngliche Idee war „nach rechts wischen“. Das widerspräche dem gelernten Verhalten, lässt sich aber umdrehen. **Offen.**

**Nächste Schritte mit dem Prototyp:** mit Justus und 3–5 Testpersonen durchklicken. Leitfragen: Verstehen sie das Prinzip ohne Erklärung? Wird die Paywall nach Folge 3 als fair empfunden?

## 2. Feed-UX-Konzept

- Wie Instagram durch einen Feed scrollen, jeder Beitrag ist eine Mini-Serie.
- Seitlich wischen = Folge 2, 3, 4 usw.
- Später: Nutzer erstellen eigene Serien und verdienen mit (Phase 3, nicht MVP).
- Später: Kinderserien nur als separate Kids-App mit Altersfreigabe.

**Zu prüfen:** Ob ReelShort, DramaBox oder Pinedrama bereits Entdeckungs-Feeds mit Clips haben (Annahme: wahrscheinlich ja). Wenn die Feed-UX nicht neu ist, bleibt als Unterschied nur der europäische Content.

## 3. Konzept echte Demo-App (noch nicht gebaut)

**Empfehlung:** Ja zur Demo-App, aber als **schlanke Web-App (PWA)** und **erst nach dem Content-Test**.

**Devil's Advocate:**
- Eine Demo zeigt, *wie* es funktioniert, nicht ob es jemand *will*. Freunde finden jede Demo gut.
- Das eigentliche Produkt ist der **Content**, nicht die App.

**Umfang:**
- Feed mit Seitwärts-Swipe wie im Prototyp
- echte Videos (die produzierten Folgen)
- Token-Guthaben
- Zahlung über **Stripe** (z. B. Zahlungslink, 0,49 € pro Folge)
- DE/EN-Umschaltung
- Deep-Link von TikTok-Teaser direkt zu Folge 2

**Warum Web statt nativer App:** in Tagen statt Monaten gebaut, ca. 3 % Zahlungsgebühr statt bis zu 30 % App-Store-Gebühr. Native App erst bei Traktion.

**Voraussetzungen:**
- fertige Folgen
- Stripe-Konto
- dieses GitHub-Repo plus Hosting (z. B. Vercel, kostenlos)

**Achtung:** API-Keys und Stripe-Schlüssel **niemals** ins Repo committen, sondern als Umgebungsvariablen beim Hoster hinterlegen.
