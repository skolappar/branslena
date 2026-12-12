# Bränslena – fossila och förnybara bränslen, kemi åk 4–6

Fossila och förnybara bränslen, förbränning och klimatet. 15 frågor i tre nivåer med förinspelad röst, kemi åk 4–6.

![Bränslena – fossila och förnybara bränslen, kemi åk 4–6](public/kort.png)

**Spela:** https://branslena.skolappar.org · **På Skolappar:** [skolappar.org/app/branslena](https://www.skolappar.org/app/branslena) · öppen källkod (MIT)

## Om appen

Bränslena tränar fossila och förnybara bränslen och deras påverkan på klimatet i kemi åk 4–6. Varje fråga visar en scen som ritas i koden: fyra bränslen som ikoner (kol, olja, ved och biogas), en låga där syre går in och koldioxid och vatten kommer ut, och jorden med ett lager av koldioxid och ett träd som tar upp gasen. Frågan skrivs och läses upp med förinspelad röst, och eleven trycker på ett av tre stora svarskort. Korten blandas varje gång.

Rätt svar ger en stjärna och en förklaring som skrivs och läses upp. Fel svar kostar ingen stjärna: första felet ger en ledtråd, och efter två försök pulserar rätt kort.

Nivå 1 handlar om vad ett bränsle är och skillnaden mellan fossila bränslen (kol, olja, naturgas) och förnybara (ved, biogas, etanol). Nivå 2 handlar om förbränning: att det behövs syre, att det bildas koldioxid och vatten, och vad bensin och diesel används till. Nivå 3 handlar om klimatet: varför koldioxid från fossila bränslen ökar växthuseffekten, varför förnybara bränslen inte tar slut, och vad träd och skog betyder för koldioxiden.

15 frågor, 15 stjärnor, cirka fem minuter. Alla meningar finns både skrivna och som mp3, så appen fungerar med ljudet avstängt. Inga konton, ingen reklam, inga länkar ut, inga uppgifter om barn.

Lgr22, kemi åk 4–6: ”Fossila och förnybara bränslen och deras påverkan på klimatet.” (KE.4-6.1.6)

## Läroplanen

Bränslena följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Fossila och förnybara bränslen och deras påverkan på klimatet. (KE.4-6.1.6)

## Om Skolappar

Bränslena är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Bränslena körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
