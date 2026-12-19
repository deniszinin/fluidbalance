# Diario minzionale: Fluid Balance 1.3 è su App Store
Source: https://fluidbalanceapp.com/it/blog/fluid-balance-1-3/
Published: 2026-12-09 · Aggiornamento · Di Denis Zinin, sviluppatore di Diario minzionale: Fluid Balance.

La versione 1.3 è su App Store. Porta tre cose richieste nelle e-mail e nelle recensioni: segnare uno stimolo o una perdita senza che ci sia stata un’andata in bagno, contare la notte secondo il tuo sonno invece che a orari fissi, e reimportare un CSV nel diario. E sei nuove lingue.

## Stimoli e perdite, separati dalle minzioni

Finora uno stimolo o una perdita si potevano annotare solo insieme a una minzione: lo stimolo come valutazione su una voce di minzione, la perdita nella sua nota. Se trattenevi uno stimolo o avevi una perdita e in bagno non ci andavi affatto, non c’era dove segnarlo. Ora c’è: un segno a sé, senza minzione.

Con una vescica iperattiva o le perdite, al medico interessa anche quello che succede fra una minzione e l’altra: uno stimolo improvviso che hai trattenuto, o una perdita mentre tossivi, ridevi o ti alzavi. Un diario per [vescica iperattiva e perdite](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) registra entrambe le cose.

Attivalo nelle impostazioni: **Stimoli e perdite senza minzione**. Da lì in poi la schermata «Minzione» riceve, sotto le quantità, una riga **Senza minzione** con **Stimolo** e **Perdita**. Restano due tocchi: «Minzione», poi «Stimolo» o «Perdita». Il segno si salva subito, con «Annulla», come una quantità.


Nel diario ha una riga tutta sua, con un cerchio vuoto e senza volume. Toccala per cambiare l’ora, aggiungere una nota («tossendo», «sulla strada di casa»), passare da «Stimolo» a «Perdita» o viceversa, oppure eliminarla.

**I tuoi numeri non cambiano.** Uno stimolo o una perdita non è una minzione, quindi non entra in ASSUNTO / EMESSO / BILANCIO, nelle minzioni al giorno, in quelle notturne né negli intervalli fra le minzioni. Un giorno con soltanto segni di questo tipo non conta come giorno con voci: altrimenti la media delle minzioni al giorno scenderebbe piano piano, e una casella vuota nelle statistiche smetterebbe di voler dire «quel giorno il diario non è stato tenuto».

**Dove compaiono.** Nel referto PDF, un riquadro «Senza minzione» in prima pagina riporta la media al giorno e il totale, e ogni segno sta all’ora giusta nell’elenco di tutte le voci. Nel CSV sono righe a sé con il tipo `urge` o `leak`; le colonne non sono cambiate, quindi un foglio di calcolo costruito sull’esportazione vecchia continua a funzionare.

Una perdita lungo la strada per il bagno appartiene ancora a quella minzione: valutala **4, Non in tempo**, con l’[intensità dello stimolo della 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). «Perdita» serve per quelle dopo cui non c’è una minzione.

Disattivato di base. Finché non lo attivi, non cambia nulla.

## La notte, secondo i tuoi orari di sonno

Ora puoi dire all’app quando inizia e quando finisce la tua notte, e lei conta le minzioni notturne secondo il tuo sonno invece che con le stesse ore per tutti.

**Perché conta.** L’International Continence Society definisce la notte in base al sonno, non all’orologio: è il periodo di sonno principale di una persona, da quando si addormenta all’ora in cui intende alzarsi.[1] Finora l’app considerava notte, per tutti, l’intervallo dalle 22:00 alle 07:00. Se dormi da mezzanotte alle otto o vai a letto alle nove, una parte delle tue [minzioni notturne](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) finiva nel giorno e una parte di quelle diurne nella notte. Questa impostazione ce l’hanno chiesta in una recensione su App Store, e adesso c’è.

**Come impostarla.** Nelle impostazioni c’è una riga **Sonno**: quando vai a letto di solito, dalle 18:00 alle 02:00, e quando ti alzi, dalle 04:00 alle 12:00, a ore intere. Finché non la cambi, la notte resta 22:00–07:00, come prima.


La finestra è una regola di conteggio, quindi vale anche per i giorni passati: cambiala, e le minzioni notturne vengono ricontate secondo la nuova finestra su tutto lo storico, nelle statistiche e nel referto. I grafici delle statistiche ombreggiano la notte in base a essa; il PDF la stampa — «Notte: minzione tra le 23:00 e le 07:00» — così chi legge il referto sa quale notte è stata contata; e la colonna `is_night` del CSV la segue.

## Importare un CSV

Un CSV ora va in entrambe le direzioni: oltre a esportarlo, puoi ricaricarlo nel diario con **Impostazioni → Importa CSV**. Questo rende possibile un vero backup, se ne tieni uno: esporta il diario e riportalo indietro quando ti serve, sullo stesso iPhone o su uno nuovo, anche senza iCloud.

Puoi anche provare a trasferire le voci da un’altra app. Se la sua esportazione ha l’ora, il tipo di voce e il volume, sistemali in un foglio di calcolo nelle colonne del nostro CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` o `output`) e `volume_ml` (in ml) — e l’importazione li leggerà.


Prima di salvare qualsiasi cosa vedi che cosa c’è nel file: quante voci nuove, quanti stimoli e perdite, quali giorni copre, quante voci sono già nel diario e quante righe non si sono potute leggere. Un tocco su «Importa» salva tutto.

Importare due volte lo stesso file non aggiunge nulla: una voce già presente nel diario, con lo stesso minuto, tipo e volume, viene saltata. L’importazione è gratis, come l’esportazione.

## Sei nuove lingue

Ora l’app saluta in altre sei lingue:

- 🇳🇱 **Hallo!** — olandese
- 🇳🇴 **Hei!** — norvegese
- 🇩🇰 **Hej!** — danese
- 🇫🇮 **Moi!** — finlandese
- 🇵🇹 **Olá!** — portoghese (Portogallo)
- 🇹🇷 **Merhaba!** — turco


Così fanno venti. Anche la pagina su App Store e il referto PDF sono in ciascuna di queste lingue; il CSV resta in inglese, così un file si apre allo stesso modo ovunque.

Inoltre nella 1.3: una serie di piccole correzioni.

## Cosa non è cambiato

L’etichetta sulla privacy su App Store è sempre «Nessun dato raccolto»: nessun account, nessun server, nessuna analisi dentro l’app, nessun codice di terzi. Le voci vivono sul tuo dispositivo e, se lo attivi, nel tuo database iCloud privato — la [politica sulla privacy](https://fluidbalanceapp.com/privacy/) ha i dettagli. L’app continua a non fare diagnosi, a non confrontare le tue voci con alcuna norma e a non ricordarti di bere; uno stimolo o una perdita è un segno che hai messo tu, e che cosa significhi si discute con il medico. Annotare, Oggi, le statistiche, i widget, l’Apple Watch, iCloud, l’esportazione e l’importazione CSV restano gratis, e Pro resta un acquisto una tantum e non un abbonamento.

## Requisiti

iPhone con iOS 18 o successivo, iPhone Duo compreso. Apple Watch con watchOS 11 o successivo. Su iPad gira come app per iPhone. Categoria App Store: Medicina.

Domande o richieste: l’[assistenza](https://fluidbalanceapp.com/support/) ha le risposte a quelle frequenti e l’indirizzo a cui scrivere.

## Fonti

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
