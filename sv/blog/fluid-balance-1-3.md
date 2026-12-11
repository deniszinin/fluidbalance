# Blåsdagbok: Fluid Balance 1.3 finns i App Store
Source: https://fluidbalanceapp.com/sv/blog/fluid-balance-1-3/
Published: 2026-12-09 · Appnyhet · Av Denis Zinin, utvecklare av Blåsdagbok: Fluid Balance.

Version 1.3 finns i App Store. Den har med sig tre saker du bett om i mejl och recensioner: att markera en trängning eller ett läckage som kom utan att du gick på toaletten, att räkna natten efter din egen sömn i stället för efter fasta klockslag, och att importera en CSV tillbaka till dagboken. Och sex nya språk.

## Trängningar och läckage, skilda från miktioner

Hittills gick en trängning eller ett läckage bara att registrera tillsammans med en miktion: trängningen som en gradering på en miktionsregistrering, läckaget i dess anteckning. Höll du emot en trängning eller läckte utan att sedan gå på toaletten fanns det ingenstans att markera det. Nu finns det: en egen markering, utan miktion.

Vid överaktiv blåsa eller läckage spelar det som händer mellan miktionerna också roll för vården: en plötslig trängning du lyckades hålla emot, eller ett läckage när du hostade, skrattade eller reste dig. En dagbok vid [överaktiv blåsa och läckage](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) antecknar båda.

Slå på det i inställningarna: **Trängningar och läckage utan miktion**. Därefter får rutan som öppnas med + Urin en rad under mängderna, **Utan miktion**, med **Trängning** och **Läckage**. Det är fortfarande två tryck: + Urin, sedan ”Trängning” eller ”Läckage”. Markeringen sparas direkt, med ”Ångra”, precis som en mängd.


I dagboken får den en egen rad med en tom cirkel och utan mängd. Tryck på den för att ändra klockslaget, lägga till en anteckning (”hostade”, ”på väg hem”), växla mellan ”Trängning” och ”Läckage” eller radera den.

**Dina siffror förblir desamma.** En trängning eller ett läckage är ingen miktion, så de räknas inte in i DRYCK / URIN / BALANS, i miktioner per dygn, i nattliga miktioner eller i intervallet mellan miktioner. Ett dygn med enbart sådana markeringar räknas inte som en dag med registreringar: annars skulle medelvärdet för miktioner per dygn krypa nedåt, och en tom ruta i statistiken skulle sluta betyda ”ingen dagbok den dagen”.

**Var de dyker upp.** I PDF-rapporten ger ett avsnitt ”Utan miktion” på första sidan medelvärdet per dygn och summan, och varje markering står vid sitt klockslag i listan över alla registreringar. I CSV-filen är de egna rader med typen `urge` eller `leak`; kolumnerna har inte ändrats, så ett kalkylblad byggt på den gamla exporten fortsätter fungera.

Ett läckage på väg till toaletten hör fortfarande till den miktionen: gradera den **4, Hann inte** med [trängningsstyrkan från 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). ”Läckage” är till för läckage som ingen miktion följer efter.

Avstängt från början. Tills du slår på det ändras ingenting.

## Natten efter dina sovtider

Nu kan du tala om för appen när din natt börjar och slutar, och den räknar nattliga miktioner efter din sömn i stället för efter samma klockslag för alla.

**Varför det spelar roll.** International Continence Society definierar natten utifrån sömnen, inte klockan: den är en persons huvudsakliga sömnperiod, från insomnandet till den tid man tänker stiga upp.[1] Hittills räknade appen 22:00 till 07:00 som natt för alla. Sover du från midnatt till åtta eller lägger dig klockan nio hamnade en del av dina [nattliga miktioner](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) på dagen och en del dagmiktioner på natten. En recensent i App Store bad om den här inställningen, och nu finns den.

**Så ställer du in den.** I inställningarna finns raden **Sömn**: när du brukar gå och lägga dig, från 18:00 till 02:00, och när du stiger upp, från 04:00 till 12:00, i hela timmar. Tills du ändrar den förblir natten 22:00–07:00, som förut.


Fönstret är en räkneregel, så det gäller även tidigare dagar: ändra det, och nattliga miktioner räknas om efter det i hela din historik, i statistiken och i rapporten. Diagrammen i statistiken skuggar natten efter det; PDF-rapporten skriver ut det — ”Natt: urin mellan 23:00 och 07:00” — så att den som läser rapporten vet vilken natt som räknades; och kolumnen `is_night` i CSV-filen följer det.

## Importera en CSV

En CSV kan nu gå åt båda hållen: förutom att exportera den kan du läsa in den i dagboken igen med **Inställningar → Importera CSV**. Det gör en riktig säkerhetskopia möjlig, om du sparar en: exportera dagboken och hämta tillbaka den när du behöver, på samma iPhone eller en ny, även utan iCloud.

Du kan också försöka flytta över registreringar från en annan app. Har dess export klockslag, typ av registrering och mängd, ordna dem i ett kalkylblad i kolumnerna i vår CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` eller `output`) och `volume_ml` (i ml) — så läser importen in dem.


Innan något sparas ser du vad som finns i filen: hur många nya registreringar, trängningar och läckage, vilka dagar den täcker, hur många registreringar som redan finns i dagboken och hur många rader som inte gick att läsa. Ett tryck på ”Importera” sparar alltihop.

Att importera samma fil två gånger lägger inte till något: en registrering som redan finns i dagboken, med samma minut, typ och mängd, hoppas över. Importen är gratis, precis som exporten.

## Sex nya språk

Appen säger nu hej på sex språk till:

- 🇳🇱 **Hallo!** — nederländska
- 🇳🇴 **Hei!** — norska
- 🇩🇰 **Hej!** — danska
- 🇫🇮 **Moi!** — finska
- 🇵🇹 **Olá!** — portugisiska (Portugal)
- 🇹🇷 **Merhaba!** — turkiska


Det blir tjugo. App Store-sidan och PDF-rapporten finns också på vart och ett av dem; CSV förblir på engelska, så att en fil öppnas likadant överallt.

Dessutom i 1.3: en rad små rättelser.

## Vad som är sig likt

Integritetsetiketten i App Store är fortfarande ”Inga data samlas in”: inget konto, ingen server, ingen analys inne i appen, ingen tredjepartskod. Registreringarna bor på din enhet och, om du slår på det, i din egen privata iCloud-databas — [integritetspolicyn](https://fluidbalanceapp.com/privacy/) har detaljerna. Appen ställer fortfarande inga diagnoser, jämför inte dina registreringar med någon norm och påminner dig inte om att dricka; en trängning eller ett läckage är en markering du själv gjort, och vad den betyder är ett samtal med vården. Att registrera, Idag, statistiken, widgetarna, Apple Watch, iCloud samt CSV-export och CSV-import förblir gratis, och Pro är fortfarande ett engångsköp och ingen prenumeration.

## Krav

iPhone med iOS 18 eller senare, iPhone Duo inräknad. Apple Watch med watchOS 11 eller senare. På en iPad körs appen som en iPhone-app. App Store-kategori: Medicin.

Frågor eller önskemål: [hjälpen](https://fluidbalanceapp.com/support/) har svaren på de vanliga och adressen att skriva till.

## Källor

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
