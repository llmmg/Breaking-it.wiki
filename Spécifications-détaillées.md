## outils
* **IDE** Android Sudio
* **Version Android** 4.5
* **Bibliothèque** [TarsosDSP](https://github.com/JorenSix/TarsosDSP)

#Développement
## Objectifs principaux
###Enregistrement du son

Lors de l'appuis par l'utilisateur sur le bouton enregistrer, le micro de l'appareil enregistre pendant un certain temps.
Cette séquence audio est analysé (FFT).

###Harmoniques

Pour trouver les harmoniques, il faut effectuer une analyse spectrale(représentation fréquentielle du signal de notre échantillon qui à été décomposé en somme de sinus), ce qui nous donne le spectre de l'échantillon sonore. Les harmoniques se distingues alors par leurs amplitudes, plus élevées que le reste des échantillons du spectre.

> ![fourier-transform-time-frequency-domain](https://cloud.githubusercontent.com/assets/8112584/19549025/1262e642-96a2-11e6-91c5-dc313e9ca470.gif)
 _Source: [Superpowered](http://superpowered.com/apple-vdsp-fft-outperformed-by-superpowered-fft-for-ios)_


L'algorithme Fast Fourier Transform (FFT) permet de trouver le spectre. [FFT](https://en.wikipedia.org/wiki/Fast_Fourier_transform)

Selon la puissance du son enregistrer, l'harmonique peut changer. de légères variations peuvent aussi apparaître lors de l'enregistrement (+-5hz). Il faudra donc trier/filter les résultats obtenus pour obtenir une (ou plusieurs) fréquences d'harmoniques optimales.

Donc une fois les harmoniques extraites, il ne reste plus qu'a choisir une fréquence et de jouer un son sinusoïdal avec cette fréquence.

###Jouer un son sinusoïdale

Comme la fréquence fondamentale à été trouvé, il ne reste plus qu'a construire un signal sinusoïdal ayant cette fréquence et à la joueur pour faire raisonner le verre.
Aucune bibliothèque n'est nécessaire, la classe AudioTrack intégré dans Android permet de jouer un son.

###Interface

L’interface devra permettre à l'utilisateur d'enregistrer un son et de pouvoir joueur un son.
L'interface se compose de deux boutons, un pour l'enregistrement et un pour la lecture de l'harmonique.

##Objectifs secondaires
###Éléments supplémentaires dans l'interface

Un affichage d'un spectrogramme pourrait être intéressant.
Afficher une liste des harmoniques trouvés et choisir lequel jouer.