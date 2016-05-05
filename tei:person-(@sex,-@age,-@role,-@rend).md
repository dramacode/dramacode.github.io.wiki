# Qualités des personnages

## obligatoire ou optionnel ?

Le système d’étiquetage doit permettre à plusieurs systèmes de trouver les catégories dont il a besoin sans embêter les autres. 

Théâtre classique : la liberté d'expression dans le cadre des données informatiques rend vite un catalogue inexploitable. 

OBVIL : ce qu’on ne sait pas, il faut le taire (Wittgenstein). La catégorisation obligatoire ne fait que manifester les limites des catégories, et alourdit le travail. Ne marquer que ce qui est utile au moment où l’on s’en sert, et où l’on peut vérifier l’information. Cela évite les discussions théologiques sur le sexe des anges (inconnu ? non applicable ? ou mauvaise question ?). Les étiquettes n’essaient pas de dire ce qu’un personnage est, mais comment il est par rapport aux entres dans l’univers de sa fiction.



## @sex

### Théâtre classique

Paul Fièvre a depuis longtemps appliqué sa doctrine à une très large échelle en ajoutant un attribut `@civil` aux `<role>` dans une `<castList>`. Valeurs {M, F, G} masculin, féminin, groupe. Y compris pour les dieux et allégories. Les demi-dieux sont qualifiés en humain (à discuter). La Renommée et La Guerre sont féminins.... Nota : Le neutre n'existe pas car il n'est pas présent en langue. Exemples de groupes :"archers, peuple, soldats, bergers "... Le groupe est neutre car il peut être délicat de se prononcer pour plusieurs cas.
L'attibut @civil a été converti en @sex avec ISO 5218:1977 Échange d'information -- Représentation des sexes humains ; 0 indique "inconnu" ; 1 indique "masculin" ; 2 indique "féminin" ; et 9 indique "ne s'applique pas", fin avril 2016, afin de se conformer à l'OBVIL.

### OBVIL

TEI promeut une spécification ISO pour la valeur de l’attribut @sex
http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-data.sex.html
1 : homme ; 2 : femme ; 0 : inconnu ; et 9 : non applicable.
Les valeurs 0 et 9 sont peu intéressantes pour l’analyse, le principe le plus important semble de ne pas forcer à sexuer tous les personnages, @sex doit être optionnel.

## @age

### Théâtre classique

Valeurs {E,A,V} Enfant, Adulte, Vieux. Les dieux sont tous adultes y compris Amour et Chérubin. Il y a très très peu de vieux et d'enfants. Il faudra étudier la valeur "Jeune" entre Adulte et Enfant mais la difficulté est de qualifier le jeune: exemple un jeune n'est plus un enfant mais un parent est présent dans la castList.
Theatre classique a revu, fin avril 2016, ses quatre valeurs : E pour Enfant, J pour Jeune, A Adulte (valeur par défaut), V Vieux. 
Les valeurs sont extraites du libellé <role> ou déduites de la situation du <role> : Don rodrigue et Chimène sont "jeunes" leurs pères sont sur scène. Les deux pères ont une différence d'age notoire sans qu'on puisse la quatifier. L'adulte est une personne en responsabilité socime et/ou professionnelle, Le jeune est en passe de dévenir un adulte par un mariage, un combat, une prise de fonction. Le vieux et l'enfant sont usuellement mentionnés comme tels. [PF]   

### OBVIL

Adulte est une valeur par défaut qu’il n’est pas nécessaire de préciser, il semble que les âges les plus importants sont : jeunes mariables, vieux barbons, enfants. Proposition de valeurs, non répétables, optionnelles, en ordre de fréquence {junior, veteran, cadet, senior}.

## @role

### Théâtre classique

@type – valeurs {H,D,A, F} Humain, Dieu, Allégorie. Cette liste est finie mais il manque une entrée pour Animal. Nota : on peut se chamailler sur Allégorie et Personnification. "F" pour fantôme et Ombre.

@statut (statut social) – valeurs : liste non finie. Usuellement ce qui est porté dans la description du rôle. Princesse et Prince sont libellés "prince" car le sexe les distingue. Empereur et roi sont distingués, le libellé "souverain" plus générique n'est pas employé. La femme d'un roi est "roi" aussi, la femme d'un empereur est "empereur". Il y a des entrées pour confidente et confident, qui sont donc à aligner. Pour les bourgeois, le métier est noté quand il est connu sinon c'est le générique "bourgeois" : certaines corporations sont intéressantes à remarquer comme notaire, médecin, commerçant, commissaire, exempt, avocat, paysan. Pour les nobles, le rang de noblesse est noté sinon c'est "aristocrate". La gente des domestiques sont représentés par un nombre importants de valeurs distinctes : laquais, valet, domestique, page (hmm! c'est un noble parfois), esclave, confident, femme de chambre (...). Il y a aussi la problématique de la soldatesque : de soldat et archer, à officier, lieutenant, capitaine, commandeur, général. Le libellé "sergent" est problématique : soldat et officier de justice. Les CSP contemporaines n'ont pas de pertinence.

@stat_amour (statut amoureux)  – valeurs {néant, NULL, amoureux, <nom du personnage>}. Attribut aux contours et d'un emploi non stabilisé. Exemple, dans Iphigénie doit on noter que Clytemnestre et mariée avec Agamemnon car la nature de leur relation a un fort impact sur l'action, idem pour Tartuffe et Le Malade imaginaire. D'un autre côté, le mariage est-il un statut amoureux ? Le statut marital n'est donc pas pris en charge en tant que tel. Dans les comédies, cela est important car il y a pas mal de jeune veuves et de vieux veufs. Georges, qui est notre {masculin, humain,commandeur, adulte non vieux} doit prendre position.


### OBVIL

Si Zorro rencontrait Superman, lequel serait le plus fort ? Tout héros est relatif. Il semble important de commencer par rendre comparables des personnages dans des univers imaginaires différents. Première proposition de mots clés, optionnel non répétable : {inferior, exterior, superior}.



