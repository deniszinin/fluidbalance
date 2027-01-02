# Dzienniczek mikcji: Fluid Balance 1.3 jest w App Store
Source: https://fluidbalanceapp.com/pl/blog/fluid-balance-1-3/
Published: 2026-12-09 · Aktualizacja · Denis Zinin, twórca aplikacji Dzienniczek mikcji: Fluid Balance.

Wersja 1.3 jest w App Store. Przynosi trzy rzeczy, o które prosiliście w e-mailach i recenzjach: zaznaczenie parcia albo popuszczenia, po którym nie było wyjścia do toalety, liczenie nocy według własnego snu zamiast stałych godzin i wczytanie CSV z powrotem do dzienniczka. Do tego sześć nowych języków.

## Parcie i popuszczenie osobno od mikcji

Do tej pory parcie albo popuszczenie dało się zapisać tylko razem z mikcją: parcie jako ocenę przy wpisie o mikcji, popuszczenie w notatce do niego. Jeśli parcie udało się przetrzymać albo zdarzyło się popuszczenie, a do wyjścia do toalety w ogóle nie doszło, nie było gdzie tego zaznaczyć. Teraz jest: osobne oznaczenie, bez mikcji.

Przy pęcherzu nadreaktywnym albo popuszczaniu dla lekarza liczy się też to, co dzieje się między mikcjami: nagłe parcie, które udało się przetrzymać, albo popuszczenie przy kaszlu, śmiechu czy wstawaniu. Dzienniczek [przy pęcherzu nadreaktywnym i popuszczaniu](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) zapisuje jedno i drugie.

Włącz to w ustawieniach: **Parcie i popuszczenie bez mikcji**. Od tej chwili na ekranie „Wydalone” pod gotowymi ilościami pojawia się wiersz **Bez mikcji** z **Parcie** i **Popuszczenie**. To nadal dwa stuknięcia: „Wydalone”, potem „Parcie” albo „Popuszczenie”. Oznaczenie zapisuje się od razu, z „Cofnij”, tak jak gotowa ilość.


W dzienniczku ma własny wiersz z pustym kółkiem i bez objętości. Stuknij go, żeby zmienić godzinę, dodać notatkę („przy kaszlu”, „w drodze do domu”), przełączyć między „Parcie” a „Popuszczenie” albo je usunąć.

**Twoje liczby się nie zmieniają.** Parcie czy popuszczenie to nie mikcja, więc nie wchodzi do WYPITE / WYDALONE / BILANS, do mikcji na dobę, do mikcji nocnych ani do odstępów między mikcjami. Dzień, w którym są tylko takie oznaczenia, nie liczy się jako dzień z wpisami: inaczej średnia liczba mikcji na dobę powoli by spadała, a puste pole w statystykach przestałoby znaczyć „tego dnia dzienniczek nie był prowadzony”.

**Gdzie się pojawiają.** W raporcie PDF blok „Bez mikcji” na pierwszej stronie podaje średnią na dobę i sumę, a każde oznaczenie stoi o swojej godzinie w spisie wszystkich wpisów. W CSV to osobne wiersze z typem `urge` albo `leak`; kolumny się nie zmieniły, więc arkusz zbudowany na starym eksporcie dalej działa.

Popuszczenie w drodze do toalety nadal należy do tamtej mikcji: oceń je na **4, Za późno** według [siły parcia z wersji 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). „Popuszczenie” jest na te przypadki, po których mikcji nie było.

Domyślnie wyłączone. Dopóki tego nie włączysz, nic się nie zmienia.

## Noc według twoich godzin snu

Możesz teraz powiedzieć aplikacji, kiedy zaczyna się i kończy twoja noc, a ona liczy mikcje nocne według twojego snu, a nie według tych samych godzin dla wszystkich.

**Dlaczego to ważne.** International Continence Society definiuje noc przez sen, nie przez zegar: to główny okres snu danej osoby, od zaśnięcia do godziny, o której zamierza wstać.[1] Do tej pory aplikacja liczyła jako noc dla wszystkich czas od 22:00 do 07:00. Jeśli śpisz od północy do ósmej albo kładziesz się o dziewiątej, część twoich [mikcji nocnych](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) trafiała do dnia, a część dziennych do nocy. O to ustawienie ktoś poprosił w recenzji w App Store — i teraz jest.

**Jak to ustawić.** W ustawieniach jest wiersz **Sen**: kiedy zwykle kładziesz się spać, od 18:00 do 02:00, i kiedy wstajesz, od 04:00 do 12:00, co pełną godzinę. Dopóki tego nie zmienisz, noc to nadal 22:00–07:00, jak wcześniej.


Okno to zasada liczenia, więc działa też wstecz: zmień je, a mikcje nocne zostaną przeliczone według niego w całej historii, w statystykach i w raporcie. Wykresy w statystykach zacieniają noc według niego; PDF je drukuje — „Noc: wydalone między 23:00 a 07:00” — żeby osoba czytająca raport wiedziała, jaką noc liczono; a kolumna `is_night` w CSV też się do niego stosuje.

## Import CSV

CSV działa teraz w obie strony: oprócz eksportu możesz wczytać go z powrotem do dzienniczka przez **Ustawienia → Importuj CSV**. Dzięki temu da się robić prawdziwą kopię zapasową, jeśli ją robisz: wyeksportuj dzienniczek i przywróć go, kiedy trzeba, na tym samym iPhonie albo na nowym, nawet bez iCloud.

Możesz też spróbować przenieść wpisy z innej aplikacji. Jeśli jej eksport ma godzinę, rodzaj wpisu i objętość, ułóż je w arkuszu w kolumny naszego CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` albo `output`) i `volume_ml` (w ml) — a import je odczyta.


Zanim cokolwiek się zapisze, widzisz, co jest w pliku: ile nowych wpisów, ile parć i popuszczeń, jakie dni obejmuje, ile wpisów jest już w dzienniczku i ilu wierszy nie dało się odczytać. Jedno stuknięcie w „Importuj” zapisuje wszystko.

Ponowny import tego samego pliku niczego nie dodaje: wpis, który już jest w dzienniczku — ta sama minuta, rodzaj i objętość — zostaje pominięty. Import jest bezpłatny, tak jak eksport.

## Sześć nowych języków

Aplikacja mówi teraz „cześć” w sześciu kolejnych językach:

- 🇳🇱 **Hallo!** — niderlandzki
- 🇳🇴 **Hei!** — norweski
- 🇩🇰 **Hej!** — duński
- 🇫🇮 **Moi!** — fiński
- 🇵🇹 **Olá!** — portugalski (Portugalia)
- 🇹🇷 **Merhaba!** — turecki


Razem jest ich dwadzieścia. Strona w App Store i raport PDF też są w każdym z nich; CSV zostaje po angielsku, żeby plik wszędzie otwierał się tak samo.

Poza tym w 1.3: kilka drobnych poprawek.

## Co się nie zmieniło

Etykieta prywatności w App Store nadal brzmi „Nie zbiera danych”: bez konta, bez serwera, bez analityki w aplikacji, bez cudzego kodu. Wpisy żyją na twoim urządzeniu, a jeśli to włączysz — także w twojej własnej prywatnej bazie iCloud; szczegóły są w [polityce prywatności](https://fluidbalanceapp.com/privacy/). Aplikacja nadal nie stawia diagnoz, nie porównuje twoich wpisów z żadną normą i nie przypomina o piciu; parcie czy popuszczenie to twoje własne oznaczenie, a co znaczy — to rozmowa z lekarzem. Zapisywanie, Dziś, statystyki, widżety, Apple Watch, iCloud, eksport i import CSV pozostają bezpłatne, a Pro nadal jest jednorazowym zakupem, nie abonamentem.

## Wymagania

iPhone z iOS 18 lub nowszym, łącznie z iPhone’em Duo. Apple Watch z watchOS 11 lub nowszym. Na iPadzie działa jak aplikacja na iPhone’a. Kategoria w App Store: Medycyna.

Pytania albo prośby: w [pomocy](https://fluidbalanceapp.com/support/) są odpowiedzi na częste i adres, pod który można napisać.

## Źródła

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
