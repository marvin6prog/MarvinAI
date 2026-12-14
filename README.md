# monia — Application Mobile Cross-Platform

## Description

Projet de développement d'une application mobile réactive utilisant React Native et Expo. Ce projet est conçu pour être déployé sur iOS, Android et Web avec un codebase unique.

## Technologies principales

### Framework
- **React Native** 0.81.5 — Développement natif hybride
- **Expo SDK** ~54.0.33 — Configuration et gestion de l'application
- **TypeScript** ~5.9.2 — Typage statique pour la robustesse du code

### Navigation et routage
- **@react-navigation/native** ^7.1.8 — Navigation bas-niveau
- **expo-router** ~6.0.23 — Routage basé sur des fichiers
- **@react-navigation/bottom-tabs** ^7.4.0 — Navigation par onglets

### Fonctionnalités natives intégrées
- **expo-image** — Affichage d'images
- **expo-haptics** — Feedback haptique (vibrations)
- **expo-font** — Chargement de polices personnalisées
- **expo-status-bar** — Gestion du status bar
- **expo-system-ui** — Interface système

### Développement et linting
- **ESLint** ^9.25.0 — Vérification qualité du code
- **react-native-safe-area-context** — Gestion des zones de sécurité

## Scripts disponibles

```bash
# Démarrage
npm start        # Lancement du développement local
npm run web      # Compilation pour plateforme Web
npm run android  # Lancement sur Android
npm run ios      # Lancement sur iOS

# Qualité du code
npm run lint     # Analyse statique du code

# Réinitialisation du projet
npm run reset-project   # Remise à zéro complète
```

## Structure du projet

```
monia/
├── app.json              # Configuration de l'application Expo
├── package.json          # Dépendances et scripts Node.js
├── tsconfig.json         # Configuration TypeScript
├── .gitignore            # Fichiers à ignorer par Git
├── app/                  # Routes principales (expo-router)
│   ├── _layout.tsx
│   ├── index.tsx
│   └── ...
├── assets/               # Images, polices, ressources multimédia
├── components/           # Composants React Native réutilisables
├── constants/            # Constantes globales (API keys, couleurs, etc.)
├── hooks/                # Custom hooks React/React Native
└── scripts/              # Scripts de développement/utilitaires
```

## Installation

### Prérequis
- Node.js 18+
- npm ou yarn
- Expo CLI installé globalement (npm install -g expo-cli)

### Initialisation

```bash
# Cloner et installer les dépendances
git clone <URL_DU_REPO>
cd monia
npm install

# Démarrer le projet local
npm start
```

### Lancement sur différentes plateformes

```bash
npm run android   # Android (emulator ou appareil physique via QR)
npm run ios       # iOS (simulator ou appareil physique via QR)
npm run web       # Web (localhost pour développement)
```

## Architecture

L'application utilise expo-router pour une navigation déclarative basée sur des fichiers. Chaque fichier dans le dossier app/ correspond à une route accessible.

### Configuration de l'application

La configuration complète est définie dans app.json :
- Nom et logo de l'application
- Plates-formes cibles (iOS, Android, Web)
- Permissions du système (caméra, localisation, etc.)
- Identifiants package et versioning

## Développement

### Workflow recommandé

1. **Setup initial** — npm install
2. **Lancement local** — npm start puis scan QR code avec Expo Go
3. **Ajout d'une nouvelle route** — Créer app/your-new-screen.tsx
4. **Développement composants** — Dans components/
5. **Tests de qualité** — npm run lint

### Points clés du développement

- Tous les fichiers .tsx dans app/ sont des routes automatiques
- Les composants dans components/ doivent être exportés depuis index.ts pour l'autocomplétion
- Les hooks personnalisés vont dans hooks/
- Les constantes globales (API keys, couleurs) dans constants/

## Liens utiles

- [Documentation Expo](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/home.html)
- [Expo Router Guide](https://expo.github.io/router/)

## Licence

Ce projet est sous licence MIT.

---

Développé par Nkou Tony Marvin — Décembre 2026