# 🔐 CRYPTO LAB - Laboratoire de Cryptographie Classique

##  À propos

**CRYPTO LAB** est une application web interactive qui permet d'explorer et d'expérimenter avec les principales méthodes de chiffrement classique. Avec une interface moderne et immersive, cet outil pédagogique vous permet de chiffrer et déchiffrer des messages en temps réel.

##  Fonctionnalités

### Méthodes de chiffrement incluses

| Méthode | Icône | Description |
|---------|-------|-------------|
| **César** | ⚡ | Décalage circulaire des lettres. Chaque lettre est décalée d'un nombre fixe de positions. |
| **Substitution** | 🔀 | Remplacement de chaque lettre par une autre selon une table fixe. |
| **Affine** | 📐 | Chiffrement mathématique : E(x) = (ax + b) mod 26. Nécessite a premier avec 26. |
| **Vigenère** | 🔑 | Chiffrement polyalphabétique utilisant une clé répétée. |
| **Hill** | 🟦 | Chiffrement par blocs de 2 lettres utilisant une matrice 2×2 comme clé. |
| **Playfair** | 🎲 | Chiffrement par digrammes (paires de lettres) utilisant une grille 5×5. |
| **Masque Jetable (OTP)** | 🛡 | Clé aléatoire aussi longue que le message. Théoriquement incassable si bien utilisé. |

### Interface utilisateur

- Design sombre avec effets néon et animations
- Effet "matrix rain" et particules flottantes
- Compatible avec mobile, tablette et ordinateur
- Mode chiffrement / déchiffrement pour chaque méthode
- Copie rapide des résultats dans le presse-papiers
- Page d'accueil avec introduction à la cryptographie

##  Utilisation

1. **Ouvrez le fichier** `crypto_html.html` dans votre navigateur web
2. **Choisissez une méthode** de chiffrement parmi les 7 proposées
3. **Entrez votre message** dans la zone de texte
4. **Configurez les paramètres** spécifiques à la méthode (clé, décalage, matrice, etc.)
5. **Choisissez le mode** : CHIFFRER ou DÉCHIFFRER
6. **Cliquez sur le bouton lumineux** pour lancer l'opération
7. **Copiez le résultat** avec le bouton "Copier" si besoin

##  Structure du projet
crypto-lab/
├── index.html # Application complète (HTML/CSS/JavaScript)
└── README.md # Ce fichier de documentation

##  Technologies utilisées

- **HTML5** - Structure de la page
- **CSS3** - Styles, animations, design responsive
- **JavaScript (ES6)** - Logique de chiffrement et interactions

##  Compatibilité

L'application fonctionne sur tous les navigateurs modernes :

- Google Chrome
- Mozilla Firefox
- Apple Safari
- Microsoft Edge
- Opera

