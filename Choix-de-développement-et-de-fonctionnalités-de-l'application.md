> Cette page décris les choix effectués au cours de ce projet concernant le comportement de l'application et les disponibilités des outils de développements(Bibliothèques) 

## Lecture du son

Le son ne sera pas stoqué sur l'appareil, l'analyse se fait en temps réel. On enregistrer les spectres calculés tant que l'utilisateur appuie sur le bouton "enregistrer". Une fois qu'il relâche le bouton, on cherche les harmoniques dans les données collectés.

ces données devront être triés/filtrés pour éliminer les fréquences qui ne correspondent pas au son du verre.

### Tri des harmoniques calculées

Comme la source audio est le micro, il y aura plein de bruit parasite (voiture, conversation...) et donc des harmoniques de bruit parasites seront calculés. Comme ces harmoniques seront moins fréquentes que celle du son du verre, il est facile de les exclure.

Une fois la liste des harmoniques récupérée, un histogramme est créer. La fréquence harmonique de notre verre correspond à la valeur la plus récurrente de l'histogramme. 

**Problème supplémentaire** Les valeurs calculées sont en float (5 chiffres après la virgule). Les deux fréquences "102.12345" et "102.12032" peuvent être considérés comme égales car une précision au demis est suffisante.
Pour éviter que l'histogramme soit faussé, un histogramme regroupant les valeurs par classes plutôt que par valeur est appliqué en arrondissant les valeurs au demis lors du peuplement de l'histogramme.  