> Cette page décris les choix effectués au cours de ce projet concernant le comportement de l'application et les disponibilités des outils de développements(Bibliothèques) 

## Lecture du son

Le son ne sera pas stoqué sur l'appareil, l'analyse se fait en temps réel. On enregistrer les spectres calculés tant que l'utilisateur appuie sur le bouton "enregistrer". Une fois qu'il relâche le bouton, on cherche les harmoniques dans les données collectés.

ces données devront être triés/filtrés pour éliminer les fréquences qui ne correspondent pas au son du verre.