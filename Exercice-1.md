# Introduction

Dans cet exercice, vous allez créer un timer qui s'incrémente de 1 à chaque seconde. Vous allez aussi ajouter des boutons pour démarrer, mettre en pause et remettre à zéro le timer.

> [!NOTE]
> Le code HTML et CSS est déjà écrit pour vous. Vous allez devoir écrire le code Javascript pour faire fonctionner le tier.

# Quelques bases en Javascript

## Associer un fichier Javascript à une page HTML
> [!TIP]
>
> Pour écrire du code Javascript dans une page HTML, il faut utiliser la balise `<script>`.
>
> Pour lier un fichier Javascript externe à une page HTML, on utilise `<script src="fichier.js">`
>
> **Attention** : le balise script doit s’exécuter après le chargement de la page. Il est donc de coutume de la placer en fin de `<body>`. Si vous voulez tout de même la placer dans le `<head>`, vous pouvez utiliser l'attribut `defer` pour que le script s’exécute après le chargement de la page.

> [!IMPORTANT]
> Créez un fichier `script.js` et liez le au fichier `index.html`

## Déclaration de variables
> [!TIP]
>
> Pour déclarer une variable en Javascript, on utilise le mot-clé `let` ou `const` suivi du nom de la variable.
>
> **Exemple :**
>
> ```javascript
> let a = 1;
> const b = 2;
> ```
>

## Affichage dans la console
> [!TIP]
>
> Pour afficher un message dans la console, on utilise la fonction `console.log`.
>
> Pour voir la console, il faut ouvrir les outils de développement du navigateur (F12) et aller dans l'onglet "Console".
>
## Déclaration de fonctions
> [!TIP]
>
> Pour déclarer une fonction en Javascript, on utilise le mot-clé `function` suivi du nom de la fonction.
>
> ```javascript
> function myFunction() {
>   // Code de la fonction
> }
> ```
>
> **Remarque :**
>
> On peut aussi utiliser des fonctions fléchées pour déclarer une fonction :
>
> ```javascript
> const myFunction = () => {
>   // Code de la fonction
> };
> ```
>
> Les fonctions fléchées sont plus courtes et plus lisibles que les fonctions classiques.

> [!IMPORTANT]
> Essayez d'afficher dans la console "Hello World" pour voir si vous avez bien lié votre fichier Javascript au code HTML.

# Récupérer les éléments du DOM

> [!NOTE]
> Le DOM (Document Object Model) est une API qui représente et intéragit avec les documents HTML. Elle permet notamment d'interagir avec les différents éléments du code HTML.

> [!TIP]
>
> En Javascript, on utilise des variables pour stocker nos différents éléments HTML et ensuite les modifier.
> Pour récupérer un élément du DOM, il existe plusieurs méthodes :
>
> - `document.getElementById('id')`: Récupère un élément par son id
> - `document.getElementsByClassName('class')`: Récupère un tableau d'éléments par leur classe
> - `document.querySelector('selector')`: Récupère le premier élément correspondant au sélecteur CSS
>
> **Exemple :**
>
> Pour récupérer le bouton play, on peut utiliser :
>
> - `const playButton = document.querySelector('#play')`
> - `const playButton = document.getElementById('play')`.

> [!IMPORTANT]
> **Essayez de récupérer les éléments suivants dans des variables :**
>
> - Le bouton play
> - Le bouton pause
> - Le bouton reset
> - Le timer (l'élément `span`)
> 
> Une fois ces variables récupérées, affichez-les dans la console pour vérifier qu'elles ont la bonne valeur.

# Création des variables globales

> [!IMPORTANT]
> Créez les variables globales suivantes :
>
> - `let timerValue = 0`: Stocke la valeur du timer
> - `let isPlaying = false`: Permet de savoir si le timer est en train de tourner ou non

> [!NOTE]
>
> - Ces variables sont globales car elles sont utilisées dans plusieures fonctions. Elles doivent donc être déclarées en dehors de toute fonction et au début du code.
> - On utilise `let` pour déclarer `timerValue` et `isPlaying` car leur valeur va changer au cours du temps.

# Ajout d'événements sur les boutons

Actuellement, lorsque l'on clique sur les boutons, rien ne se passe. Il faut donc ajouter des événements pour que le timer se mette à jour.

> [!TIP]
>
> Pour ajouter un événement sur un élément, on utilise la méthode `addEventListener` :
>
> ```javascript
> element.addEventListener("click", () => {
>   // Code à exécuter lors du clic
> });
> ```
>
> Ce code permet d'exécuter la fonction fléchée lors du clic sur l'élément.
>
> **Remarque :**
>
> - On peut aussi déclarer une fonction avant et la passer en paramètre à `addEventListener` :
>   ```javascript
>   function myFunction() {
>     // Code à exécuter lors du clic
>   }
>   element.addEventListener("click", myFunction);
>   ```
> - On peut aussi utiliser d'autres événements que le clic (voir [la liste des événements](https://developer.mozilla.org/fr/docs/Web/Events)).

> [!IMPORTANT]
> **Ajoutez les événements suivants sur les boutons :**
>
> - Lorsque l'on clique sur le bouton play, la variable `isPlaying` doit passer à `true`
> - Lorsque l'on clique sur le bouton pause, la variable `isPlaying` doit passer à `false`
> - Lorsque l'on clique sur le bouton reset, la variable `timerValue` doit passer à `0` et la variable `isPlaying` doit passer à `false`

# Mise à jour du timer

Pour mettre à jour le timer, il faut utiliser une fonction qui s'exécute en boucle lorsque `isPlaying` est à `true` à chaque seconde.

## Création d'un intervalle
> [!TIP]
>
> Pour exécuter une fonction en boucle, on utilise la méthode `setInterval` :
>
> ```javascript
> setInterval(() => {
>   // Code à exécuter à chaque intervalle
> }, 1000); // 1000 est le temps en ms
> ```
>
> Ce code exécute la fonction fléchée toutes les secondes.
>
> **Remarques :**
>
> - On ne peut pas utiliser ici de boucle `while` car la boucle empêcherait le reste du code de s'exécuter. `setInterval` permet donc d'exécuter du code en arrière plan tout en permettant à notre script de faire d'autres actions
> - Comme pour les événements, on peut aussi déclarer une fonction avant et la passer en paramètre à `setInterval` :
>
>   ```javascript
>   function myFunction() {
>     // Code à exécuter à chaque intervalle
>   }
>   setInterval(myFunction, 1000);
>   ```

## Fin de l'intervalle
> [!TIP]
> Pour mettre fin à un intervalle, on utilise la fonciton `clearInterval` :
> ```javascript
> const interval = setInterval(() => {
>   // Code à exécuter à chaque intervalle
> }, 1000);
>
> clearInterval(interval);
> ```

> [!IMPORTANT]
> **Créez une fonction qui incrémente le timer de 1 à chaque seconde et affiche la nouvelle valeur dans la console.**
> Pour cela : 
>
> - Ajouter une variable globale `interval` initialisée à `null`
> - Dans l'événement associé à `playButton`, créez un intervalle
> - Dans les événements associés à `pauseButton` et `resetButton`, supprimez cet intervalle

# Affichage du timer

Pour afficher le timer dans la page, il faut modifier le contenu de l'élément `span` à chaque intervalle.

> [!TIP]
>
> Pour modifier le contenu d'un élément, on utilise la propriété `textContent` :
>
> ```javascript
> element.textContent = "Nouveau contenu";
> ```
>
> **Remarque :**
>
> On peut aussi utiliser la propriété `innerHTML` qui permet directement d'injecter du code HTML dans l'élément.

> [!IMPORTANT]
> **Modifiez le contenu de l'élément `span` à chaque intervalle pour afficher la valeur du timer.**
>
> Vous pouvez utiliser la fonction suivante :
> ```javascript
> const formatTimer = (timerValue) => {
>   const minutes = Math.floor(timerValue / 60);
>   const seconds = timerValue % 60;
>
>   const formattedMinutes = minutes < 10 ? `0${minutes}` : minutes;
>   const formattedSeconds = seconds < 10 ? `0${seconds}` : seconds;
>
>   return `${formattedMinutes}:${formattedSeconds}`;
> };
> ```

> [!CAUTION]
> **Ne pas oublier de modifier la fonction associée au bouton reset pour remettre le contenu de l'élément `span` à `0`.**

# Résolution de certains bugs

Actuellement, si l'on clique plusieurs fois sur le bouton play, plusieurs intervalles se lancent en parallèle et le compteur ne fonctionne plus.

## Ajout d'une protection
> [!IMPORTANT]
> Avant de créer l'intervalle, vérifiez si le timer est déjà en train de tourner

## Désactivation des boutons

> [!NOTE]
> Il est possible de désactiver les boutons en utilisant la propriété `disabled`
>
> **Exemple :**
>
> ```javascript
> button.disabled = true;
> ```

> [!IMPORTANT]
> Créez une fonction `updateButtons` qui est appelée à chaque click sur un bouton et qui désactive le bouton play si le timer tourne et désactive le bouton pause si le timer ne tourne pas.

# Bonus : Refaire le code en programmation orientée objet

Pour aller plus loin, vous pouvez essayer de refaire le code en utilisant la programmation orientée objet. Pour cela, vous pouvez créer une classe `Timer` qui contient toutes les variables et les fonctions nécessaires pour le timer.

> [!TIP]
> ## Créer une classe
>
> Pour créer une classe, on utilise le mot-clé `class` suivi du nom de la classe :
>
> ```javascript
> class Exemple {
>   // Code de la classe
> }
> ```
>
> ## Créer un constructeur
>
> Pour initialiser les variables de la classe, on utilise un constructeur :
>
> ```javascript
> class Exemple {
>   constructor() {
>     this.var1 = 0;
>   }
> }
> ```
>
> ## Créer des méthodes
>
> Pour créer des méthodes, on utilise le mot-clé `function` suivi du nom de la méthode :
>
> ```javascript
> class Exemple {
>   myMethod() {
>     // Code de la méthode
>   }
> }
> ```
>
> **Remarque :**
>
> - On peut aussi utiliser des fonctions fléchées pour les méthodes :
>
> ```javascript
> class Exemple {
>   myMethod = () => {
>     // Code de la méthode
>   };
> }
> ```
