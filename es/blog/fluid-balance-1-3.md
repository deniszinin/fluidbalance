# Diario miccional: Fluid Balance 1.3 ya está en el App Store
Source: https://fluidbalanceapp.com/es/blog/fluid-balance-1-3/
Published: 2026-12-09 · Novedad · Por Denis Zinin, desarrollador de Diario miccional: Fluid Balance.

La versión 1.3 ya está en el App Store. Trae tres cosas que nos pedían en correos y reseñas: anotar unas ganas o un escape que no terminaron en una ida al baño, contar la noche según tu propio sueño en lugar de unas horas fijas y volver a cargar un CSV en el diario. Y seis idiomas nuevos.

## Ganas y escapes, aparte de las micciones

Hasta ahora, unas ganas o un escape solo se podían anotar junto con una micción: las ganas como valoración en un registro de micción, el escape en su nota. Si aguantaste unas ganas o se te escapó y no llegaste a ir al baño, no había dónde anotarlo. Ahora sí: una marca propia, sin micción.

Con vejiga hiperactiva o escapes, lo que pasa entre micciones también le importa al médico: unas ganas repentinas que conseguiste aguantar, o un escape al toser, reír o levantarte. Un diario para [vejiga hiperactiva y escapes](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) recoge las dos cosas.

Actívalo en los ajustes: **Ganas y escapes sin micción**. A partir de ahí, la hoja de «Micción» tiene una fila debajo de los volúmenes, **Sin micción**, con **Ganas** y **Se escapó**. Siguen siendo dos toques: «Micción» y después «Ganas» o «Se escapó». La marca se guarda al instante, con «Deshacer», igual que un volumen.


En el diario tiene su propia fila, con un círculo vacío y sin volumen. Tócala para cambiar la hora, añadir una nota («al toser», «de camino a casa»), cambiar entre «Ganas» y «Se escapó» o eliminarla.

**Tus números no cambian.** Unas ganas o un escape no son una micción, así que no entran en INGESTA / ORINA / BALANCE, ni en las micciones por día, ni en las nocturnas, ni en el intervalo entre micciones. Un día que solo tiene estas marcas no cuenta como día con registros: si contara, la media de micciones por día iría bajando poco a poco, y una casilla vacía en las estadísticas dejaría de significar «ese día no se llevó el diario».

**Dónde aparecen.** En el informe PDF, un bloque «Sin micción» en la primera página da la media por día y el total, y cada marca aparece a su hora en el listado de todos los registros. En el CSV son filas propias con el tipo `urge` o `leak`; las columnas no han cambiado, así que una hoja de cálculo hecha con la exportación antigua sigue funcionando.

Un escape camino del baño sigue perteneciendo a esa micción: valórala con **4, No llegué**, con la [intensidad de las ganas de la 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). «Se escapó» es para los escapes que no van seguidos de ninguna micción.

Desactivado por defecto. Mientras no lo actives, no cambia nada.

## La noche, según tu horario de sueño

Ahora puedes decirle a la app cuándo empieza y termina tu noche, y cuenta las micciones nocturnas según tu sueño y no según las mismas horas para todo el mundo.

**Por qué importa.** La International Continence Society define la noche por el sueño, no por el reloj: es el periodo principal de sueño de una persona, desde que se duerme hasta la hora a la que tiene previsto levantarse.[1] Hasta ahora, la app contaba como noche de 22:00 a 07:00 para todo el mundo. Si duermes de medianoche a las ocho o te acuestas a las nueve, parte de tus [micciones nocturnas](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) caía en el día y parte de las diurnas en la noche. Una persona pidió este ajuste en una reseña del App Store, y aquí está.

**Cómo configurarlo.** En los ajustes hay una fila **Sueño**: cuándo sueles acostarte, de 18:00 a 02:00, y cuándo te levantas, de 04:00 a 12:00, en horas en punto. Mientras no lo cambies, la noche sigue siendo de 22:00 a 07:00, como antes.


La franja es una regla de recuento, así que también se aplica a los días pasados: cámbiala y las micciones nocturnas se vuelven a contar con ella en todo tu historial, en las estadísticas y en el informe. Los gráficos de las estadísticas sombrean la noche según ella; el PDF la imprime —«Noche: micción entre las 23:00 y las 07:00»— para que quien lea el informe sepa qué noche se contó; y la columna `is_night` del CSV también la sigue.

## Importar un CSV

Un CSV ahora puede ir en las dos direcciones: además de exportarlo, puedes volver a cargarlo en el diario con **Ajustes → Importar CSV**. Eso hace posible una copia de seguridad de verdad, si la haces: exporta el diario y recupéralo cuando lo necesites, en el mismo iPhone o en uno nuevo, incluso sin iCloud.

También puedes intentar traer registros de otra app. Si su exportación tiene la hora, el tipo de registro y el volumen, ordénalos en una hoja de cálculo según las columnas de nuestro CSV —`date` (2026-12-09), `time` (07:30), `type` (`intake` u `output`) y `volume_ml` (en ml)— y la importación los leerá.


Antes de guardar nada ves lo que hay en el archivo: cuántos registros nuevos, cuántas ganas y escapes, qué días abarca, cuántos registros ya están en el diario y cuántas líneas no se pudieron leer. Un toque en «Importar» lo guarda todo.

Importar dos veces el mismo archivo no añade nada: un registro que ya está en el diario, con el mismo minuto, tipo y volumen, se omite. La importación es gratis, como la exportación.

## Seis idiomas nuevos

La app ahora saluda en seis idiomas más:

- 🇳🇱 **Hallo!** — neerlandés
- 🇳🇴 **Hei!** — noruego
- 🇩🇰 **Hej!** — danés
- 🇫🇮 **Moi!** — finés
- 🇵🇹 **Olá!** — portugués (Portugal)
- 🇹🇷 **Merhaba!** — turco


Con ellos son veinte. La página del App Store y el informe PDF también están en cada uno; el CSV sigue en inglés, para que un archivo se abra igual en todas partes.

También en la 1.3: unas cuantas correcciones pequeñas.

## Lo que no ha cambiado

La etiqueta de privacidad en el App Store sigue siendo «No se recopilan datos»: sin cuenta, sin servidor, sin analítica dentro de la app, sin código de terceros. Los registros viven en tu dispositivo y, si lo activas, en tu propia base de iCloud privada — la [política de privacidad](https://fluidbalanceapp.com/privacy/) da el detalle. La app sigue sin diagnosticar, sin comparar tus registros con ninguna norma y sin recordarte que bebas; unas ganas o un escape son una marca que hiciste tú, y lo que significan se habla con tu médico. Anotar, Hoy, las estadísticas, los widgets, el Apple Watch, iCloud y la exportación e importación CSV siguen siendo gratis, y Pro sigue siendo una compra única y no una suscripción.

## Requisitos

iPhone con iOS 18 o posterior, iPhone Duo incluido. Apple Watch con watchOS 11 o posterior. En un iPad funciona como app de iPhone. Categoría en el App Store: Medicina.

Dudas o peticiones: en la [ayuda](https://fluidbalanceapp.com/support/) están las respuestas a las más frecuentes y la dirección a la que escribir.

## Fuentes

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
