Observations occasionnelles = contacts aléatoires

Tout ce qui n’est pas facultatif est obligatoire...

Le contact faune flore est un processus d’observation de la faune ou de la flore. 

Il est caractérisé par l’absence de protocole conduisant à l’observation. L’observation se fait de manière aléatoire dans le temps et dans l’espace : pas de méthode de prospection ou recherche, pas de constante (heure, durée, surface, date, température,…)

**Qualification de la donnée** (qualification possible au niveau du lot ou de l’enregistrement)

	- Contexte d’acquisition 
		- lot/jeu de données/étude (je pense que c’est la même chose)
			- id, nom, description
			- financeurs (facultatif)
			- rattachement à un programme : ATBI, Etude d’impact, Inventaire, etc.
			- propriétaire
			- donnée publique (oui/non) (facultatif ?)
		- protocole (= contact)	
	- Validation / Relecture
	- Diffusable/sensible. Attention, la donnée peut être diffusable dans certains contextes et dans d’autres non. Le terme de sensibilité semble plus approprié. Selon le contexte de diffusion, on se pose la question de savoir si on diffuse ou non les données sensibles. La notion de sensibilité amène aussi à une justification. Y a associer un champs texte ou une liste de justification ?
	- Export : sujet complexe qui va dépendre de nombreux paramètres difficiles à prédéfinir (utilisateur connecté et ses droits, son organisme, s’il est observateur oui/non de la donnée, si la donnée est publique oui/non, si la donnée est sensible oui/non, du statut de validation/relecture Chaque gestionnaire de l’instance GeoNature aura des besoins/choix différents). Cela est plus une fonctionnalité en fonction des droits et des choix qu'une info relative à la donnée ? A gérer au niveau de la donnée, des lots, des programmes ou autre ?
	- Suppression (oui/non)
	- Transmission (n-n ; à qui, date, etc...) ?
	- Date d'insertion et de mise à jour
	- Numérisateur (automatique)
	- Photo (avec légende et auteur) ?

**Contexte de l’observation**

	- mode opératoire (voir si on met ça au niveau de chaque occurrence de taxon ou si c’est du niveau de l’observation)
		- observation visuelle sans contact (oeil nu, jumelles), 
		- observation visuelle avec contact (cadavre, capture, piégeage, cueillette), 
		- écoute sur le terrain, 
		- enregistrement sonore,
		- prise de vue (photographie ou vidéo),
	- Temporalité = Quand?
		- date (date début, date fin ?)
		- heure : facultatif ?
		- Précision date (jour, mois, année) Normalement dans le contexte de saisie nouvelle par défaut on à une précision au jour
	- Localisation = Où ?
		- coordonnées x, y (on en reste au ponctuel)
		- communes, altitude = calculées
		- précision (= pointage, voir si autre option possible)
		- mode d’acquisition (pointage écran, GPS, d’après témoignage, autre ?)
	- Observateurs = Qui ?
		- N observateurs
		- Saisir la structure ou la calculer automatiquement en fonction des observateurs ?
		
**Occurrence de taxon** (information pour chacun des taxons de l’observation)
	
	- Taxon (cd_nom, nom_saisi, cd_ref_origine, version taxref ?)
	- Stade/phénologie/age
	- Sexe
	- Déterminateur
	- Prélèvement/herbier : à lier à un identifiant permettant un rattachement
	- Commentaire
	- critère(s) de détermination (pourquoi pas un champ libre car on ne fait ni filtre ni traitement sur ce champ qui est donc purement informatif. Son usage notamment dans le cadre de la définition de la validation de la donnée. Dans ce cas c’est facultatif) – Les critères sont extrêmement variés 	
	- Dénombrement (donnée très controversée dans le cadre d’un contact, peu utilisée en traitement. Doit faire l’objet d’un protocole pour permettre une utilisation pertinente. Inutilisable pour la flore car la notion d’individu est flou selon les espèces.. facultatif. Voir si doit être relié au sexe et age. Si oui difficile d’être générique Faune/Flore.

Ajouter un champs REMARQUES et intégrer un mécanisme de pseudo-champs sur un fonctionnement similaire à celui des attributs de TaxHub ?