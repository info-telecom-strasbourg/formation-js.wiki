# Introduction

Dans cet exercice, vous allez créer une application météo. Cette application ira chercher les données météo sur l'API d'openweathermap.

Vous aurez besoin d'un compte sur le site d'openweathermap pour récupérer une clé d'API. Je vous donne la mienne pour cet exercice : `3f3eca7ae2e32a3d5ed29a9130c530f8`

> [!NOTE]
> Le code HTML et CSS est déjà écrit pour vous. Vous allez devoir écrire le code Javascript pour faire fonctionner l'application.

# Récupérer les données de l'API

> [!TIP]
> Pour récupérer les données de l'API, vous allez devoir utiliser la fonction `fetch` de Javascript.
>
> **Exemple :**
>
> ```javascript
> fetch(url);
> ```
>
> **Remarque :**
> La fonction fetch est une fonction asynchrone. Cela signifie que le code qui suit la fonction fetch sera exécuté avant que la requête ne soit terminée. Pour gérer cela, la fonction fetch retourne une promesse.

> [!IMPORTANT]
> Essayez d'afficher dans la console les données récupérées de l'API. Pour cela, vous ferez une requête à l'url suivante : `https://api.openweathermap.org/data/2.5/weather?q=paris&appid=${cle_api}&units=metric&lang=fr`
>
> **Remarque :**
> Vous allez voir que le résultat de la requête est un objet de type `Response`. Cet objet est illisible et il va falloir le traiter pour en extraire les données.

# Programmation asynchrone

> [!TIP]
> Comme nous l'avons vu, l'utilisation d'une API nécessite de la programmation asynchrone. Pour gérer cela, on utilise les promesses.
>
> Une promesse est un objet qui représente une valeur qui peut être disponible maintenant, dans le futur ou jamais.
>
> Pour traiter une promesse, il existe deux façons de faire.

## Utilisation de `.then()`

> [!TIP]
> Pour traiter une promesse, on utilise la méthode `.then()` qui prend en paramètre une fonction de callback.
>
> **Exemple :**
>
> ```javascript
> fetch(url)
>   .then((res) => {
>     // Code à exécuter une fois la promesse résolue
>   })
>   .catch((err) => {
>     // Code à exécuter en cas d'erreur
>   })
>   .finally(() => {
>     // Code à exécuter dans tous les cas
>   });
> ```
>
> **Remarque :**
> Il n'est pas obligatoire d'utiliser les méthodes `.catch()` et `.finally()`.

## Utilisation de `async` et `await`

> [!TIP]
> Pour simplifier la gestion des promesses, on peut utiliser les mots-clés `async` et `await`.
>
> **Exemple :**
>
> ```javascript
> async function getData() {
>   try {
>     const res = await fetch(url);
>     // Code à exécuter une fois la promesse résolue
>   } catch (err) {
>     // Code à exécuter en cas d'erreur
>   } finally {
>     // Code à exécuter dans tous les cas
>   }
> }
> ```
>
> **Remarques :**
>
> - La fonction `getData` est une fonction asynchrone (mot clé `async`). Cela signifie qu'elle retourne une promesse.
> - Le mot clé `await` permet d'attendre que la promesse soit résolue avant de continuer l'exécution du code. Il ne peut être utilisé que dans une fonction asynchrone.
> - La structure `try...catch` permet de gérer les erreurs. Elle n'est pas obligatoire.

> [!IMPORTANT]
> Essayez de récupérer les données de l'API en utilisant les deux méthodes vues précédemment. Une fois la promesse résolue, transformez le résultat en objet JSON et affichez-le dans la console (on utilise pour cela la méthode asynchrone `.json()`).

# Affichage du résultat

> [!NOTE]
> Pour afficher le json du résultat dans le DOM, vous pouvez simplement utiliser la méthode `JSON.stringify()`. Nous allons maintenant afficher les données dans le bon élément du DOM.

> [!IMPORTANT]
> Affichez les données suivantes dans le DOM :
>
> - La ville dans l'élément ayant l'id `city`
> - La température dans l'élément ayant l'id `temp`
> - La température ressentie dans l'élément ayant l'id `feel`
> - L'icône météo dans l'élément ayant l'id `icon` (**indication :** modifier les attributs `src` et `alt` de l'élément et utiliser `https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png` pour la source)
> - La description de la météo dans l'élément ayant l'id `desc`
> - L'humidité dans l'élément ayant l'id `humidity`
> - La vitesse du vent dans l'élément ayant l'id `wind`
> - La pression atmosphérique dans l'élément ayant l'id `pressure`
>
> Pour l'humidité, la vitesse du vent et la pression, vous devez utiliser le format suivant : `Humidité : <span>${valeur_humidite}</span>`

# Gestion des erreurs

> [!IMPORTANT]
> Gérez les erreurs de la requête. Si la requête échoue, affichez un message d'alerte (fonction `alert`) pour informer l'utilisateur et videz les éléments enfants de la div qui a pour class `card`.

# Séléction de la ville

> [!TIP]
> Pour permettre à l'utilisateur de choisir une ville, vous allez devoir utiliser la balise `select` de HTML et l'événement `change` de Javascript.

> [!IMPORTANT]
> Créez un élément `select` dans le DOM pour permettre à l'utilisateur de choisir une ville. Vous pouvez choisir les villes suivantes : Paris, Londres, Tokyo, Sydney. Vous pouvez utiliser l'id `city-select` pour avoir directement le style sur votre selecteur.
> Une fois la ville sélectionnée, faites une requête à l'API pour récupérer les données de la ville sélectionnée.
