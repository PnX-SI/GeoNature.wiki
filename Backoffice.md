Un backoffice doit permettre l'administration du contenu de certaines tables de GeoNature2.
Les droits d''accès au backoffice sont gérés par UsersHub comme une application à part entière.
Si on souhaite une granularité plus fine, les administrateurs du backoffice devront pouvoir gérer les droits de chacun des utilisateurs ou groupe d'utilisateurs table par table.

Liste des tables à administrer (à compléter)
--------------------------------------------

* **cor_role_droit_entite** :  Cette table permet de définir qui peut modifier quoi dans le backoffice. En gros qui peut intervenir sur quelle table et avec quel niveau de droit. Chaque niveau de droits, table par table (entités) correspond à une action (Create, Read, Update, Delete? ). Le contenu de cette table ne devrait être modifiable que par les administrateurs de GeoNature.

* **bib_programmes** = les programmes sont des objets généraux pouvant englober des lots de données et/ou des protocoles (à discuter pour les protocoles). Exemple : ATBI, rapaces, plan national d'action, etc...

* **bib_lots** = Un lot est un jeu de données ou une étude et chaque observation est rattachée à un lot. Le lot permet de qualifier les données auxquelles il se rapporte (producteur, propriétaire, gestionnaire, financeur, donnée publique oui/non). Un lot peut être rattaché à un programme. Un backoffice de geonature V2 permet une gestion des lots.';

* **cor_role_lot_application** : une observation réalisée par exemple avec le contact faune doit être rattachée à un lot de données. Dans le formulaire de saisie de cette observation, il n'est pas opportun de proposer tous les lots de données existants car ils peuvent être nombreux. Cette table permet de filtrer pour chaque utilisateur logué et pour chaque module GeoNature (un module GeoNature = une application dans UsersHub), les lots disponibles. Par exemple pour un contact faune dans le cadre d'un ATBI, un naturaliste ou un chercheur partenaire se verra proposer uniquement le lot correspondant à son jeu de données. S'il participe à une autre étude, il se verra proposer également un autre lot de données. A lui de choisir le bon lot de données avant de commencer la saisie de ses observations.
