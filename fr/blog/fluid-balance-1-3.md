# Calendrier mictionnel : Fluid Balance 1.3 est sur l’App Store
Source: https://fluidbalanceapp.com/fr/blog/fluid-balance-1-3/
Published: 2026-12-09 · Mise à jour · Par Denis Zinin, développeur de Calendrier mictionnel : Fluid Balance.

La version 1.3 est sur l’App Store. Elle apporte trois choses que vous avez demandées par e-mail et dans les avis : noter un besoin ou une fuite sans passage aux toilettes, compter la nuit selon votre propre sommeil plutôt qu’à heures fixes, et réimporter un CSV dans le calendrier. Et six nouvelles langues.

## Besoins et fuites, à part des mictions

Jusqu’ici, un besoin ou une fuite ne pouvait être noté qu’avec une miction : le besoin comme évaluation sur une entrée de miction, la fuite dans sa note. Si vous aviez retenu un besoin ou eu une fuite sans aller aux toilettes, il n’y avait nulle part où le noter. Maintenant, c’est possible : une marque à part, sans miction.

En cas de vessie hyperactive ou de fuites, ce qui se passe entre les mictions compte aussi pour le médecin : un besoin soudain que vous avez réussi à retenir, ou une fuite en toussant, en riant ou en vous levant. Un calendrier pour [vessie hyperactive et fuites](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) note les deux.

Activez-le dans les réglages : **Besoins et fuites sans miction**. Ensuite, la feuille « Mictions » reçoit une ligne sous les volumes, **Sans miction**, avec **Besoin** et **Fuite**. Cela reste deux touches : « Mictions », puis « Besoin » ou « Fuite ». La marque est enregistrée aussitôt, avec « Annuler », comme un volume.


Dans le calendrier, elle a sa propre ligne, avec un cercle vide et sans volume. Touchez-la pour changer l’heure, ajouter une note (« en toussant », « sur le chemin du retour »), passer de « Besoin » à « Fuite » et inversement, ou la supprimer.

**Vos chiffres ne changent pas.** Un besoin ou une fuite n’est pas une miction : ils n’entrent donc ni dans APPORTS / MICTIONS / BILAN, ni dans les mictions par jour, ni dans les mictions nocturnes, ni dans l’intervalle entre mictions. Une journée qui ne contient que ces marques ne compte pas comme une journée avec des entrées : sinon, la moyenne de mictions par jour baisserait peu à peu, et une case vide dans les statistiques cesserait de vouloir dire « pas de calendrier ce jour-là ».

**Où elles apparaissent.** Dans le rapport PDF, un bloc « Sans miction » en première page donne la moyenne par jour et le total, et chaque marque figure à son heure dans le relevé de toutes les entrées. Dans le CSV, ce sont des lignes à part avec le type `urge` ou `leak` ; les colonnes n’ont pas changé, donc un tableur bâti sur l’ancien export continue de fonctionner.

Une fuite sur le chemin des toilettes appartient toujours à cette miction : notez celle-ci **4, Trop tard**, avec l’[intensité du besoin de la 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). « Fuite » sert aux fuites qu’aucune miction ne suit.

Désactivé par défaut. Tant que vous ne l’activez pas, rien ne change.

## La nuit, selon vos horaires de sommeil

Vous pouvez maintenant indiquer à l’application quand votre nuit commence et finit, et elle compte les mictions nocturnes selon votre sommeil plutôt que selon les mêmes heures pour tout le monde.

**Pourquoi c’est important.** L’International Continence Society définit la nuit par le sommeil, pas par l’horloge : c’est la période de sommeil principale d’une personne, de l’endormissement à l’heure à laquelle elle compte se lever.[1] Jusqu’ici, l’application comptait de 22:00 à 07:00 comme nuit pour tout le monde. Si vous dormez de minuit à huit heures ou si vous vous couchez à neuf heures du soir, une partie de vos [mictions nocturnes](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) tombait dans la journée, et des mictions de jour dans la nuit. Une personne a demandé ce réglage dans un avis sur l’App Store, et le voici.

**Comment le régler.** Les réglages ont une ligne **Sommeil** : l’heure à laquelle vous vous couchez d’habitude, de 18:00 à 02:00, et celle à laquelle vous vous levez, de 04:00 à 12:00, par heures entières. Tant que vous ne la modifiez pas, la nuit reste 22:00–07:00, comme avant.


La plage est une règle de calcul, elle s’applique donc aussi aux jours passés : modifiez-la, et les mictions nocturnes sont recomptées selon elle sur tout votre historique, dans les statistiques et dans le rapport. Les graphiques des statistiques ombrent la nuit selon elle ; le PDF l’imprime — « Nuit : mictions entre 23:00 et 07:00 » — pour que la personne qui lit le rapport sache quelle nuit a été comptée ; et la colonne `is_night` du CSV la suit aussi.

## Importer un CSV

Un CSV peut maintenant aller dans les deux sens : en plus de l’exporter, vous pouvez le recharger dans le calendrier avec **Réglages → Importer un CSV**. Cela rend possible une vraie sauvegarde, si vous en faites : exportez le calendrier, puis récupérez-le quand vous en avez besoin, sur le même iPhone ou sur un nouveau, même sans iCloud.

Vous pouvez aussi essayer de transférer des entrées depuis une autre application. Si son export contient l’heure, le type d’entrée et le volume, disposez-les dans un tableur selon les colonnes de notre CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` ou `output`) et `volume_ml` (en ml) — et l’import les lira.


Avant tout enregistrement, vous voyez ce que contient le fichier : combien de nouvelles entrées, de besoins et de fuites, quels jours il couvre, combien d’entrées sont déjà dans le calendrier et combien de lignes n’ont pas pu être lues. Une touche sur « Importer » enregistre le tout.

Importer deux fois le même fichier n’ajoute rien : une entrée déjà présente dans le calendrier, avec la même minute, le même type et le même volume, est ignorée. L’import est gratuit, comme l’export.

## Six nouvelles langues

L’application dit maintenant bonjour dans six langues de plus :

- 🇳🇱 **Hallo!** — néerlandais
- 🇳🇴 **Hei!** — norvégien
- 🇩🇰 **Hej!** — danois
- 🇫🇮 **Moi!** — finnois
- 🇵🇹 **Olá!** — portugais (Portugal)
- 🇹🇷 **Merhaba!** — turc


Cela fait vingt. La page App Store et le rapport PDF existent aussi dans chacune d’elles ; le CSV reste en anglais, pour qu’un fichier s’ouvre partout de la même façon.

Également dans la 1.3 : un certain nombre de petites corrections.

## Ce qui n’a pas changé

L’étiquette de confidentialité sur l’App Store reste « Aucune donnée collectée » : pas de compte, pas de serveur, pas d’analyse dans l’application, pas de code tiers. Les entrées vivent sur votre appareil et, si vous l’activez, dans votre propre base iCloud privée — la [politique de confidentialité](https://fluidbalanceapp.com/privacy/) donne le détail. L’application ne pose toujours pas de diagnostic, ne compare vos entrées à aucune norme et ne vous rappelle pas de boire ; un besoin ou une fuite est une marque que vous avez faite, et ce qu’elle signifie se discute avec votre médecin. La saisie, Aujourd’hui, les statistiques, les widgets, l’Apple Watch, iCloud, l’export et l’import CSV restent gratuits, et Pro demeure un achat unique plutôt qu’un abonnement.

## Configuration requise

iPhone avec iOS 18 ou plus récent, iPhone Duo compris. Apple Watch avec watchOS 11 ou plus récent. Sur un iPad, l’application tourne comme une application iPhone. Catégorie App Store : Médecine.

Questions ou demandes : l’[aide](https://fluidbalanceapp.com/support/) donne les réponses aux plus fréquentes et l’adresse où écrire.

## Sources

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
