# Blasentagebuch: Fluid Balance 1.3 ist im App Store
Source: https://fluidbalanceapp.com/de/blog/fluid-balance-1-3/
Published: 2026-12-09 · App-Update · Von Denis Zinin, Entwickler von Blasentagebuch: Fluid Balance.

Version 1.3 ist im App Store. Sie bringt drei Dinge, um die Sie in E-Mails und Bewertungen gebeten haben: einen Harndrang oder Urinverlust festhalten, auf den kein Gang zur Toilette folgte; die Nacht nach Ihrem eigenen Schlaf zählen statt nach festen Uhrzeiten; und eine CSV-Datei zurück ins Tagebuch importieren. Dazu sechs neue Sprachen.

## Harndrang und Urinverlust, getrennt vom Wasserlassen

Bisher ließ sich ein Harndrang oder Urinverlust nur zusammen mit einer Miktion erfassen: der Harndrang als Bewertung an einem Eintrag für die Ausscheidung, der Urinverlust in dessen Notiz. Wenn Sie einen Harndrang aushalten konnten oder Urin verloren haben und gar nicht zur Toilette gegangen sind, ließ sich das nirgends festhalten. Jetzt geht es: mit einer eigenen Markierung, ohne Wasserlassen.

Bei überaktiver Blase oder Urinverlust zählt für die Fachperson auch, was zwischen den Miktionen passiert: ein plötzlicher Harndrang, den Sie aushalten konnten, oder Urinverlust beim Husten, Lachen oder Aufstehen. Ein Tagebuch bei [überaktiver Blase und Urinverlust](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) hält beides fest.

Schalten Sie es in den Einstellungen ein: **Harndrang und Urinverlust ohne Wasserlassen**. Danach bekommt das Blatt „Ausscheidung“ unter den Mengenvorgaben eine Zeile **Ohne Wasserlassen** mit **Harndrang** und **Urin verloren**. Es bleibt bei zwei Tipps: „Ausscheidung“, dann „Harndrang“ oder „Urin verloren“. Die Markierung wird sofort gespeichert, mit „Widerrufen“, wie eine Mengenvorgabe.


Im Tagebuch hat sie eine eigene Zeile mit leerem Kreis und ohne Menge. Tippen Sie darauf, um die Uhrzeit zu ändern, eine Notiz hinzuzufügen („beim Husten“, „auf dem Heimweg“), zwischen „Harndrang“ und „Urin verloren“ zu wechseln oder sie zu löschen.

**Ihre Zahlen bleiben gleich.** Ein Harndrang oder Urinverlust ist keine Miktion, deshalb zählt er weder bei ZU / AUS / BILANZ noch bei den Miktionen pro Tag, den nächtlichen Miktionen oder dem Abstand zwischen Miktionen. Ein Tag, an dem nur solche Markierungen stehen, gilt nicht als Tag mit Einträgen: Sonst würde der Mittelwert der Miktionen pro Tag langsam sinken, und ein leeres Feld in der Statistik würde nicht mehr „an diesem Tag kein Tagebuch“ bedeuten.

**Wo sie auftauchen.** Im PDF-Bericht nennt ein Block „Ohne Wasserlassen“ auf der ersten Seite den Durchschnitt pro Tag und die Summe, und jede Markierung steht zu ihrer Uhrzeit in der Liste aller Einträge. Im CSV sind sie eigene Zeilen mit dem Typ `urge` oder `leak`; die Spalten sind gleich geblieben, eine Tabelle auf Basis des alten Exports funktioniert also weiter.

Urinverlust auf dem Weg zur Toilette gehört weiterhin zu diesem Gang: Bewerten Sie ihn mit **4, Nicht geschafft**, über die [Stärke des Harndrangs aus 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). „Urin verloren“ ist für Urinverlust, auf den kein Wasserlassen folgt.

Standardmäßig aus. Solange Sie es nicht einschalten, ändert sich nichts.

## Die Nacht nach Ihren Schlafzeiten

Sie können der App jetzt sagen, wann Ihre Nacht beginnt und endet, und sie zählt nächtliche Miktionen nach Ihrem Schlaf statt nach denselben Uhrzeiten für alle.

**Warum das wichtig ist.** Die International Continence Society bestimmt die Nacht über den Schlaf, nicht über die Uhr: Sie ist die Hauptschlafphase eines Menschen, vom Einschlafen bis zu der Zeit, zu der er aufstehen will.[1] Bisher zählte die App für alle 22:00 bis 07:00 als Nacht. Wenn Sie von Mitternacht bis acht schlafen oder um neun ins Bett gehen, landeten einige Ihrer [nächtlichen Miktionen](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) im Tag und einige Miktionen des Tages in der Nacht. Jemand hat in einer Bewertung im App Store um diese Einstellung gebeten, und jetzt ist sie da.

**So stellen Sie es ein.** In den Einstellungen gibt es eine Zeile **Schlaf**: wann Sie gewöhnlich zu Bett gehen, von 18:00 bis 02:00, und wann Sie aufstehen, von 04:00 bis 12:00, jeweils zur vollen Stunde. Solange Sie nichts ändern, bleibt die Nacht 22:00–07:00, wie bisher.


Das Fenster ist eine Zählregel und gilt deshalb auch für vergangene Tage: Ändern Sie es, werden die nächtlichen Miktionen für Ihren gesamten Verlauf danach neu gezählt, in der Statistik und im Bericht. Die Diagramme in der Statistik schattieren die Nacht danach; der PDF-Bericht druckt es — „Nacht: Ausscheidung zwischen 23:00 und 07:00“ —, damit jeder, der den Bericht liest, weiß, welche Nacht gezählt wurde; und die Spalte `is_night` im CSV folgt ihm ebenfalls.

## CSV importieren

Eine CSV-Datei geht jetzt in beide Richtungen: Sie können sie nicht nur exportieren, sondern über **Einstellungen → CSV importieren** auch zurück ins Tagebuch laden. Damit ist eine echte Sicherung möglich, wenn Sie eine führen: Exportieren Sie das Tagebuch und holen Sie es zurück, wann immer Sie es brauchen, auf dasselbe iPhone oder ein neues, auch ohne iCloud.

Sie können auch versuchen, Einträge aus einer anderen App zu übernehmen. Wenn deren Export Uhrzeit, Art des Eintrags und Menge enthält, ordnen Sie sie in einer Tabellenkalkulation den Spalten unseres CSV zu — `date` (2026-12-09), `time` (07:30), `type` (`intake` oder `output`) und `volume_ml` (in ml) —, und der Import liest sie ein.


Bevor etwas gespeichert wird, sehen Sie, was in der Datei steht: wie viele neue Einträge, wie oft Harndrang und Urinverlust, welche Tage sie abdeckt, wie viele Einträge schon im Tagebuch stehen und wie viele Zeilen nicht gelesen werden konnten. Ein Tipp auf „Importieren“ speichert alles.

Wenn Sie dieselbe Datei zweimal importieren, kommt nichts hinzu: Ein Eintrag, der schon im Tagebuch steht, mit derselben Minute, Art und Menge, wird übersprungen. Der Import ist kostenlos, wie der Export.

## Sechs neue Sprachen

Die App sagt jetzt in sechs weiteren Sprachen Hallo:

- 🇳🇱 **Hallo!** — Niederländisch
- 🇳🇴 **Hei!** — Norwegisch
- 🇩🇰 **Hej!** — Dänisch
- 🇫🇮 **Moi!** — Finnisch
- 🇵🇹 **Olá!** — Portugiesisch (Portugal)
- 🇹🇷 **Merhaba!** — Türkisch


Damit sind es zwanzig. Auch die App-Store-Seite und der PDF-Bericht gibt es in jeder davon; CSV bleibt englisch, damit sich eine Datei überall gleich öffnet.

Außerdem in 1.3: eine Reihe kleiner Korrekturen.

## Was gleich geblieben ist

Das Datenschutz-Label im App Store lautet weiterhin „Keine Daten erfasst“: kein Konto, kein Server, keine Analyse in der App, kein Fremdcode. Die Einträge leben auf Ihrem Gerät und, wenn Sie es einschalten, in Ihrer eigenen privaten iCloud-Datenbank — Einzelheiten stehen in der [Datenschutzerklärung](https://fluidbalanceapp.com/privacy/). Die App stellt weiterhin keine Diagnosen, vergleicht Ihre Einträge mit keiner Norm und erinnert Sie nicht ans Trinken; ein Harndrang oder Urinverlust ist eine Markierung, die Sie gesetzt haben, und was sie bedeutet, ist ein Gespräch mit Ihrer Fachperson. Erfassen, Heute, Statistik, Widgets, Apple Watch, iCloud sowie CSV-Export und -Import bleiben kostenlos, und Pro ist weiterhin ein einmaliger Kauf statt eines Abos.

## Voraussetzungen

iPhone mit iOS 18 oder neuer, iPhone Duo eingeschlossen. Apple Watch mit watchOS 11 oder neuer. Auf einem iPad läuft die App als iPhone-App. App-Store-Kategorie: Medizin.

Fragen oder Wünsche: In der [Hilfe](https://fluidbalanceapp.com/support/) stehen die Antworten auf die häufigen und die Adresse zum Schreiben.

## Quellen

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
