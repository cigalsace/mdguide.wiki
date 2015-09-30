# Outil de saisie et de consultation des métadonnées

## Objectif:

Disposer d'un outil simple de saisie, modification et consultation de fiches de métadonnées conforme au format ISO 19139 INSPIRE.


## Architecture:

Cette outil devra permettre:

- Une installation simple sur un serveur pour un accès via internet
- Une installation/utilisation possible sur un poste bureautique (application spécifique ou via un serveur embarqué)
- Un accès sans authentification de la par de l'utilisateur


## Fonctionnalités:

Les principales fonctionnalités sont les suivantes:

- Charger un fichier XML
- Charger un modèle de siasie prédéfinie et proposé par l'application (ex.: "modèle open data")
- Visualiser un fichier XML
- Editer le fichier XML
- Sauvegarder le fichier au format XML


## Ergonomie:

Basé sur des technologies modernes, l'ergonnomie d el'outil facilitera la consultation et la saisie de l'information par l'utilisateur.

Elle perttra notamment:

- Une édition selon une vue simple et complète. La vue simple ne présentera que les champs significatifs pour l'utilisateur. Les autres champs, accessibles via la vue complète seront soit non obligatoires, soit remplis par des valeurs par défaut (paramétrables).
- Lors de la génération du fichier XML, de vérifier sa validité (champs obligatoires notamment) et afficher le cas échéant un message d'information ou d'erreur adapté.
- la configuration des messages d'erreur et d'information en plusieurs langues.
- La traduction de l'interface et des messages en fonction de la langue du navigateur
- La consultation d'un texte d'aide pour chaque champ sous la forme d'une info-bulle et/ou d'une boîte de dialogue
- De disposer de listes de sélection pour les champs qui sont adaptés à ce mode de saisie (ex. : mots-clés Inspire)
- L'autocomplétion et un remplissage automatique de champ en fonction d'une valeur (ex.: emprise géographique en fonction du nom - cf. maquette)


Une maquette a été réalisée. Elle couvre la majorité des fonctionnalités citées ci-dessus: http://www.cigalsace.net/mdEdit/0.06/
