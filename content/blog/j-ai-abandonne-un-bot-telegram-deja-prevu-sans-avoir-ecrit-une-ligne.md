---
title: "J'ai abandonné un bot Telegram déjà prévu, sans avoir écrit une ligne"
description: "Annuler une fonctionnalité avant d'écrire la moindre ligne, c'est souvent la décision la plus propre qu'on puisse prendre."
slug: j-ai-abandonne-un-bot-telegram-deja-prevu-sans-avoir-ecrit-une-ligne
date: 2026-12-14
tag: Process
pilier: process
type: specifique
hookVideo: "Pourquoi as-tu annulé un projet avant même de le commencer ?"
statut: brouillon
---

Annuler une décision avant d'avoir écrit une seule ligne de code, ce n'est pas renoncer : c'est reconnaître qu'une décision antérieure a rendu la nouvelle inutile. Sur Plotline, j'avais prévu un bot Telegram dès le cadrage initial. Il devait servir à valider chaque contenu avant publication, depuis mon téléphone, sans avoir à ouvrir l'application. La règle fondatrice du produit est qu'aucune publication ne peut partir sans validation humaine explicite. Telegram était censé être le canal qui rendait cette règle praticable au quotidien.

Je n'ai jamais ouvert un fichier pour commencer à l'écrire.

## Ce qui s'est passé

En construisant le flux de publication dans l'application, j'avais mis en place un statut PENDING, un bouton Valider, et un statut Publier. Soit exactement ce que le bot Telegram devait faire, dans le même ordre, avec le même objectif. La seule différence : ça vivait dans l'interface produit plutôt que dans une conversation Telegram.

Quand j'ai regardé les deux côte à côte, la conclusion était immédiate. Le flux dans l'application couvrait déjà le besoin. Ajouter Telegram, c'était ajouter une dépendance externe, un service à maintenir, une surface d'authentification supplémentaire, et une expérience divisée entre deux endroits, pour un résultat identique.

La vraie exception à ce raisonnement : si l'application avait été inutilisable depuis un téléphone, Telegram aurait eu un argument. Ce n'était pas le cas.

## Ce que ça coûte de ne pas le faire

Zéro. C'est le point. Aucune ligne écrite, aucune dépendance installée, aucun test à supprimer. La décision a duré le temps de comparer deux flux sur une même page. Le seul travail fait : prendre note que la règle fondatrice (jamais de publication sans validation humaine) tenait toujours, et que c'est ça qui comptait, pas le canal qui la rendait opérante.

La règle est restée. Telegram, non.

## Ce que ça change dans la façon de décider

La plupart du temps, on attend d'avoir construit quelque chose pour décider si ça valait la peine. Ici, la séquence était inversée : construire une partie du produit a rendu une autre partie inutile, avant même qu'elle existe. Ce n'est pas un cas rare. Dès qu'un produit grossit, il arrive régulièrement qu'une décision prise à J dépasse une autre prise à J moins 30.

Le seul réflexe utile : avant de commencer quelque chose de prévu, vérifier si ce qui a été livré depuis ne le rend pas obsolète.

Prévoir quelque chose et décider de ne pas le construire parce que le problème est déjà résolu ailleurs, c'est une décision de conception, pas un abandon.