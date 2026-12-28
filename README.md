# When Did I Last…?

Application mobile pour suivre la dernière fois qu'une tâche a été faite.

> **Statut : projet en cours d'initialisation.** La structure est en place, les fonctionnalités ne sont pas encore implémentées.

## Fonctionnalités prévues

- Ajouter des tâches récurrentes, avec des modèles de départ
- Tableau de bord indiquant le temps écoulé depuis la dernière fois
- Niveau d'urgence qui évolue avec le temps (« decay »)
- Historique de chaque tâche
- Écran d'accueil pour les nouveaux utilisateurs

## Stack

| Partie | Technologies |
|---|---|
| Mobile | Expo 54, React Native, TypeScript |
| Backend | Node.js, Express 5, TypeScript, Zod |
| Base de données | SQLite avec Prisma |

## Structure

```
client/src/   api, components, constants, hooks, navigation, screens, store, types, utils
server/src/   config, controllers, middlewares, routes, services
server/prisma/  schéma de la base
```

## Installation

Prérequis : Node.js et Expo Go (ou un émulateur).

```bash
git clone https://github.com/Ahmed-Abdrebbi/when-did-i-last.git
cd when-did-i-last/client
npm install
npx expo start
```

L'application affiche pour l'instant l'écran par défaut d'Expo. Le serveur n'a pas encore de code à lancer.

## Auteur

Ahmed Abdrebbi
