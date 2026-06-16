# Score PRÉCAUTION — Application SMUR / Urgences

Application web de triage multiorgane basée sur le Score PRÉCAUTION.

## Contenu

- **Score interactif** — coter les 10 systèmes de 0 à 4, résultat en temps réel
- **Glossaire clinique** — 70+ termes organisés par organe, avec recherche et filtres
- **Documentation** — comparaison avec NEWS2/qSOFA/SOFA, contextes d'usage

## Déploiement Vercel (via GitHub)

### 1. Créer le dépôt GitHub

```bash
git init
git add .
git commit -m "Initial commit — Score PRÉCAUTION"
git branch -M main
git remote add origin https://github.com/VOTRE_USER/score-precaution.git
git push -u origin main
```

### 2. Déployer sur Vercel

**Via interface web :**
1. Aller sur [vercel.com](https://vercel.com) → "Add New Project"
2. Importer le dépôt GitHub `score-precaution`
3. Framework : **Other** (site statique)
4. Cliquer "Deploy" → l'URL est disponible en ~30 secondes

**Via CLI Vercel :**
```bash
npm install -g vercel
vercel login
vercel --prod
```

### 3. Mises à jour

```bash
git add .
git commit -m "Mise à jour glossaire"
git push
```
Vercel redéploie automatiquement à chaque push sur `main`.

## Structure

```
precaution/
├── index.html     # Application complète (score + glossaire + documentation)
├── vercel.json    # Configuration Vercel
└── README.md      # Ce fichier
```

## Personnalisation

Le glossaire est dans le tableau `GLOSSARY` dans `index.html`.
Chaque entrée contient : `term`, `organ` (lettre PRÉCAUTION ou "Général"), `cat`, `def`, `tags`.
