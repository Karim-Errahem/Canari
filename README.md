# Canari - Menu du Café

Un menu de café au style "Wanted Poster" vintage, inspiré de l'univers western et des affiches recherchées. Chaque boisson est présentée comme un criminel recherché avec une prime.

## 🎨 Design

Le design s'inspire des affiches "Wanted" du Far West avec :
- Typographie vintage (IM Fell English SC & Crimson Text)
- Couleurs papier vieilli (tons beiges, dorés et marron)
- Effets de texture et de profondeur
- Design 100% responsive

## 📋 Fonctionnalités

- **Design responsive** : Optimisé pour mobile, tablette et desktop
- **Effets interactifs** : Animations au survol des cartes
- **Style cohérent** : Harmonisation parfaite entre le conteneur et les articles
- **Accessibilité** : Structure sémantique HTML5

## 🛠️ Technologies utilisées

- HTML5
- CSS3 (Grid, Flexbox, Media Queries)
- Google Fonts

## 📱 Breakpoints responsive

- **Mobile** : < 480px
- **Large mobile** : 481px - 600px
- **Petite tablette** : 601px - 768px
- **Tablette** : 769px - 1023px
- **Desktop** : ≥ 1024px
- **Large desktop** : ≥ 1440px

## 🖼️ Structure des fichiers

```
canari/
├── index.html          # Page principale du menu
├── style.css           # Styles et responsive design
├── logo.jpg            # Logo/favicon du café
├── border.png          # Image de bordure décorative
├── background.png      # Texture de fond
├── Expresse.jpg        # Images des produits
├── Capucin.jpg
├── direct.jpg
├── Café chocolat.jpg
├── Café spécial.jpg
├── Café crème.jpg
├── Nescafé.jpg
├── Gazeoze.jpg
├── Eau 1L.png
├── Eau demi L.jpg
└── README.md           # Documentation
```

## 🎯 Menu des boissons

### Cafés (2.500 DTN)
- **Expresse** - Café fort et concentré
- **Capucin** - Café doux et crémeux
- **Direct** - Café simple et rapide
- **Café chocolat** - Alliance café et chocolat
- **Café spécial** - Recette maison unique
- **Café crème** - Café onctueux
- **Nescafé** - Café instantané

### Boissons
- **Gazeoze** - Boisson gazeuse (2.500 DTN)
- **Eau 1L** - Eau minérale (2.000 DTN)
- **Eau 1/2 L** - Eau minérale (1.000 DTN)

## 🎨 Palette de couleurs

```css
/* Couleurs principales */
#F5F5DC - Beige clair (papier)
#F0E68C - Khaki doré
#E8D4A8 - Wheat clair
#DEB887 - Burlywood
#C9A872 - Tan foncé
#8B4513 - Saddle brown (bordures)
#1A0F0A - Noir marron (texte principal)
#3B2F2F - Marron foncé (texte secondaire)
```

## 🚀 Installation et utilisation

1. Clonez ou téléchargez le projet
2. Assurez-vous que tous les fichiers d'images sont présents
3. Ouvrez `index.html` dans votre navigateur
4. Aucune dépendance externe requise !

## 📝 Personnalisation

### Modifier les prix
Éditez les éléments `<p>` dans la classe `.wanted__bounty-amount`

### Ajouter un nouveau produit
Copiez un `<article class="wanted-poster">` et modifiez :
- L'image dans `.wanted__img > img`
- Le nom dans `.wanted__name > h2`
- Le prix dans `.wanted__bounty-amount > p`
- La description dans `.wanted__desc > p`

### Changer les couleurs
Modifiez les variables de couleur dans `style.css` :
- Gradients dans `.menu-container` et `.wanted-poster`
- Couleurs de texte dans les différentes classes

## 🌐 Compatibilité navigateurs

- Chrome/Edge (dernières versions)
- Firefox (dernières versions)
- Safari (dernières versions)
- Opera (dernières versions)

## 📄 Licence

Ce projet est libre d'utilisation pour le Café Canari.

## ✨ Crédits

- Design et développement : Karim Errahem
- Typographies : Google Fonts (IM Fell English SC, Crimson Text)
- Concept : Style "Wanted Poster" vintage

## 📞 Contact

Pour toute question ou modification, contactez l'équipe du Café Canari.

---

**Version** : 1.0  
**Dernière mise à jour** : 2024
