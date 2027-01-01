<div align="center">

# Synapse

**Un espace de révision à mémoire active pour l'insertion professionnelle en informatique.**
Fiches, rappel actif, QCM, études de cas et examen blanc, dans un seul fichier HTML.

[![Démo](https://img.shields.io/badge/Démo_en_ligne-ffc24b?style=for-the-badge)](https://samah-boudallaa.github.io/synapse/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Build](https://img.shields.io/badge/build-aucun-34d399)

[Aperçu](#aperçu) · [Fonctionnalités](#fonctionnalités) · [Démarrage](#démarrage-rapide) · [Raccourcis](#raccourcis-clavier) · [Personnalisation](#personnalisation) · [Roadmap](#roadmap)

</div>

---

## Aperçu

Synapse transforme un cours en **parcours actif** : on comprend, on se teste, on corrige ses erreurs, puis on simule l'examen. Chaque question est un « neurone » qui change de couleur à mesure qu'on la maîtrise.

Pas de compte, pas de serveur, pas de build. La progression est enregistrée dans le navigateur.

| | |
|---|---|
| **15 fiches** de séance | **146 questions** à choix multiples |
| **9 études de cas** | **7 parcours** guidés |
| **Examen blanc** de 1 h 30 | **Carte mémoire** interactive |

---

## Fonctionnalités

### Accueil et parcours guidés
- 7 parties thématiques avec leur pourcentage de maîtrise
- 5 étapes par partie : L'essentiel, Mémoriser, Quiz, Correction, Bilan

### Mémoriser
- **Session mémoire** : 12 questions qui privilégient les erreurs ; une question ratée revient
- **Rappel actif** : répondre sans voir les choix, puis s'auto-évaluer
- **Ma carte mémoire** : un point par question, cliquable, coloré selon la maîtrise
- **Fiches** : synthèse des 15 séances

### S'entraîner
- **Études de cas** sous forme de QCM
- **Examen blanc** : 30 QCM et un cas, chronométré, noté sur 20
- **Mode urgence** : 20 questions projetées en classe
- **Défi du jour** : 5 questions, les mêmes toute la journée

### Corriger
- **Mes erreurs** : rejouer les questions ratées, avec explication

### Confort
- Recherche dans les fiches et les questions
- Thème clair / sombre
- Menu latéral avec icônes, adapté au téléphone

---

## Démarrage rapide

```bash
git clone https://github.com/Samah-boudallaa/synapse.git
cd synapse
```

Ouvrir ensuite `index.html` dans le navigateur. Sans connexion, la signature utilise une police de remplacement.

---

## Raccourcis clavier

| Contexte | Touche | Action |
|---|---|---|
| Global | `Ctrl/Cmd + K` | Aller à la recherche |
| QCM (hors examen) | `1` à `4` | Choisir une réponse |
| QCM | `Entrée` | Continuer |
| Rappel actif | `Espace` | Afficher la réponse |

---

## Personnalisation

Les questions sont écrites en texte, une par ligne, dans le script :

```
Question|Bonne réponse|Fausse 1|Fausse 2|Fausse 3|S4 : explication.
```

> La première réponse est la bonne ; l'ordre est mélangé à l'affichage. `S4` rattache la question à la séance 4.

Une étude de cas s'ajoute avec `NC('Titre', 'Énoncé', `questions`)`.

---

## Données et confidentialité

- La progression reste dans le navigateur, sans envoi à un serveur
- Aucun traceur ajouté par la plateforme ; la police de la signature vient de Google Fonts

**Réinitialiser la progression**, via la console :

```js
localStorage.removeItem('sbip')
```

---

## Roadmap

- [ ] Export / import de la progression
- [ ] Mode PWA (installation sur mobile)
- [ ] Plus de questions sur la lettre de motivation et le pitch
- [ ] Reprise d'un examen interrompu

---

## Sources

Contenu de révision basé sur le cours « Projet professionnel et insertion professionnelle en informatique » de la Pr. Oumaima ELBOUZIDI (EST El Kelâa des Sraghna, 2026-2027). Cet outil personnel n'est pas un corrigé officiel.

---

## Auteure

**Samah Boudallaa** · Data Science Student · Data Engineering & AI
[GitHub](https://github.com/Samah-boudallaa) · [LinkedIn](https://www.linkedin.com/in/samah-boudallaa-92409a329)
