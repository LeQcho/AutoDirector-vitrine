# AutoDirector

**Assistance à la réalisation de conférences multicaméras sur Mac.** AutoDirector lit les niveaux des micros, prépare un cadrage et peut piloter la prise sur un Blackmagic ATEM Mini Extreme ISO G2. La régie reste sous le contrôle de l’opérateur.

![Illustration de la régie AutoDirector, avec un plan large au programme et un cadrage PTZ en prévisualisation](illustration-regie.svg)

## De la voix à l’antenne

- **Manuel** : l’opérateur choisit l’entrée en Preview et déclenche la prise.
- **Semi-automatique** : AutoDirector prépare le Preview à partir de la voix. La prise reste à la main de l’opérateur. Une option permet de prendre le Preview préparé depuis le pupitre ATEM.
- **Automatique armé** : l’application peut effectuer les coupes à la voix avec le pilotage PTZ désactivé. Les presets personnalisés définissent les actions permises par le mode.

La prise de parole s’appuie sur les niveaux OSC d’une Behringer X32, d’une XR18 ou de la Mini-console OSC. L’ATEM peut aussi être utilisé seul en manuel. Les intervenants, les sources et les cadrages restent associés dans des profils enregistrés.

## Sécurité de réalisation

En semi-auto, si la prochaine personne utilise la PTZ déjà au programme, le passage par un plan large permet de libérer la caméra avant de rappeler le cadrage Panasonic hors des deux bus. L’opérateur vérifie le cadre au multiview avant la seconde prise. **FREEZE Automation** suspend les commandes automatiques en attente et demande un nouvel armement après la reprise.

## État du projet

Application native SwiftUI pour Mac Apple Silicon et Mini-console OSC pour répéter sans console physique. La maquette historique reste utile pour explorer les scénarios, avec du matériel simulé. La qualification sur les consoles et la chaîne matérielle complète est en cours.

L’illustration utilise des données fictives. [Voir la fiche du portfolio](https://portfolio.quentincholier.fr/projets/autodirector.html)
