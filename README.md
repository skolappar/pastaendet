# Påståendet – vem säger det, och vad visar siffrorna?

Granska påståenden om hälsa och miljö: vem säger det, vad visar siffrorna och vad får man säga? Kemi åk 7–9.

![Påståendet – vem säger det, och vad visar siffrorna?](public/kort.png)

**Spela:** https://pastaendet.skolappar.org · **På Skolappar:** [skolappar.org/app/pastaendet](https://www.skolappar.org/app/pastaendet) · öppen källkod (MIT)

## Om appen

Ett påstående om hälsa eller miljö står på kortet – men vem säger det, och vad visar siffrorna?

Spelet har tre nivåer med fem kort var:
1. Vem säger det? Reklam från säljaren, ett rykte, en klasskamrats känsla eller en rapport i en vetenskaplig tidskrift. Barnet avgör vem som talar och vad den personen vill.
2. Vad visar siffrorna? Kortet visar en undersökning med tal: 53 mot 47 procent av 30 personer, fyra procent lägre utsläpp och tre kronor dyrare tallrik, 0,3 mg/kg mot ett gränsvärde på 0,2.
3. Vad får man säga? Barnet väljer den slutsats som undersökningen faktiskt bär – och ser varför "bevisar" och "kan tyda på" inte är samma sak.

Rätt svar första gången ger en stjärna, max 15 per runda. Fel svar kostar ingen stjärna: första felet ger en uppmaning att läsa en gång till, andra felet pulserar det rätta kortet. Alla påståenden och förklaringar läses upp med inspelad röst, och varje kort visar sin källa.

Tränar källkritik i kemi: skillnaden mellan belägg och åsikt, varför små skillnader i små grupper kan bero på slumpen, och varför en granskare med ekonomiskt intresse behöver en oberoende undersökning.

## Läroplanen

Påståendet följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Några kemiska processer i mark, luft och vatten samt deras koppling till frågor om miljö och hälsa, till exempel växthuseffekten, vattenrening och spridning av miljögifter. (KE.7-9.1.4)
- **Kemi, åk 7–9 – Systematiska undersökningar och granskning av information:** Informationssökning, kritisk granskning och användning av information som rör kemi. Argumentation och ställningstaganden i aktuella frågor som rör miljö och hälsa. (KE.7-9.2.3)

## Om Skolappar

Påståendet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Påståendet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
