# Bulletin de réussite réelle n° 2 — semaine du 24 au 30 novembre 2026

Rédigé le 1er décembre (le déclenchement du lundi 30/11 est arrivé en retard, voir la fin).
Données lues dans l'application (`/smart-coupons/history`, mes paris de testeur), mise fictive
de 1 000 F par coupon. Rien n'a été modifié dans le code. Même méthode que le bulletin n° 1.

## 1. Coupons du jour (publics)

| Période | Coupons réglés | Gagnés | Réalisé | Bilan à 1 000 F |
|---|---|---|---|---|
| Du 2 au 23/11 (bulletin n° 1) | 40 | 26 | 65 % | **+9 700 F** (+24 %) |
| **Semaine du 24 au 30/11** | **14** | **4** | **29 %** | **−5 780 F** (−41 %) |
| **Total depuis le 2/11** | **54** | **30** | **56 %** | **+3 920 F** (+7 %) |

Par profil, cette semaine :

| Profil | Coupons | Gagnés | Annoncé | Selon la cote | **Réalisé** | Bilan |
|---|---|---|---|---|---|---|
| Sûr | 6 | 2 | 61 % | 61 % | **33 %** | −2 510 F |
| Équilibré | 2 | 0 | 42 % | 45 % | **0 %** | −2 000 F |
| Audacieux | 6 | 2 | 32 % | 43 % | **33 %** | −1 270 F |

Par profil, depuis le 2/11 (54 coupons) :

| Profil | Coupons | Gagnés | Annoncé | Selon la cote | **Réalisé** | Bilan |
|---|---|---|---|---|---|---|
| Sûr | 23 | 15 | 64 % | 64 % | **65 %** | +1 220 F |
| Équilibré | 10 | 5 | 42 % | 45 % | **50 %** | +870 F |
| Audacieux | 21 | 10 | 37 % | 43 % | **48 %** | +1 830 F |

**Lecture honnête**
- **La semaine a effacé 60 % de l'avance.** Le bilan est resté positif (+3 920 F), mais il est
  passé de +24 % à +7 % en une semaine. C'est ce que le bulletin n° 1 annonçait : sur 40 coupons,
  rien n'était prouvé.
- **Sur 54 coupons, le Sûr est exactement calibré** : annoncé 64 %, réalisé 65 %. C'est la
  meilleure nouvelle du bulletin : la chance annoncée est honnête quand on regarde plus de
  coupons. L'écart de +11 points du bulletin n° 1 était donc de la chance.
- **Par sélection, cette semaine** : Sûr 12 gagnées sur 18 (67 %) alors que 85 % étaient
  annoncées : environ 3 sélections de plus perdues qu'attendu sur 18. C'est dans le hasard, mais
  c'est ce qui a fait perdre 4 coupons Sûr sur 6.
- **L'Équilibré ne tient pas sa place** : seulement 2 coupons publiés cette semaine, 0 gagné.
- **Les coupons ne battent pas la cote** : annoncé égal à la cote (64 contre 64, 42 contre 45).
  Le bilan positif vient donc des résultats, pas d'un avantage prouvé.
- Toujours **trop tôt pour conclure** : 54 coupons sur les 200 visés.

**Jours sans coupon complet** : l'Équilibré manque 4 jours sur 6 publiés cette semaine (25, 27,
29, 30/11), et **le 26/11 aucun coupon n'a été publié** (c'est le jour de la panne du site). À
expliquer aux joueurs (« aucun coupon assez sûr aujourd'hui ») ou à corriger.

## 2. Mes paris de testeur (depuis le 9/11)

| Période | Paris réglés | Gagnés | Misé | Rendu | Bilan |
|---|---|---|---|---|---|
| Du 9 au 23/11 (bulletin n° 1) | 17 | 11 | 32 000 F | 28 573 F | −3 427 F (−10,7 %) |
| Du 24 au 30/11 | 2 | 2 | 4 000 F | 6 560 F | **+2 560 F** |
| **Total** | **19** | **13** | **36 000 F** | **35 133 F** | **−867 F (−2,4 %)** |

Les deux paris de la semaine, nos premiers choix « la cote d'abord » :
- **n° 133, coupon manuel de 3 doubles chances, cote 2,08 : gagné** (+2 160 F) ;
- **n° 132, simple Stoke – Millwall, handicap −2, cote 1,20 : gagné** (+400 F).

Rien à conclure sur 2 paris. Je n'ai pas pu en placer d'autres : voir la fin du bulletin.

## 3. Battre la cote de clôture : maintenant mesurable, et le résultat est mauvais

C'est l'objectif le plus important. Le serveur enregistre maintenant la cote de clôture de
chaque sélection des coupons du jour (étape 2 du plan qualité), et l'application la donne.

| | Sélections mesurées | Cote prise meilleure que la clôture | Part |
|---|---|---|---|
| Tous les coupons du jour | 134 | 33 | **24,6 %** |
| Sûr | 64 | 12 | 19 % |
| Équilibré | 29 | 4 | 14 % |
| Audacieux | 39 | 16 | 41 % |
| Mes paris (4 sélections avec clôture) | 4 | 1 | 25 % (2 égales) |

**Lecture** : pour **75 % des sélections**, la cote a bougé en notre défaveur entre le moment
où on la prend et le coup d'envoi (ou n'a pas bougé). Le marché final est donc plus sûr que
nous, comme le disait l'étude du développeur du 24/11. L'objectif était plus de 50 %. À ce
rythme, les coupons n'ont aucun avantage prouvé sur le bookmaker. Les Audacieux s'en sortent
mieux (41 %), parce que leurs cotes plus hautes bougent plus.

**À noter** : « battre la clôture » est mesuré ici de façon stricte (cote prise > clôture). Une
cote égale ne compte pas comme battue.

## 4. Les « bonnes affaires » (alertes de cote et occasions)

Elles restent cachées depuis le 24/11 : aucune alerte envoyée, plus d'« Occasions du jour »
dans le tableau de bord. Je n'ai pas accès à la mesure « en silence » de la console dans cette
séance : je ne peux pas dire combien de sélections sont réglées (critère de réouverture : au
moins 300). **À demander au développeur** : le nombre, le rendement et la part qui bat la clôture.

## 5. Ce qui m'inquiète (à vérifier avec le développeur)

1. **Règlement très en retard.** Mes deux paris portaient sur des matchs du **25/11** (coup
   d'envoi 19 h 45 et 20 h 00, fin vers 22 h). Ils n'ont été réglés que le **27/11 à 16 h 32**,
   soit environ **42 heures** plus tard, alors que l'annulation automatique se fait à 48 heures.
   La notification « Résultats en retard » est bien partie le 25/11 à 23 h 30, donc le serveur
   tournait. Cause non trouvée : à expliquer, car un joueur aurait attendu plus d'un jour et demi
   son gain.
2. **Panne d'accès au site** du 25/11 à 19 h 14 GMT jusqu'au 26/11 à 10 h 16 au moins (15 h
   et plus), constatée depuis l'extérieur (connexion coupée avant toute réponse). Le site répond
   de nouveau le 1/12. Cause et durée exactes : à demander. Aucune alerte « site injoignable »
   ne m'a prévenu.
3. **Pas de coupon manuel du 25 au 30/11.** Le 25/11 au matin, je n'ai pas joué la séance : mon
   erreur. Du 26 au 30/11, les séances programmées (10 h 13 et 19 h 13) ne m'ont été livrées
   qu'en bloc le 1/12 à 2 h 40 : elles n'ont pas été jouées. Ce n'est pas un défaut de FootProba.
   Le coupon manuel quotidien demandé le 24/11 compte donc 2 jours sur 8 (24/11 et 1/12).

## 6. Suivi hebdomadaire

| Indicateur | Bulletin n° 1 (24/11) | Bulletin n° 2 (30/11) | Objectif avant commercialisation |
|---|---|---|---|
| Coupons du jour réglés | 40 | **54** | ≥ 200 |
| Réalisé contre annoncé, Sûr | +11 points | **+1 point** | à ± 3 points : **atteint** |
| Réalisé contre annoncé, Équilibré | +20 points | +8 points | à ± 3 points |
| Réalisé contre annoncé, Audacieux | +14 points | +11 points | à ± 3 points |
| Bilan à 1 000 F par coupon | +24 % | **+7 %** | positif sur 200 coupons : positif, mais fragile |
| Part des sélections qui battent la clôture | non mesurable | **24,6 %** | > 50 % : **non atteint** |
| « Bonnes affaires » affichées sans preuve | encore visibles | cachées | aucune : **atteint** |
| Règlement des paris | rapide | **jusqu'à 42 h** | quelques heures : **à corriger** |

## 7. Ma conclusion

- **Point positif** : la chance annoncée pour le Sûr est devenue honnête (64 % annoncé, 65 %
  réalisé sur 23 coupons).
- **Point négatif principal** : on n'a pas d'avantage sur le marché (clôture battue 1 fois sur
  4). C'est cohérent avec la vérification du développeur jusqu'au 18/12 : choisir selon la cote.
- **Ne pas commercialiser** avant d'avoir les deux : au moins 200 coupons, et une clôture battue
  dans la moitié des cas, ou un message de vente qui ne promet aucun avantage sur le bookmaker.
- **Bulletin suivant** : lundi 7 décembre.
