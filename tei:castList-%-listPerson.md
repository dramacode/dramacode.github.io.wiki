#Listes liminaires
##Déclaration liminaire de la liste des personnages
###Utilité

Inséré à l'intérieur de l'élément `castList`, l'élément `listPerson` ne se substitue pas à la liste liminaire des personnages (`castItem`) telle qu'elle est imprimée. Il la complète, et permet 

  * de décrire les propriétés (âge, sexe, rôle) des différents personnages de la pièces, là où les attributs des éléments `role` contenus dans les `castItem` ne permettent pas préciser la propriété décrite (si l'on utilise un attribut `@rend` global), ou "enfreignent" le schéma TEI (si l'on utilise un attribut pour chaque propriété)
  * de définir les différentes identités sous lesquelles un même personnage peut se présenter
  * de décrire les relations entre les personnages au sein de l'intrigue.
  
###Exemples


	<listPerson>
		<person xml:id="a" sex="H"/>
		<person xml:id="b" sex="F"/>
		<person xml:id="c" sex="F"/>
		<listPerson type="identities">
			<person corresp="#a" xml:id="a-F" sex="F"/>
		</listPerson>
		<listRelation type="relations">
			<relation active="a" passive="b" type="love" xml:id="a-love-b" change="#IV01"> </relation>
		</listRelation>
		<listRelation type="information">
			<relation active="c" passive="a-love-b" type="unaware" change="#I02-12"/>
		</listRelation>
	</listPerson>
	
###Éléments utilisés

####`listPerson`

  * Contenu dans

    * `castList`

  * Contient
    * `person`. Liste les personnages de la pièce.
	* `listPerson[@type='groups']` (optionnel). Liste les groupes de personnages
    * `listPerson[@type='alternative-identities']` (optionnel). Liste les identités empruntées par les personnages (déguisement, travestissement, etc.).
    * `listPerson[@type='successive-identities']` (optionnel). Liste les identités véritables endossées successivement par les personnages (vieillissement,  changement de position sociale ou de sexe, métamorphoses diverses, etc.).
    * `listRelation[@type='relations']` (optionnel). Liste les relations entre les personnages à l'intérieur de l'intrigue.
    * `listRelation[@type='information']` (optionnel). Indique si les personnages sont au courant d'une relation entre d'autres personnages ou d'une identité. Par défaut 
    	* seul le personnage qui emprunte une identité est au courant de son identité véritable, tous les autres croient (`believe`) à l'identité d'emprunt (`listPerson[@type='alternative-identities']/person`)
    	* tous les personnages sont au courant (`aware`) de toutes les relations entre tous les personnages (`listRelation[@type='relations']/relation`))et de toutes les identités successives d'un personnages (`listPerson[@type='successive-identities']/person`)
    	

####`listPerson/person`
  * Contenu dans
    * `listPerson`
  * Attributs
    * `@age` (optionnel)
    * `@sex` (optionnel)
    	* `"M"`	
    	* `"F"`	
    	* `"O"`	
    	* `"N"`	
    	* `"U"`	
    * `@role` (optionnel)
		
		Séparés par des espaces
		
	* `@xml:id`
		* `nom du personnage en minuscule sans accents, espaces converties en "-"` 
		
	* `@copyOf`
		* id des personnages équivalents dans d'autres pièces traitant le même sujet (séparés par des espaces)
		
####`listPerson[@type='groups']`
  * Contenu dans

    * `listPerson`

  * Attributs  
  	* `@type`
		* `"groups"`
		
  * Contient
	* `listPerson`. Définit un groupe de personnages
    	    	
####`listPerson[@type='groups']/listPerson`

  * Contenu dans

    * `listPerson[@type='groups']`

  * Attributs  
  	* `@xml:id`
		* Identifiant faisant référence à l'unité du groupe ("romains", "albains")
  * Contient
    * `person`. Liste les personnages appartenant à ce groupe.
	* `listPerson`. Liste les sous-groupes de personnages


####`listPerson[type='groups']/listPerson/person`
  * Contenu dans
    * `listPerson`
  * Attributs		
	* `@corresp`
		* id du personnage
		
####`listPerson[@type='alternative-identities']`
  * Contenu dans

    * `listPerson`
    
  * Attributs

    * `@type`
    	* `"alternative-identities"`
  * Contient
    * `person`. Définit une identité d'emprunt.

####`listPerson[@type='successive-identities']`
  * Contenu dans

    * `listPerson`
    
  * Attributs

    * `@type`
    	* `"successive-identities"`
  * Contient
    * `person`. Définit une nouvelle identité.

    
####`listPerson/listPerson[@type='alternative-identities|successive-identities']/person`
  * Contenu dans
    * `listPerson[@type='alternative-identities|successive-identities']`
  * Attributs
    * `@age` (optionnel)
    * `@sex` (optionnel)
    	* `"M"`	
    	* `"F"`	
    	* `"O"`	
    	* `"N"`	
    	* `"U"`	
    * `@role` (optionnel)

		Séparés par des espaces
	
	* `@change` (s'applique uniquement aux identités successives)	
  		* id de la partie de la pièce (acte, scène, vers, etc.) au début de laquelle cette identité remplace l'identité précédente.
		
	* `@xml:id`
		* `id du personnage` + `-` + `valeur de @age` + `-` + `valeur de @sex` + `-` + `valeur de @role` (sans les espaces)
    * `@corresp`
    	* id du personnage qui possède cette identité, définie dans `//castList/listPerson/person/@xml:id`
		
####`listRelation`
  * Contenu dans
    * `listPerson`
  * Attributs
  	* `@type`  
  		* `"relations"`
  		* `"information"`
  * Contient
    * `relation`

####`listRelation[@type='relations']/relation`
  * Contenu dans
    * `listRelation[@type='relations']`
  * Attribut
    * `@active`, `@passive`, `@mutual`
    	* liste des id des personnages impliqués dans la relation, séparés par des espaces.
    * `@type` 
    	* `"love"`
		* `"engaged"`
    	* `"married"`
  	    * `"childof"`
  	* `@change` (optionnel)
  		* id de la partie de la pièce (acte, scène, vers, etc.) au début de laquelle cette relation cesse d'exister.
  	* `@xml:id`
  		* `valeur de @active` + `-` +	`valeur de @mutual` + `-` + `valeur de @type` + `-` + `valeur de @passive` (sans les espaces)		
  		Mort d'un personnage


####`listRelation[@type='information']/relation`
  * Contenu dans
    * `listRelation[@type='information']`
  * Attribut
    * `@active`
    	* liste des id des personnages qui sont au courant, ignore ou croit à une relation ou à une identité, séparés par des espaces.
    * `@passive`
    	* id de la relation ou de l'identité
    * `@type` 
    	* `"aware"`
    	* `"unaware"`
  	    * `"believe"`
  	* `@change`
  		* id de la partie de la pièce au début de laquelle les personnages sont informés de cette relation (si `@type='unaware'`) ou cesse de croire à cette relation ou à cette identité d'emprunt (si `@type='believe'`)

##Déclaration liminaire de la liste des accessoires
###Utilité
La déclaration liminaire de la liste des accessoires assigne un attribut `@xml:id` aux différents accessoires qui seront utilisés dans la pièce, notamment à ceux qui créent une liaison d'objet entre deux configurations (cf. le wiki `Configurations.md`)
###Exemples
	<list type="props">
		<item xml:id="letter"/>
	</listPerson>

###Éléments utilisés
####`list`
  * Contenu dans
    * `castList`
  * Attributs
  	* `@type`  
  		* `"props"`
  * Contient
    * `item`

####`item`
  * Contenu dans
    * `list[@type="props"]`
  * Attributs
  	* `@xml-id`  


