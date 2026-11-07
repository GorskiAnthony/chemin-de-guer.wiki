# Décisions techniques

Historique des choix structurants du projet et de leur raison d'être. Le détail complet du périmètre et des exigences reste dans le [cahier des charges](https://github.com/GorskiAnthony/chemin-de-guer/blob/main/docs/cahier-des-charges.html) : cette page explique le "pourquoi" derrière certains choix.

## Nom du projet : Chemin de Guer

Deux noms ont été envisagés : "git checkout torah" (clin d'œil à la culture développeur) et "Chemin de Guer" (guer, גר : converti, en hébreu). Le second a été retenu parce qu'il nomme directement la démarche racontée par le blog, plutôt qu'un simple jeu de mots.

## Java/Spring Boot et Angular plutôt qu'une stack plus rapide à mettre en œuvre

Le projet a un objectif pédagogique assumé : apprendre ces deux technologies en profondeur, de bout en bout. Un blog pourrait être construit bien plus vite avec un CMS ou un générateur de site statique, mais ce n'est pas l'objectif ici.

## Mono-repo plutôt que deux dépôts séparés

Un seul dépôt contenant `backend/`, `frontend/` et `docker-compose.yml` simplifie la gestion au quotidien d'un projet personnel porté par une seule personne, sans les contraintes de synchronisation de versions entre plusieurs dépôts.

## PostgreSQL plutôt que MySQL ou une base embarquée

PostgreSQL est la base la plus utilisée avec l'écosystème Spring Boot en production, ce qui en fait un meilleur terrain d'apprentissage qu'une base embarquée comme H2.

## Fermeture automatique pendant Shabbat

Fonctionnalité signature du projet. Les horaires d'entrée et de sortie du Shabbat sont calculés via une API externe (type Hebcal) plutôt que codés en dur, parce qu'ils varient chaque semaine et selon la ville de référence. Voir le [glossaire](Glossaire) pour le vocabulaire associé et le cahier des charges, section 06, pour la spécification complète.

## Licence Apache 2.0 plutôt que MIT

MIT avait été proposée dans une première version du cahier des charges. Apache 2.0 a finalement été retenue pour sa protection explicite contre les brevets, en plus des permissions de réutilisation et de modification déjà présentes dans MIT.

## Aucune ligne de code applicatif écrite par une intelligence artificielle

Choix délibéré du porteur du projet : l'objectif étant d'apprendre, tout le code backend et frontend est écrit par lui. Toute assistance extérieure, y compris par IA, se limite à la revue de sécurité, de performance et de tests. Voir le `CLAUDE.md` à la racine du dépôt pour le détail de cette règle.
