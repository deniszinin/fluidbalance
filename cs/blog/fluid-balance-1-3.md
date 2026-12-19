# Mikční deník: Fluid Balance 1.3 je v App Store
Source: https://fluidbalanceapp.com/cs/blog/fluid-balance-1-3/
Published: 2026-12-09 · Novinka · Denis Zinin, vývojář aplikace Mikční deník: Fluid Balance.

Verze 1.3 je v App Store. Přináší tři věci, o které jste nás žádali v e-mailech a recenzích: označit nucení nebo únik moči, po kterém nenásledovala cesta na záchod, počítat noc podle vlastního spánku místo pevných hodin a načíst CSV zpět do deníku. A šest nových jazyků.

## Nucení a úniky moči, odděleně od mikcí

Dosud šlo nucení nebo únik moči zapsat jen spolu s mikcí: nucení jako hodnocení u záznamu o mikci, únik v jeho poznámce. Pokud se vám podařilo nucení zadržet nebo vám unikla moč a k mikci vůbec nedošlo, nebylo kam to označit. Teď je: vlastní značka, bez mikce.

Při hyperaktivním měchýři nebo únicích moči je pro lékaře důležité i to, co se děje mezi mikcemi: náhlé nucení, které se vám podařilo zadržet, nebo únik při zakašlání, smíchu či vstávání. Deník při [hyperaktivním měchýři a únicích](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) zapisuje obojí.

Zapněte to v nastavení: **Nucení a únik moči bez mikce**. Pak v okně „Močení“ přibude pod objemy řádek **Bez mikce** s **Nucení** a **Únik moči**. Pořád jsou to dvě klepnutí: + Močení, pak „Nucení“ nebo „Únik moči“. Značka se uloží hned, s možností „Vrátit“, stejně jako přednastavený objem.


V deníku má vlastní řádek s prázdným kroužkem a bez objemu. Klepnutím na něj změníte čas, přidáte poznámku („kašel“, „cestou domů“), přepnete mezi „Nucení“ a „Únik moči“, nebo značku smažete.

**Vaše čísla zůstávají stejná.** Nucení ani únik moči nejsou mikce, takže se nezapočítávají do PŘÍJEM / MOČENÍ / BILANCE, do mikcí za den, do nočních mikcí ani do intervalů mezi mikcemi. Den, ve kterém jsou jen takové značky, se nepočítá jako den se záznamy: jinak by průměrný počet mikcí za den plíživě klesal a prázdné políčko ve statistikách by přestalo znamenat „ten den se deník nevedl“.

**Kde se objeví.** Ve zprávě v PDF uvádí blok „Bez mikce“ na první straně průměr za den a celkový počet a každá značka stojí ve výpisu všech záznamů ve svém čase. V CSV jsou to samostatné řádky s typem `urge` nebo `leak`; sloupce se nezměnily, takže tabulka postavená na starém exportu dál funguje.

Únik moči cestou na záchod pořád patří k té mikci: ohodnoťte ji **4, Nestihl(a) jsem to** podle [síly nucení z verze 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). „Únik moči“ je pro úniky, po kterých žádná mikce nenásledovala.

Ve výchozím nastavení je to vypnuté. Dokud to nezapnete, nic se nemění.

## Noc podle vašeho spánku

Teď můžete aplikaci říct, kdy vaše noc začíná a kdy končí, a noční mikce bude počítat podle vašeho spánku, ne podle stejných hodin pro všechny.

**Proč na tom záleží.** International Continence Society vymezuje noc spánkem, ne hodinami: je to hlavní období spánku člověka, od usnutí do doby, kdy chce vstávat.[1] Dosud aplikace počítala jako noc pro všechny dobu od 22:00 do 07:00. Pokud spíte od půlnoci do osmi nebo chodíte spát v devět, část vašich [nočních mikcí](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) padala do dne a část denních do noci. O toto nastavení nás požádal recenzent v App Store, a teď tu je.

**Jak to nastavit.** V nastavení je řádek **Spánek**: kdy obvykle uléháte, od 18:00 do 02:00, a kdy vstáváte, od 04:00 do 12:00, po celých hodinách. Dokud ho nezměníte, zůstává noc od 22:00 do 07:00 jako dřív.


Okno je pravidlo počítání, takže platí i pro minulé dny: změňte ho a noční mikce se podle něj přepočítají za celou historii, ve statistikách i ve zprávě. Grafy ve statistikách podle něj stínují noc; zpráva v PDF ho tiskne — „Noc: močení mezi 23:00 a 07:00“ — aby každý, kdo zprávu čte, věděl, jaká noc se počítala; a sloupec `is_night` v CSV se jím řídí také.

## Import CSV

CSV teď funguje oběma směry: kromě exportu ho můžete načíst zpět do deníku přes **Nastavení → Importovat CSV**. Díky tomu je možná skutečná záloha, pokud si ji vedete: vyexportujte deník a vraťte ho zpátky, kdykoli to budete potřebovat, do stejného iPhonu nebo do nového, i bez iCloudu.

Můžete také zkusit přenést záznamy z jiné aplikace. Má-li její export čas, typ záznamu a objem, uspořádejte je v tabulce do sloupců našeho CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` nebo `output`) a `volume_ml` (v ml) — a import je načte.


Než se cokoli uloží, uvidíte, co v souboru je: kolik nových záznamů, nucení a úniků moči, které dny pokrývá, kolik záznamů už v deníku je a kolik řádků se nepodařilo načíst. Jedno klepnutí na „Importovat“ všechno uloží.

Import téhož souboru podruhé nic nepřidá: záznam, který už v deníku je, se stejnou minutou, typem a objemem, se přeskočí. Import je zdarma, stejně jako export.

## Šest nových jazyků

Aplikace teď zdraví v dalších šesti jazycích:

- 🇳🇱 **Hallo!** — nizozemština
- 🇳🇴 **Hei!** — norština
- 🇩🇰 **Hej!** — dánština
- 🇫🇮 **Moi!** — finština
- 🇵🇹 **Olá!** — portugalština (Portugalsko)
- 🇹🇷 **Merhaba!** — turečtina


Je jich tedy dvacet. Stránka v App Store i zpráva v PDF jsou v každém z nich; CSV zůstává anglicky, aby se soubor všude otevíral stejně.

V 1.3 je také řada drobných oprav.

## Co zůstalo stejné

Štítek o soukromí v App Store zní dál „Nesbírá žádná data“: žádný účet, žádný server, žádná analytika uvnitř aplikace, žádný cizí kód. Záznamy žijí na vašem zařízení a, pokud to zapnete, ve vaší vlastní soukromé databázi iCloud — podrobnosti uvádějí [zásady ochrany soukromí](https://fluidbalanceapp.com/privacy/). Aplikace pořád nestanovuje diagnózy, neporovnává vaše záznamy s žádnou normou a nepřipomíná vám pití; nucení nebo únik moči je značka, kterou zapisujete vy, a co znamená, je rozhovor s lékařem. Zapisování, Dnes, statistiky, widgety, Apple Watch, iCloud i export a import CSV zůstávají zdarma a Pro je pořád jednorázový nákup, ne předplatné.

## Požadavky

iPhone s iOS 18 nebo novějším, iPhone Duo včetně. Apple Watch s watchOS 11 nebo novějším. Na iPadu běží jako aplikace pro iPhone. Kategorie v App Store: Zdraví a medicína.

Dotazy nebo přání: [nápověda](https://fluidbalanceapp.com/support/) má odpovědi na ty časté a adresu, kam napsat.

## Zdroje

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
