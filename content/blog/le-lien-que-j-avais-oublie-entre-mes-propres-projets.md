---
title: "Le lien que j'avais oublié entre mes propres projets"
description: "Plotline génère les vidéos de Sassify. Pas pour optimiser quoi que ce soit : parce que le pipeline existait déjà."
slug: le-lien-que-j-avais-oublie-entre-mes-propres-projets
date: 2026-11-30
tag: Décisions
pilier: decisions
type: specifique
hookVideo: "Tu penses aussi au SEO entre tes propres sites ?"
statut: brouillon
---

## Le lien que j'avais oublié entre mes propres projets

Construire plusieurs produits en parallèle ne crée pas automatiquement une synergie entre eux. La plupart du temps, chaque projet reste dans sa case, et personne ne pense à les faire travailler ensemble.

En septembre 2026, j'avais un problème concret sur Sassify : transformer des articles en courtes vidéos. Pas un problème urgent, mais réel. La question évidente aurait été d'évaluer des outils, de tester des APIs, de construire quelque chose de nouveau. C'est ce que j'aurais fait il y a un an.

Sauf que Plotline, un autre produit du portefeuille, avait déjà un pipeline vidéo en production. Des fournisseurs intégrés, une logique de génération, une gestion des coûts. Tout ce que j'aurais dû reconstruire de zéro.

La décision a été d'ouvrir un point d'entrée externe dans Plotline, protégé par une clé partagée plutôt que par un compte utilisateur, pour que Sassify puisse déclencher des générations sans passer par l'interface produit. Une brique d'infrastructure interne plutôt qu'un second outil.

Cette approche a une limite réelle : elle ne tient que parce que les 2 projets appartiennent au même dépôt de décisions et que je connais l'intérieur de chacun. Pour quelqu'un qui ne gère pas les 2 côtés, le couplage serait une dépendance fragile, pas un avantage.

Le résultat concret : en octobre 2026, les vidéos d'articles de Sassify sont produites par Plotline en mode faceless, avec une voix clonée, sans modèle de génération vidéo tiers. Plus fiable que la première approche avec un personnage inventé à l'écran, beaucoup moins cher, et le texte dit est exactement le texte écrit. Plotline n'est plus uniquement l'outil final pour créer des influenceurs virtuels : c'est aussi une infrastructure réutilisable entre les projets.

Ce qui m'a frappé, c'est que le lien évident entre 2 projets que je construisais simultanément m'était passé sous le nez pendant des semaines. J'avais réfléchi à Plotline comme à un produit autonome, et à Sassify comme à un besoin séparé. La bonne question n'était pas "comment résoudre ce problème" mais "est-ce que je l'ai déjà résolu ailleurs".

Un portefeuille de projets crée de la valeur quand les briques se parlent, pas quand chaque produit s'ignore.