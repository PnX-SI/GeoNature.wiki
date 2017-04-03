Observations occasionnelles = contacts aléatoires

Tout ce qui n’est pas facultatif est obligatoire...

Le contact faune flore est un processus d’observation de la faune ou de la flore. 

Il est caractérisé par l’absence de protocole conduisant à l’observation. L’observation se fait de manière aléatoire dans le temps et dans l’espace : pas de méthode de prospection ou recherche, pas de constante (heure, durée, surface, date, température,…)

**Contexte de l’observation**

	- mode opératoire : A discuter ; voir si on met ça au niveau de chaque occurrence de taxon ou si c’est du niveau de l’observation ?
		- observation visuelle sans contact (oeil nu, jumelles), 
		- observation visuelle avec contact (cadavre, capture, piégeage, cueillette), 
		- écoute sur le terrain, 
		- enregistrement sonore,
		- prise de vue (photographie ou vidéo),
	- Temporalité = Quand?
		- date (not null) : date début, date fin ?
		- heure (facultatif)
		- Précision date ? : (jour, mois, année) Normalement dans le contexte de saisie nouvelle par défaut on à une précision au jour
	- Localisation = Où ?
		- coordonnées x, y (not null) : on en reste au ponctuel
		- communes (not null), 
		- altitude (not null) : calculées par le service IGN, peut-être fourni ou corrigée par l'utilisateur,
		- précision (not null) : = point par défaut, voir si autre option possible. Il existe deux notions différentes de précision : soit métrique = distance (integer) soit contextuelle (pointage, pdop GPS, maille, commune, jardin, lieu-dit, témoignage, etc...). Dans le cas du contact la précision peut être fixée à une valeur par défaut.
		- mode d’acquisition (1-n) : pointage écran, GPS, coordonnées transmises ; cette information peut être déduite du formulaire.
	- Observateurs = Qui ?
		- observateurs (n-n)
		
**Occurrence de taxon** (information pour chacun des taxons de l’observation)
	
	- Taxon (cd_nom, nom_saisi, cd_ref_origine, version taxref ?) (not null)
	- Stade/phénologie/age (1-n) : spécifique à chacun des 3 groupes : vertébrés, invertébrés, flore
	- Sexe (1-n) : male, femmelle, indéterminé
	- Déterminateur (facultatif): texte libre
	- Prélèvement/herbier (not null) : boolean 
	- info prévèvement (facultatif) : liaison à un identifiant ou autre info permettant un rattachement
	- Commentaire (facultatif)
	- critère(s) de détermination : pourquoi pas un champ libre car on ne fait ni filtre ni traitement sur ce champ qui est donc purement informatif. Son usage notamment dans le cadre de la définition de la validation de la donnée. Dans ce cas c’est facultatif) – Les critères sont extrêmement variés.
        - information concernant la reproduction (0-n): ne concerne pas la flore. Pas d'interprétation (de type reproduction probable, reproduction certaine), rester factuel (accouplement, ponte, nid garni, couvaison, observation de jeunes ou d'immatures, comportement spécifique). La liste est généralement spécifique à chacun des groupes taxonomiques.
	- Dénombrement (donnée très controversée dans le cadre d’un contact, peu utilisée en traitement. Doit faire l’objet d’un protocole pour permettre une utilisation pertinente. Inutilisable pour la flore car la notion d’individu est flou selon les espèces.. facultatif. Voir si doit être relié au sexe et age. Si oui difficile d’être générique Faune/Flore.

**Qualification de la donnée** (qualification possible au niveau du lot ou de l’enregistrement)

	- Contexte d’acquisition
		- lot/jeu de données/étude (je pense que c’est la même chose)
			- id, nom, description
			- financeurs (facultatif)
			- propriétaire (not null)
			- donnée publique : oui/non 
			- transmission (n-n) : à qui, date, remarques, etc... Niveau lot ou occurence de taxon ?
		- protocole (= contact)
		- rattachement à un programme (facultatif): ATBI, Etude d’impact, Inventaire, etc. Niveau lot ou occurence de taxon ?
	- Validation / Relecture
	- Diffusable/sensible (not null)(oui/non). Attention, la donnée peut être diffusable dans certains contextes et dans d’autres non. Le terme de sensibilité semble plus approprié. Selon le contexte de diffusion, on se pose la question de savoir si on diffuse ou non les données sensibles. La notion de sensibilité amène aussi à une justification. Y a associer un champs texte ou une liste de justification ?
	- Export : sujet complexe qui va dépendre de nombreux paramètres difficiles à prédéfinir (utilisateur connecté et ses droits, son organisme, s’il est observateur oui/non de la donnée, si la donnée est publique oui/non, si la donnée est sensible oui/non, du statut de validation/relecture Chaque gestionnaire de l’instance GeoNature aura des besoins/choix différents). Cela est plus une fonctionnalité en fonction des droits et des choix qu'une info relative à la donnée ? A gérer au niveau de la donnée, des lots, des programmes ou autre ?
	- Suppression (not null) : oui/non non par défaut 
	- Date d'insertion et de mise à jour (not null) : trigger
	- Numérisateur (not null) : automatique = utilisateur logué
	- Media (n-n) (facultatif) : voir si avec légendage possible et auteur ? Plus complexe en mobile

Ajouter un champs REMARQUES et intégrer un mécanisme de pseudo-champs sur un fonctionnement similaire à celui des attributs de TaxHub ?

Ajouter la possibilité de joindre une photo ?

## REMARQUES AMANDINE SAHL ##

- Pourquoi mode d’acquisition (1-n). Ce n'est pas plutôt du 1..1 ???

- Pour ce qui est du mécanisme des pseudo champs je suis assez favorable même si c'est dangereux. Par contre il faudrait qu'il soit dépendant du groupe taxonomique (comportement pour l'ornitho) comme Stade/phénologie/age.

- Je ne comprends pas pourquoi Stade/phénologie/age et age sont en  (1-n) et décorrélés du dénombrement.

- Critère(s) de détermination : je ne suis pas du tout favorable à un champ libre