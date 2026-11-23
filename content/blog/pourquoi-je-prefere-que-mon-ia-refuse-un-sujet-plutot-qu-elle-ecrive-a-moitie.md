---
title: "Pourquoi je préfère que mon IA refuse un sujet plutôt qu'elle écrive à moitié"
description: "Un système d'IA qui refuse d'écrire vaut mieux qu'un qui produit un article approximatif : voici pourquoi j'ai choisi de cadrer le mien pour qu'il dise non."
slug: pourquoi-je-prefere-que-mon-ia-refuse-un-sujet-plutot-qu-elle-ecrive-a-moitie
date: 2026-11-23
tag: Process
pilier: process
type: specifique
hookVideo: "Comment tu empêches une IA d'écrire n'importe quoi à ta place ?"
statut: brouillon
---

La plupart des gens qui utilisent l'IA pour écrire du contenu cherchent à l'empêcher de refuser. Moi, j'ai construit le mien pour qu'il refuse souvent, et clairement.

Sassify a maintenant 6 projets actifs, chacun avec sa propre mémoire narrative. Ces fichiers alimentent un système qui rédige les articles de ce blog. Dès le départ, j'ai posé des règles strictes : ne jamais inventer un chiffre, ne jamais nommer un client, ne jamais détailler un incident technique de façon exploitable. Si un sujet demandé viole une de ces règles quelle que soit l'angle, le système ne rédige rien. Il répond juste : voilà pourquoi c'est impossible.

Le problème avec un système permissif, c'est qu'il ne refuse pas, il contourne. Il remplace un fait précis par une formule vague. Il transforme un chiffre réel en « plusieurs » ou « un certain nombre de ». Il garde la forme d'un article de fond en vidant exactement ce qui en faisait l'intérêt. Et si je ne relis pas attentivement, je publie quelque chose qui ressemble à un article honnête sans en être un.

Skinalyze en est un bon exemple concret. Les vagues de prospection sur les départements franciliens ont produit beaucoup de données : taux d'ouverture, clics humains vs automatiques, nombre de contacts dans les workflows, comportement de la cliente pilote. Ces chiffres ont leur source dans les fichiers du projet : exports Brevo, base de données, logs serveur, avec des dates précises. Ils peuvent être cités dans un article. D'autres informations du même projet n'ont pas de source vérifiable identifiée : un système qui écrit à moitié va les mélanger, en choisir quelques-uns, compléter le reste par inférence. Le résultat paraît solide et ne l'est pas.

La seule limite réelle de cette approche : elle suppose que les fichiers sources soient eux-mêmes bien tenus. Quand une information manque ou est marquée « à vérifier », le système peut soit bloquer, soit travailler sur ce qu'il a. J'ai choisi de le faire bloquer. Ça veut dire que certains sujets que je voudrais aborder restent en attente, le temps que la documentation soit complète.

Ce que ça donne en pratique : un article refusé ne me coûte rien. Un article publié avec des approximations me coûte de la crédibilité, et parfois quelque chose de plus concret : une promesse implicite sur un produit, un chiffre invérifiable présenté comme fait, une expérience terrain déformée en récit propre. Le refus est une information utile, pas un échec du système.

Je préfère un système qui sait ce qu'il ne sait pas.