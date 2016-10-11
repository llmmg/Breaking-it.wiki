#Critères de sélection de la bibliothèque

Elle doit être compatible avec la plateforme Android.
La bibliothèque doit être active et donc supportée dans les version d’Android ciblées. Une documentation doit être présente (et complète).

##Objectifs

Apparemment certaines bibliothèques permettent d’obtenir le spectrogramme(spectre) d’un son (exemple: https://play.google.com/store/apps/details?id=github.bewantbe.audio_analyzer_for_android ). Donc une bibliothèque devrait pouvoir nous donner directement les fréquences harmoniques de ce son.

Il semblerait que la recherche de la fréquence fondamental se trouve avec l'algorithme: [Fast Fourier Transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform). 
Il faut donc que la bibliothèque aie cette fonction.

###Différentes approches pour trouver les harmoniques

https://en.wikipedia.org/wiki/Pitch_detection_algorithm

=> Appliquer FFT puis http://cnx.org/contents/i5AAkZCP@2/Pitch-Detection-Algorithms . Mais TarsosDSP semble le faire tout seul.

##Liste des bibliothèques

## Libpd: http://libpd.cc/

* **Plateforme**  IOS et Android
* **Activité** https://github.com/libpd/libpd/branches/active 
* **Documentation** Des tutoriels vidéos sont mis à disposition sur le site de lbpd.
Références sont dans la javadoc du code…...
* **Utilisable?** A voire, la javadoc semble introuvable en ligne

##Superpowered: http://superpowered.com/

* **Plateforme** IOS et Android
* **Activité** (dernier commit cette année) https://github.com/superpoweredSDK (29.09.2016)
* **Documentation** http://superpowered.com/docs/index.html 
* **Licence** http://superpowered.com/license
* **Utilisable?** à une fonction FFT

##TarsosDSP: https://github.com/JorenSix/TarsosDSP

* **Plateforme** Java(PC)/Android
* **Activité** Dernier commit il y à deux mois (29.09.2016)
* **Documentation** https://0110.be/releases/TarsosDSP/TarsosDSP-latest/TarsosDSP-latest-Documentation/ 
* **Licence** GNU GENERAL PUBLIC LICENSE
https://github.com/JorenSix/TarsosDSP/blob/master/license.txt
* **Utilisable?** Oui, [l'extraction des harmoniques](https://0110.be/posts/TarsosDSP_Spectral_Peak_extraction) est déjà intégré

##Audio analyzer for android https://github.com/bewantbe/audio-analyzer-for-android

* **Activité** dernier commit cette année (29.09.2016)
* **Documentation** 
* **Licence** Apache License https://github.com/bewantbe/audio-analyzer-for-android/blob/master/LICENSE
* **Utilisable?** Oui car propose des features intéressantes: https://github.com/bewantbe/audio-analyzer-for-android

#Conclusion

Après plusieurs comparaisons et recherches, l’utilisation de TarsosDSP est favorable due à la possibilité d’éxtraire directement les harmoniques.
https://0110.be/posts/TarsosDSP_Spectral_Peak_extraction 

**Reste encore à verifier les performances de cette application sur android
Comprendre la fonction genTone**