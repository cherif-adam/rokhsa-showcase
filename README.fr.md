# Rokhsa

[English](README.md) · **Français**

**Un citoyen suit son dossier de permis de bâtir en ligne, en français, en arabe ou en anglais.**
Il se connecte avec les informations de son reçu, puis voit où en est le dossier, ce qu'il doit faire et la suite.

> Projet de portfolio d'**Adam Cherif**, développeur junior en Tunisie ([LinkedIn](https://www.linkedin.com/in/adam-cherif-dev)). Laravel 13, MySQL, Tailwind CSS.
> La commune est **fictive**, il n'y a **aucun utilisateur réel**, et le site n'est **pas encore en ligne**. Ce n'est pas un service officiel.
>
> **Le code source est privé. Je peux le montrer en entretien ou donner un accès sur demande.**

![Démonstration : accueil, connexion, dossier avec pièces manquantes, le même en arabe, puis la maison qui avance étape par étape jusqu'à sa porte d'entrée bleue](media/demo.gif)

## Captures d'écran

| Accueil | Connexion, avec le reçu à côté du formulaire |
|---|---|
| ![Page d'accueil](media/1-home.png) | ![Page de connexion](media/2-login.png) |

| Dossier avec pièces manquantes : un mur manque aussi | Étude technique : le rez-de-chaussée est construit |
|---|---|
| ![Dossier qui demande deux pièces](media/3-file.png) | ![Dossier en étude technique, avec la maquette du rez-de-chaussée](media/7-model.png) |

| Permis remis : la porte d'entrée bleue | Comment marche la maison |
|---|---|
| ![Permis remis](media/6-delivered.png) | **La maison avance avec le dossier.** Une maquette d'architecte gagne une partie à chaque étape, puis la porte d'entrée apparaît. C'est **une image 3D faite avec Blender**, pas une photo. Un dessin en lignes, tiré du même modèle 3D, arrive avec le texte ; l'image apparaît par-dessus, 60 Ko au maximum. Sur un réseau lent, les lignes restent, et la page dit toujours tout en texte. |

| En arabe sur téléphone | PDF en arabe |
|---|---|
| <img src="media/4-arabic-phone.png" alt="Dossier en arabe sur téléphone, de droite à gauche" width="300"> | <img src="media/5-pdf-arabic.png" alt="Résumé PDF d'un dossier en arabe" width="450"> |

## Trois problèmes résolus

**1. Un seul visiteur pouvait bloquer tout le monde.**
Les essais de connexion sont limités pour empêcher de deviner un code. Derrière le proxy d'un hébergeur, tous les visiteurs peuvent sembler avoir la même adresse : les erreurs d'une personne bloqueraient les autres. L'application lit maintenant la vraie adresse du visiteur, seulement depuis un proxy déclaré, pour qu'un visiteur ne puisse pas la falsifier.

**2. L'arabe dans un PDF.**
Les lettres arabes doivent se lier et se lire de droite à gauche, et beaucoup d'outils PDF se trompent. J'ai testé un outil sur du vrai texte arabe avant de le choisir (mPDF avec une police arabe intégrée), puis j'ai construit le PDF avec.

**3. La page bougeait pendant le chargement.**
Sur téléphone, le contenu se déplaçait sous les yeux : un bouton apparaissait en retard, puis les polices arrivaient en retard. Les tests sur mon PC n'avaient pas vu le problème des polices ; les vérifications automatiques sous Linux l'ont trouvé. J'ai corrigé les deux causes et ajouté un test.

## Comment c'est construit

```mermaid
flowchart LR
    C["Citoyen<br>téléphone ou ordinateur"] --> W["Pages web<br>Blade + Tailwind"]
    W --> P["Règles d'accès<br>connexion, limites, droits"]
    P --> D["Règles métier<br>une classe par action<br>+ table des étapes"]
    D --> DB[("MySQL<br>dossiers + historique")]
    W --> PDF["PDF<br>mPDF"]
```

- Chaque changement d'un dossier passe par une classe métier, et écrit une ligne d'historique dans la même transaction de base de données.
- Une table dit quelle étape peut suivre quelle étape, et quel rôle peut le faire.
- Les droits sont vérifiés de nouveau dans les classes métier, pas seulement dans les pages.

## Technologies

PHP 8.4 · Laravel 13 · Blade · Tailwind CSS 4 · un peu de JavaScript simple · MySQL 8.4 · mPDF · Pest · Larastan · Pint · Docker Compose · GitHub Actions

## Qualité

- **866 tests** (2586 assertions) réussis sur MySQL, le 22 décembre 2026.
- L'analyse statique (Larastan niveau 6) et le style de code (Pint) passent.
- La maison a son propre test dans Chromium et WebKit : image cassée, réseau lent, économie de données, sans JavaScript, animations réduites.
- GitHub Actions lance ces vérifications à chaque push sur le dépôt privé.

## Ce qui marche aujourd'hui, et ce qui ne marche pas

**Marche :** connexion du citoyen, page du dossier (étape, pièces, décision, historique), une maison qui avance avec le dossier, impression et PDF, français, arabe et anglais, données de démonstration fictives.

**Prévu, pas encore construit :** espace des agents, import des dossiers depuis un logiciel existant, assistant IA, démonstration en ligne.

Les règles des agents existent déjà dans le code et sont testées, mais **il n'y a pas encore d'écrans pour les agents**. Les textes arabes n'ont pas été vérifiés par un traducteur professionnel.

## À propos

Le sujet vient de mon stage de 2025. Cette version est une nouvelle construction avec une commune fictive, réalisée avec l'aide de l'IA (Claude Code).

Contact : [Adam Cherif sur LinkedIn](https://www.linkedin.com/in/adam-cherif-dev).

© 2026 Adam Cherif. Tous droits réservés. Aucune licence de copie ou de réutilisation du contenu de ce dépôt n'est accordée.
