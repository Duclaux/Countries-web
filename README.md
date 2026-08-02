# 🌍 Countries App

Une application React permettant d'explorer les informations sur les pays du monde (drapeaux, capitales, population, région, langues, monnaies, etc.) en utilisant l'API **REST Countries**.

## 📸 Aperçu

> Ajoute ici une capture d'écran de ton application une fois déployée.

## 🚀 Fonctionnalités

- Liste de tous les pays avec leur drapeau
- Recherche d'un pays par nom
- Filtrage par région (Afrique, Amériques, Asie, Europe, Océanie)
- Affichage des détails d'un pays (capitale, population, langues, monnaies, pays frontaliers, etc.)

## 🛠️ Technologies utilisées

- [React.js](https://react.dev/)
- [REST Countries API](https://restcountries.com/)
- CSS / Tailwind / (adapte selon ce que tu utilises réellement)

## 📦 Prérequis

Avant de commencer, assure-toi d'avoir installé sur ta machine :

- [Node.js](https://nodejs.org/) (version 16 ou supérieure recommandée)
- npm (installé avec Node.js) ou [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

## 📥 Installation

### 1. Cloner le projet

```bash
git clone https://github.com/ton-utilisateur/nom-du-repo.git
```

### 2. Se déplacer dans le dossier du projet

```bash
cd nom-du-repo
```

### 3. Installer les dépendances

Avec npm :

```bash
npm install
```

Ou avec yarn :

```bash
yarn install
```

### 4. Démarrer le projet en local

```bash
npm start
```

Ou avec yarn :

```bash
yarn start
```

L'application sera accessible à l'adresse : [http://localhost:3000](http://localhost:3000)

## 🌐 À propos de l'API utilisée

Ce projet utilise l'API publique et gratuite **[REST Countries](https://restcountries.com/)**, qui fournit des informations détaillées sur tous les pays du monde : nom, capitale, région, population, drapeau, langues, monnaies, pays frontaliers, etc.

### Endpoints principaux utilisés

| Endpoint | Description |
|---|---|
| `GET https://restcountries.com/v3.1/all` | Récupère la liste de tous les pays |
| `GET https://restcountries.com/v3.1/name/{name}` | Recherche un pays par son nom |
| `GET https://restcountries.com/v3.1/region/{region}` | Récupère les pays d'une région donnée |
| `GET https://restcountries.com/v3.1/alpha/{code}` | Récupère un pays par son code (ex : `fr`, `us`) |

> ⚠️ Aucune clé API n'est requise pour utiliser REST Countries, ce qui rend l'intégration simple et rapide.

## 📂 Structure du projet (exemple)

```
countries-app/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```

## 📝 Scripts disponibles

| Commande | Description |
|---|---|
| `npm start` | Démarre l'application en mode développement |
| `npm run build` | Génère une version optimisée pour la production |
| `npm test` | Lance les tests |

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésite pas à ouvrir une *issue* ou une *pull request*.

## 📄 Licence

Ce projet est sous licence MIT.