# Markdown so 2000

Un éditeur de Markdown au look **années 2000**, avec aperçu HTML en temps réel, sauvegarde locale et une collection de widgets fun : blague du jour, mocktail, recette aléatoire, évènement historique, heure et date en direct.

## ✨ Fonctionnalités

- 📝 Éditeur Markdown “Old School” avec :
  - aperçu HTML en temps réel (Showdown),
  - création, modification et suppression de documents,
  - persistance dans `localStorage`,
  - export en `.md` et import de fichiers Markdown.
- 📂 Liste des documents avec navigation via React Router.
- 🕒 Widgets latéraux :
  - heure en temps réel,
  - date du jour,
  - blague du jour,
  - mocktail aléatoire,
  - recette du jour,
  - évènement historique aléatoire.
- 🎨 UI totalement assumée **style années 2000** (Comic Sans, couleurs flashy, gradients, etc.).

## 🧰 Stack technique

- React (hooks & composants de classe)
- Vite (bootstrapping du projet React)
- React Router (`react-router-dom`)
- Showdown (conversion Markdown → HTML)
- APIs publiques :
  - [Official Joke API](https://official-joke-api.appspot.com)
  - [TheCocktailDB](https://www.thecocktaildb.com)
  - [TheMealDB](https://www.themealdb.com)
  - [History API (MuffinLabs)](https://history.muffinlabs.com)

## 🚀 Installation & lancement

```bash
# Cloner le projet
git clone https://github.com/ton-compte/markdown-so-2000.git
cd markdown-so-2000

# Installer les dépendances
npm install

# Lancer le projet en dev
npm run dev
