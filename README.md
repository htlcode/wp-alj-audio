# WP Audio Clip

Extension WordPress pour lire des fichiers MP3 dans le contenu, avec un lecteur complet ou un bouton compact de lecture et d’arrêt.

Projet d’[Apprendrelejaponais.net](https://www.apprendrelejaponais.net/).

## Utilisation

```
[audioclip src="https://example.com/audio/sample.mp3"]
[audioclip src="https://example.com/audio/sample.mp3" label="Écouter la phrase"]
```

| Attribut | Obligatoire | Par défaut | Description |
|---|---|---|---|
| `src` | Oui | | URL HTTPS se terminant par `.mp3`. |
| `label` | Non | `Écouter` | Nom accessible du bouton de lecture. |

Une URL vide, sans HTTPS ou sans extension `.mp3` ne génère aucun lecteur.

## Fonctionnement

- Un clic sur le bouton ouvre un panneau dans le texte et lance la lecture depuis le début.
- Le panneau propose des commandes de lecture et de pause, ainsi qu’un sélecteur **Normal** (1×) ou **Lent** (0,7×). La vitesse normale est sélectionnée par défaut. L’option active est encadrée. Changer de vitesse relance la lecture.
- Le sélecteur fonctionne au toucher et au clavier avec Entrée et Espace. L’état de la vitesse lente est indiqué par `aria-checked`. Les commandes tactiles ont une zone d’au moins 44 px.
- La hauteur du son est conservée à chaque vitesse grâce à `preservesPitch`.
- Le lecteur complet crée son objet `Audio` au premier clic. Une page qui contient plusieurs lecteurs attend une action de l’utilisateur pour charger un MP3.
- Un seul fichier est lu à la fois.
- Le bouton de lecture se remplit de jaune pour indiquer la progression.
- Un indicateur de chargement remplace l’icône lorsque le MP3 est indisponible pour la lecture, par exemple au premier chargement, au changement de vitesse ou après une interruption du flux.
- Le lecteur garde sa propre police et sa propre taille dans les titres et dans les éléments tels que `strong` et `code`.

L’extension fonctionne sans bibliothèque externe et sans compilation. WordPress charge ses ressources uniquement sur les pages qui contiennent un shortcode.

## Lecteur compact

Le shortcode `audioclip-light` accepte les mêmes attributs `src` et `label`. Il affiche un bouton gris « Audio » qui contient l’icône de lecture ou d’arrêt. L’extrait est lu à vitesse normale. Place le bouton à côté de l’expression à écouter, dans le corps de l’article et en dehors des titres.

Un élément natif `audio` avec `preload="none"` expose le MP3. Les microdonnées [Schema.org `AudioObject`](https://schema.org/AudioObject) décrivent le fichier avec `name`, `contentUrl`, `encodingFormat` et `inLanguage`.

Le moteur utilise cet élément natif pour lire l’audio au premier clic. L’arrêt remet la lecture au début. Les deux types de lecteurs partagent la même gestion de lecture, donc démarrer un extrait arrête celui qui joue déjà. Sur écran tactile, le bouton mesure au moins 40 px.

## Couleurs des boutons

Les boutons sont gris par défaut. Un thème peut changer la couleur du texte et des icônes avec ces variables CSS, partagées par les plugins ALJ (audio, tracé) :

```css
:root {
  --alj-button-color: #7451eb;
  --alj-button-hover-color: #7451eb;
}
```

Le bouton de lecture et la vitesse choisie reprennent le bouton principal du thème quand celui-ci définit `--button-primary-background`, `--button-primary-color` et `--button-primary-shadow` (bordure). Sans ces variables, ils gardent le gris et la couleur `--alj-button-*`.

## Vérifications

Exécuter `php tests/shortcodes.php` et `node tests/playback.js`.

## Fichiers audio

Téléverse le MP3 dans la médiathèque WordPress, puis colle l’URL du fichier dans le shortcode. Une URL permet de référencer le même fichier entre des installations WordPress dont les identifiants de médias diffèrent.

## Fichiers de l’extension

```
loader.php                           En-tête et démarrage de l’extension
app/controller/CoreController.php    Shortcodes, ressources et balisage
js/public.js                         Comportement du lecteur
css/public.css                       Style du lecteur
```

## Prérequis

- WordPress avec PHP 8.0 ou une version ultérieure pour `str_ends_with`.
- Navigateur compatible avec `HTMLMediaElement.playbackRate`.
