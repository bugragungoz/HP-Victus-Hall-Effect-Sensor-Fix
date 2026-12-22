---
layout: default
title: Panne du capteur Hall HP Victus 16 et solution (FU6) - Guide en français
permalink: /fr-guide/
lang: fr
description: Diagnostic et réparation du capteur à effet Hall (Toshiba TCS40DLR, LA8) et du fusible FU6 du HP Victus 16, avec un Allegro A1126 en remplacement.
---
<div align="center">
  <h1>HP Victus 16 : panne du capteur à effet Hall et solution</h1>
  <p><b>Buğra Güngöz</b><br><i>EEE</i><br><small>Première publication : 21 mai 2026 · Dernière mise à jour : décembre 2026</small></p>
</div>

**Utilisation :** peut être cité à condition d'en mentionner la source ; toute utilisation commerciale est interdite. Pour toute question ou remarque, vous pouvez me joindre à l'adresse gungozb@gmail.com.

**AVERTISSEMENT :** *Les modifications matérielles décrites dans cette documentation exigent des compétences en soudure de composants CMS, la capacité à lire des schémas et des connaissances en mesures électriques. La responsabilité de tout dommage matériel, perte de données ou blessure pouvant survenir lors de l'application des informations présentées ici incombe entièrement à la personne concernée. Toute intervention physique met fin à la garantie du fabricant. Pendant toutes les opérations, l'appareil doit impérativement être hors tension et le connecteur de la batterie débranché. Les boîtiers CMS étant très petits et la zone de travail sur la carte étant étroite, il faut faire preuve d'une extrême prudence pour ne pas endommager d'autres composants. Les mesures de tension sous tension mentionnées dans ce guide sont la seule exception et doivent être réalisées avec les précautions indiquées aux étapes concernées.*

*JE DÉCLINE TOUTE RESPONSABILITÉ QUANT AUX CONSÉQUENCES DE TOUTE OPÉRATION MAL EXÉCUTÉE !*

*Cette version est une traduction. La version de référence est [l'original en anglais]({{ '/en-guide/' | relative_url }}).*

---

<!-- slot:intro -->

## 1. Introduction
Cet article présente l'analyse et la méthode de réparation de la panne du capteur à effet Hall, qui se manifeste surtout sous forte charge thermique sur les ordinateurs portables HP Victus 16 (en particulier les variantes s0 et r0) par des symptômes typiques : extinction soudaine du système, écran noir, blocage matériel et écran qui clignote. La cause profonde de la panne est que le capteur à effet Hall d'origine est en réalité thermiquement inadapté à la conception, et qu'un fusible situé sur la ligne d'alimentation se dégrade sous l'effet de la chaleur en raison d'une conception thermique défaillante. Les raisons pour lesquelles le capteur d'origine devient thermiquement instable à cause de cette conception sont détaillées dans les sections suivantes. Le problème survient lorsque le circuit EC, déclenché à tort à cause du capteur à effet Hall, considère que l'écran est rabattu et coupe le rétroéclairage du clavier et de l'écran. Comme le circuit du capteur, instable sous contrainte thermique, déclenche sans cesse l'EC à tort, le rétroéclairage de l'écran et du clavier s'allume et s'éteint à intervalles aléatoires ou scintille.

Les sources utilisées dans cette documentation figurent dans la bibliographie à la fin du document. Ces sources décrivent deux méthodes de réparation principales ; cette documentation traite les deux. Si le capteur d'origine est intact, une intervention sur le fusible FU6 seul suffira très probablement ; ma recommandation, et la solution durable que j'ai appliquée sur mon propre ordinateur, est d'appliquer les deux ensemble, et les raisons sont expliquées dans les sections suivantes. J'ai appliqué moi-même les opérations décrites ici sur mon propre ordinateur ; j'ai effectué la réparation en mai 2026 et, en décembre 2026, je n'ai toujours aucun problème. J'ai longuement sollicité l'ordinateur avec des tests de charge thermique et tout fonctionne normalement ; je peux dire que le problème est résolu.

---

## 2. Diagnostic
Si le rétroéclairage du clavier est éteint, l'allumer permet de mieux observer le problème et de constater qu'il ne concerne pas uniquement l'écran. Il n'existe malheureusement aucune solution logicielle. J'ai entièrement supprimé avec DDU les pilotes des cartes graphiques intégrée et dédiée puis je les ai réinstallés proprement, j'ai mis à jour le BIOS, et je ne pense de toute façon pas qu'il existe une solution logicielle de plus haut niveau ; inutile donc de perdre du temps à réinstaller le système. Rien de tout cela n'a fonctionné. Le problème persiste même si l'option « Ne rien faire » est choisie pour la fermeture de l'écran dans les options d'alimentation de Windows. Comme je constatais toujours des symptômes tels que le scintillement de l'écran et l'allumage et l'extinction du rétroéclairage de l'écran et du clavier malgré toutes ces tentatives, j'ai acquis la certitude que mon problème était une panne du capteur à effet Hall.

D'après certains retours que j'ai reçus, l'Observateur d'événements de Windows peut aussi aider au diagnostic, c'est pourquoi j'ai voulu l'ajouter. Si, sous Journaux Windows > Système, les entrées de veille de la source Kernel-Power (par exemple l'ID d'événement 506) indiquent « Lid » comme raison, Windows a reçu l'information que l'écran était rabattu alors qu'il était ouvert. Cette entrée seule n'est pas une preuve certaine, elle montre seulement que la notification est arrivée ; d'autres causes, comme un aimant à proximité, peuvent produire la même entrée. Mais si ces entrées apparaissent aux mêmes moments que les coupures de l'écran, c'est un indice fort qui confirme l'observation du rétroéclairage du clavier.

La cause principale de la panne est la dégradation thermique et l'instabilité thermique. Cette contrainte thermique n'affecte cependant pas seulement le capteur à effet Hall : elle détériore aussi un fusible sur la ligne d'alimentation du capteur, qui se dégrade thermiquement et présente une résistance accrue. Le capteur d'origine est un Toshiba TCS40DLR marqué LA8 ; les données de sa fiche technique relatives aux conditions de fonctionnement figurent ci-dessous.

<img alt="Conditions de fonctionnement du Toshiba TCS40DLR" src="https://github.com/user-attachments/assets/eedd46d0-9ef8-4678-9d09-5715da7cb701" loading="lazy" />

La température maximale de fonctionnement est très limitée pour un ordinateur portable de jeu. Toshiba a d'ailleurs inclus une mention à ce sujet dans la fiche technique :

<img alt="Mention de fiabilité de la fiche technique Toshiba" src="https://github.com/user-attachments/assets/1dad43f2-c007-4554-bb62-81e7b429138a" loading="lazy" />

En résumé, ce capteur n'est pas un choix adapté à la conception de cet ordinateur portable ; pour une solution durable, je recommande de le remplacer par un capteur supportant des températures plus élevées. Si le capteur d'origine n'est pas encore défaillant, l'intervention sur le fusible que je vais décrire résoudra très probablement le problème à elle seule, car ce qui déclenche réellement le problème n'est pas tant le capteur lui-même que la ligne d'alimentation rendue instable par le fusible dégradé. Toutefois, en raison de sa limite de 85 °C, le capteur d'origine pourra de nouveau poser problème plus tard.

---

## 3. Solution
La solution peut être envisagée en deux niveaux. Le premier est l'intervention sur FU6 seule ; pour cela, il n'est pas nécessaire de sortir la carte mère du châssis, FU6 étant directement accessible une fois le dissipateur soulevé. Si le capteur d'origine est intact, cette intervention résoudra très probablement le problème, et les retours des lecteurs vont dans ce sens. Ceux qui cherchent une solution plus simple peuvent commencer par là ; si le problème persiste, il faut aussi remplacer le capteur. Le second est le remplacement du capteur accompagné de l'intervention sur FU6 ; c'est ma recommandation et la solution durable que j'ai appliquée sur mon propre ordinateur. Si le nouveau capteur consomme du courant en continu, comme l'Allegro A1126, l'intervention sur FU6 est obligatoire ; j'explique pourquoi plus bas.

Le capteur à effet Hall n'est pas la seule source du problème ; comme mentionné plus haut, la dégradation d'un fusible sur sa ligne d'alimentation en est aussi une cause. Cette dégradation ne se traduit pas par un circuit ouvert comme une panne de fusible classique, mais par une augmentation de résistance après dégradation thermique, ce qui rend la ligne d'alimentation instable. Pour savoir si ce fusible est réellement défectueux, on peut effectuer une mesure de résistance (le résultat n'est pas définitif sans le dessouder, mais je n'ai vu aucune résistance en parallèle avec ce fusible ; en maintenant les pointes de touche suffisamment longtemps, on obtient une valeur approximative) ou un contrôle en mode continuité. Ma mesure sur le circuit a donné 260 ohms. Cette valeur peut varier selon la fatigue thermique. Le test de continuité n'a déclenché aucun bip, le multimètre affichait toujours 260 ohms. D'après mes mesures, le fusible a clairement perdu sa fonction et se comporte désormais comme une résistance sur la ligne. Cette résistance varie toutefois selon l'état de la panne : elle augmentera progressivement sous l'effet de la contrainte thermique.

<!-- slot:diagram -->

Le vrai problème est l'effondrement de la tension de la ligne d'alimentation du capteur à cause de cette augmentation de résistance. Dans les sources, des modifications comme le tirage d'une piste depuis l'alimentation du capteur IR vers celle du capteur Hall ont été faites pour cette raison, mais elles sont inutiles. Cet article décrit une solution plus propre : ponter ce fusible dégradé. Circuit sous tension, j'ai mesuré une chute de 30 mV aux bornes du fusible (prudence ici, un mauvais contact des pointes de touche peut provoquer un court-circuit) ; si la résistance du fusible avait été plus élevée, cette chute aurait été plus importante et la tension d'alimentation du capteur se serait effondrée. Le point le plus important est qu'à cause de ce fusible défectueux, le courant de fonctionnement du capteur Allegro que j'ai monté étant plus élevé, la tension de la ligne baissera encore davantage et le nouveau capteur fonctionnera lui aussi de façon instable. Un simple remplacement du capteur ne suffit donc pas ; pour que la ligne d'alimentation soit stable, le pontage du fusible est indispensable.

Ponter un fusible peut sembler dangereux. Le rôle de ce fusible est de protéger la ligne 3,3 V en cas de court-circuit sur la carte capteur ou sur la nappe FFC qui la relie à la carte mère ; c'est donc une protection qui ne devrait jamais intervenir sans dommage physique sur la carte capteur (nappe écrasée, pont de soudure, contact avec un liquide, etc.). Même dans ce cas, la protection reste assurée, car les régulateurs de la partie alimentation disposent de leur propre protection contre les surintensités pour la ligne 3,3 V. Cependant, le seuil de protection du régulateur étant de l'ordre de l'ampère, un court-circuit partiel restant sous ce seuil peut faire chauffer la nappe et les pistes fines ; qui souhaite éliminer complètement ce risque peut poser un fusible neuf de calibre adapté au lieu de le ponter. Il faut aussi noter que la protection contre les courts-circuits mentionnée dans la fiche technique du capteur Allegro concerne la broche de sortie du capteur : elle protège le transistor de sortie et non la ligne d'alimentation. La sécurité du pontage repose donc sur la protection du régulateur, et non sur celle-ci. Comme cet article présente une solution complète, je n'ai pas jugé utile d'aborder d'autres symptômes ni des solutions alternatives. Si vous ne pouvez pas appliquer les opérations décrites ici et cherchez une solution plus simple, vous pouvez essayer quelques solutions simples mentionnées dans les liens de la bibliographie après les avoir lus attentivement.

J'ai utilisé l'Allegro A1126 comme nouveau capteur à effet Hall. J'ai choisi ce composant parce que c'était celui que je pouvais obtenir le plus rapidement et le plus facilement ; un autre capteur adapté peut aussi être choisi en comparant sa fiche technique à celle du capteur d'origine. L'Allegro A1126 est un composant de qualité automobile, thermiquement bien plus robuste que le capteur d'origine, et il dispose, comme indiqué plus haut, d'une sortie protégée contre les courts-circuits. Sa différence la plus marquante avec le capteur Toshiba est sa façon de consommer le courant. Le capteur Toshiba ne consomme pas de courant en continu ; comme l'indique sa fiche technique, son circuit interne consomme le courant par impulsions périodiques. La valeur de 1,2 mA donnée pour 3,3 V est la valeur de crête de ces impulsions, tandis que le courant moyen est donné dans la fiche technique à 12,8 µA typique. Avec le capteur d'origine en place, j'ai mesuré une chute de 30 mV aux bornes du fusible ; si 1,2 mA était consommé en continu, la chute aux bornes de 260 Ω serait de 312 mV. Si je calcule le courant à partir de ces deux mesures, j'obtiens 30 mV / 260 Ω ≈ 115 µA, ce qui est nettement supérieur à la valeur de la fiche technique. À mon avis, la raison est que j'ai mesuré les 260 Ω carte hors tension et les 30 mV carte sous tension ; la résistance d'un fusible dégradé ne reste pas constante, et d'autres charges que le capteur peuvent aussi être alimentées par le fusible. Ce calcul ne donne donc pas une valeur de courant exacte, mais il montre dans tous les cas que le capteur ne consomme pas 1,2 mA en continu. Le capteur Allegro, lui, est un capteur stabilisé par découpage (chopper) et consomme le courant en continu. Sa fiche technique indique un courant d'alimentation maximal de 4 mA, mais cette valeur correspond à une alimentation de 12 V ; d'après les graphiques de la fiche technique, le courant typique vers 3 V est d'environ 2,1 mA écran ouvert (capteur à l'état off) et d'environ 2,6 mA écran rabattu (capteur à l'état on), et ces valeurs varient peu avec la température. Avec le même fusible dégradé, même dans le cas le plus favorable, la chute aux bornes du fusible sera de 2 mA × 260 Ω ≈ 0,52 V, il arrivera donc environ 2,78 V au capteur, ce qui est inférieur à sa tension d'alimentation minimale de 3 V. Si l'on calcule avec 4 mA, la chute monte à 1,04 V et il arrive environ 2,26 V au capteur. Vu dans l'autre sens, la marge de 0,3 V entre 3,3 V et 3 V ne suffit, avec un fusible de 260 Ω, que jusqu'à 0,3 V / 260 Ω ≈ 1,15 mA ; même le courant typique du capteur est presque le double, et cette limite baissera encore à mesure que la résistance du fusible augmentera sous l'effet de la contrainte thermique (le capteur d'origine pouvait tolérer le fusible dégradé un certain temps car il fonctionne jusqu'à 2,3 V ; l'Allegro n'a pas cette marge). Par conséquent, le nouveau capteur ne peut pas fonctionner de façon stable sans pontage du fusible.

La température sera bien plus élevée lorsque l'ordinateur est en charge, mais les données de la fiche technique du capteur Toshiba d'origine dans les conditions nominales sont les suivantes :

Tableau indiquant le besoin de 1,2 mA sous 3,3 V du capteur Toshiba :

<img alt="Consommation du Toshiba TCS40DLR" src="https://github.com/user-attachments/assets/2728d3a7-d420-4dde-bd3e-52f6d03ddd70" loading="lazy" />

Les données de la fiche technique du capteur Allegro sont les suivantes :

Tableau indiquant la tension d'alimentation minimale, la valeur maximale de la limitation de courant et le courant d'alimentation en fonctionnement du capteur Allegro :

<img alt="Caractéristiques électriques de l'Allegro A1126" src="https://github.com/user-attachments/assets/4565e1dc-3f7f-47f6-b414-031f3b0ae486" loading="lazy" />

Extrait de la description de la fiche technique du capteur Allegro concernant la protection contre les surintensités :

<img alt="Texte de description de la fiche technique de l'Allegro A1126" src="https://github.com/user-attachments/assets/af264158-5024-42a5-87cf-1398ab47dae9" loading="lazy" />

Tableau indiquant la plage de température de fonctionnement du capteur Allegro :

<img alt="Plage de température de fonctionnement de l'Allegro A1126" src="https://github.com/user-attachments/assets/1a727310-dff8-43d0-9b88-8aa4e556ccbe" loading="lazy" />

On voit que la tension d'alimentation minimale du capteur Allegro est de 3 V. La ligne d'alimentation du capteur doit donc impérativement être stable ; le fusible défectueux (ou celui qui se dégradera inévitablement avec le temps sous l'effet de la contrainte thermique) doit donc absolument être ponté (un composant neuf sans tenue aux hautes températures se dégraderait de la même façon) afin que la tension de la ligne ne s'effondre jamais (la marge de chute de tension maximale n'est déjà que de 0,3 V). De plus, comme l'indique la description de la fiche technique, il existe une limitation de courant de 60 mA. Cette limite concerne le courant de sortie du capteur : en cas de court-circuit sur la ligne de sortie qui va vers l'EC, la sortie du capteur se protégera elle-même. Comme on le voit, la limite haute de température de fonctionnement du capteur Allegro est de 150 °C, soit 65 °C de plus que la limite haute de 85 °C du capteur d'origine.

Les broches du capteur d'origine et du nouveau capteur sont entièrement compatibles : l'ancien peut être retiré et le nouveau soudé directement à sa place ; le capteur Toshiba est en boîtier SOT-23F, le capteur Allegro en boîtier SOT-23W, et les deux boîtiers sont compatibles entre eux.

Brochage du capteur Toshiba :

<img alt="Brochage du Toshiba TCS40DLR" src="https://github.com/user-attachments/assets/78919efa-1adc-40e4-9c5b-60211b4ee484" loading="lazy" />

Brochage du capteur Allegro :

<img alt="Brochage de l'Allegro A1126" src="https://github.com/user-attachments/assets/b57c2697-5b96-42e7-849d-b27661cbcc0e" loading="lazy" />

Pour accéder à la carte qui porte le capteur, on peut suivre les étapes du manuel de maintenance HP :

Image montrant tous les câbles à débrancher d'abord pour pouvoir retirer la carte mère :

<img alt="Câbles à débrancher avant le démontage de la carte mère" src="https://github.com/user-attachments/assets/bfaacb83-548e-4ca1-b132-b8ab5a3ff457" loading="lazy" />

Image montrant le démontage de la carte mère :

<img alt="Démontage de la carte mère" src="https://github.com/user-attachments/assets/4f52088a-cd33-4b4f-aa14-c7c042a5c140" loading="lazy" />

Image montrant le démontage de la carte qui porte le capteur Hall :

<img alt="Démontage de la carte du capteur Hall" src="https://github.com/user-attachments/assets/6237f31e-8dce-45ea-9878-38d4f6b2ae4d" loading="lazy" />

Comme on le voit, il faut retirer toute la carte mère pour accéder à la carte portant le capteur à effet Hall. Pour toutes les étapes jusqu'ici, il faut consulter attentivement le manuel de maintenance et de service HP. Le lien se trouve dans la bibliographie.

Carte du capteur Hall (côté capteur IR) :

<img alt="Carte du capteur Hall, côté capteur IR" src="https://github.com/user-attachments/assets/22240520-363c-4405-bb39-cab0ff47f7e1" loading="lazy" />

Carte du capteur Hall (côté capteur Hall) :

<img alt="Carte du capteur Hall, côté capteur Hall" src="https://github.com/user-attachments/assets/0b367bbf-e471-4a2d-8a5c-6cf2ab95c79f" loading="lazy" />

Les images de la carte capteur sont visibles ci-dessus ; des versions en plus haute résolution sont accessibles via les liens donnés plus bas.

Gros plan de la carte du capteur Hall (côté capteur Hall) :

<img alt="Gros plan de la carte du capteur Hall" src="https://github.com/user-attachments/assets/7465b064-9eb6-45aa-98ec-f5dcc1c6e522" loading="lazy" />

Le capteur Toshiba peut être retiré avec une station à air chaud ou un fer à souder, et le capteur Allegro monté directement :

Carte du capteur Hall (côté capteur Hall) après remplacement par l'A1126 :

<img alt="Carte du capteur Hall avec l'A1126 monté" src="https://github.com/user-attachments/assets/3c141737-f8c9-4d9d-97e5-86d09733c698" loading="lazy" />

Comme on le voit, deux condensateurs se trouvent tout près du capteur ; leurs boîtiers étant minuscules, il sera difficile de les ressouder s'ils se détachent par accident. En outre, si l'on utilise de l'air chaud, le connecteur JIR2 peut fondre ou être endommagé par la chaleur. C'est pourquoi, avant l'opération, il faut protéger les abords du capteur et le connecteur exposé avec du ruban Kapton. Après le remplacement, une ou deux couches de ruban Kapton peuvent être appliquées sur le capteur pour le renforcer mécaniquement. Comme mesure supplémentaire, on peut aussi réaliser un bloc isolant fin en plaçant du ruban téflon entre les couches de Kapton ; je l'ai essayé, ce bloc ne transmet presque pas la chaleur d'une face à l'autre. Ce bloc réduit toutefois seulement la chaleur qui atteint le capteur par le dessus ; il ne peut pas bloquer celle qui lui parvient par les pistes de cuivre et les broches de la carte. La tenue en température du capteur Allegro étant déjà suffisante, ce n'est pas nécessaire pour lui ; cela peut servir de protection supplémentaire simple pour ceux qui gardent le capteur d'origine, ou pour le fusible neuf ou la résistance 0 Ω posés à la place de FU6 (s'il est appliqué sur FU6, vérifier qu'il n'empêche pas le dissipateur de bien se plaquer). Le bloc doit impérativement rester fin : trop épais, il fait une bosse entre la carte capteur et la carte mère et exerce une pression sur la carte. Le travail sur la carte capteur est terminé.

Pour intervenir sur le fusible en question, il faut remettre la carte capteur en place, remonter la carte mère, puis démonter les caloducs en cuivre. Le fusible FU6 est visible sans démonter les caloducs et les mesures de résistance, de continuité et de tension nécessaires sont possibles, mais pour travailler dessus, le démontage du dissipateur est obligatoire. Après avoir retiré les vis du dissipateur, il faut le soulever délicatement à la verticale ; le mastic thermique ne doit pas être touché s'il est encore souple (s'il est sec et cassant, il faut le remplacer). Le bloc de refroidissement ayant été retiré, la pâte thermique doit obligatoirement être renouvelée, et lors du remontage des caloducs en cuivre, les vis doivent être serrées dans l'ordre indiqué.

Le fusible porte la référence FU6 et se trouve juste à côté du connecteur JIR1, par lequel la carte portant les capteurs Hall et IR se branche sur la carte mère.

<!-- slot:variant -->

Vue rapprochée du fusible FU6 :

<img alt="Vue rapprochée du fusible FU6" src="https://github.com/user-attachments/assets/79d82752-efc3-4f26-b131-cfec5d1c2114" loading="lazy" />

Vue d'ensemble du fusible FU6 :

<img alt="Position de FU6 par rapport au dissipateur" src="https://github.com/user-attachments/assets/30dde8d7-a056-44ac-bcf5-48bd6083d47e" loading="lazy" />

Vue très rapprochée du fusible FU6 :

<img alt="Vue très rapprochée du fusible FU6" src="https://github.com/user-attachments/assets/d0c24470-7b7c-405b-a397-3424e1f06495" loading="lazy" />

Je n'ai trouvé aucune donnée sur la valeur du fusible d'origine. Les options pour FU6, par ordre de priorité, sont :

1. Un nouveau fusible CMS dans un boîtier adapté (je pense qu'il peut s'agir d'environ 100-200 mA, c'est ma propre estimation),
2. À défaut, une résistance de 0 Ω dans un boîtier adapté,
3. Si aucun des deux n'est disponible, un pontage avec un pont de soudure.

Cet ordre est établi du point de vue de la protection ; seul un nouveau fusible conserve la protection contre les courts-circuits, une résistance de 0 Ω n'apportant par rapport à un pont qu'une connexion plus propre. Je pense toutefois qu'un nouveau fusible ou une résistance de 0 Ω subira la même contrainte thermique au même endroit et pourra se dégrader de façon similaire avec le temps ; c'est pourquoi, sur mon propre ordinateur, j'ai retiré le fusible et l'ai ponté avec un pont de soudure.

Vue rapprochée des pastilles après retrait du fusible FU6 :

<img alt="Pastilles après retrait de FU6" src="https://github.com/user-attachments/assets/3182a871-0657-4c5b-b8e4-51107a93122b" loading="lazy" />

Après avoir retiré le composant, j'ai ponté FU6 avec un pont de soudure et, en contrôlant au multimètre (extrême prudence carte sous tension), j'ai vérifié que la ligne 3,3 V arrivait correctement à la broche du connecteur.

Fusible FU6 ponté avec un pont de soudure :

<img alt="FU6 ponté par un pont de soudure" src="https://github.com/user-attachments/assets/4c2260ed-0f74-4f58-9619-de3497ee7953" loading="lazy" />

Ce contrôle doit aussi être fait carte hors tension : un test de continuité entre la pastille du fusible la plus proche du connecteur et les broches du connecteur permet de déterminer exactement quelle broche doit porter le 3,3 V. Après toutes les soudures, la solidité des soudures doit impérativement être vérifiée par un test de continuité.

<!-- slot:checklist -->

---

## 4. Bibliographie

1. **[Reddit: HP Victus 16 Hall Effect Sensor Megathread](https://www.reddit.com/r/HPVictus/comments/1pzcl91/victus_16_hall_effect_sensor_megathread_laptop/)**
   Auteur : [RaguTom](https://www.reddit.com/user/RaguTom/)

2. **[BADCAPS: HP Victus 16 Hall Effect Sensor Problem](https://www.badcaps.net/forum/troubleshooting-hardware-devices-and-electronics-theory/troubleshooting-laptops-tablets-and-mobile-devices/3822460-hp-victus-16-hall-effect-sensor-problem)**
   Auteur : [mitchw](https://www.badcaps.net/member/199143-mitchw)

3. **[Maintenance and Service Guide Victus by HP 16.1 inch](https://kaas.hpcloud.hp.com/pdf-public/pdf_7911438_en-US-1.pdf)**

4. **[Toshiba TCS40DLR Datasheet](https://toshiba.semicon-storage.com/info/TCS40DLR_datasheet_en_20150403.pdf?did=30105&prodName=TCS40DLR)**

5. **[Allegro A1126 Datasheet](https://www.allegromicro.com/~/media/Files/Datasheets/A1126-Datasheet.ashx)**

---

## 5. Images supplémentaires

**[Cliquez ici pour le dossier Google Drive](https://drive.google.com/drive/folders/1yIsKV0Ez4vL3xuzYP01oauqGa7uJhQD5?usp=sharing)**

## **Buğra**
