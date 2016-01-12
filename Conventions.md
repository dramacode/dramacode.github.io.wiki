

Ces consignes concernent le traitement de texte ou l’édition XML afin de produire un texte de référence. Il faut distinguer ces consignes de la présentation à la publication, notamment pour les majuscules et petites capitales. Ces règles sont suivies par la bibliothèque dramatique et le projet Molière de l’OBVIL.

# Texte
## Encodage et  ligatures

* encodage unicode
* oe > œ

## Ponctuation

* Espaces insécables à conserver devant les ponctuations doubles (: ; ? !)
* ... > …

## Typographie

* Conserver l’italique
* Conserver la variation des capitales du texte original (typographie XVIIe) mais, pas de titres ou de nom de personnage tout en capitales (information de présentation réglée à la publication), ne pas utiliser de styles avec un rendu en capitales (risque de mélanges entre minuscules et majuscules)
* Conserver et distinguer les sauts de lignes et le découpage des paragraphes

## Intitulés

* Dénomination exacte propre à chaque scène et acte (Scène Première), avec capitales initiales
* Dénomination exacte pour acteurs / personnages
* Conserver les noms des interprètes quand ils sont mentionnés sur l'édition imprimée

# Stylage d’une pièce de théâtre

## Règles générales

Voici quelques règles générales à respecter lors du stylage d’une pièce de théâtre : 

* Activer le symbole du paragraphe (¶) lors du stylage. 
* Tous les paragraphes vides doivent être supprimés.
* Dans les pièces en prose, les vers doivent être mis en italique.
* Sur la page de titre mettre le nom de l’auteur, le sous-titre et la mention « Avec Privilège du Roi » en italique.
* ! Un paragraphe = un style !

Ex 1 :Argan, Malade Imaginaire = un paragraphe

*  Argan = &lt;role> et sur une autre ligne  
*  Malade Imaginaire = &lt;roleDesc>

Ex 2 : Louison : Ah, mon Papa, vous m’avez blessée ! ''Elle contrefait la morte''.

*  Faire un saut de ligne avant la didascalie pour lui appliquer le style <stage> 

Ex 3 : Exception : Argan ''seul dans une chambre''  =<speaker> et <stage>  

*  On n’applique pas le style &lt;stage> à la didascalie car le langage TEI ne l’autorise pas. Cependant, on marque la distinction avec le nom du personnage en conservant l’italique.  

## Procédure à suivre pour le stylage

Tout d’abord, supprimer tous les paragraphes vides. 

Page de titre : 

*  Appliquer &lt;docTitle> au titre de la pièce ainsi qu’au sous-titre (ex : Le Malade Imaginaire  ''Comédie ''mêlée de musique et de danses)
*  Appliquer &lt;docAuthor> au nom de l’auteur (ex :  ''Par Monsieur de MOLIÈRE'')
*  Appliquer &lt;docImprint> aux indications sur l’impression (ex : édition de 1675)  

Corps du texte : 

* Si une dédicace précède la pièce, appliquer Titre 2 au titre de la dédicace et styler le texte en Normal comme celui-ci est en prose. 
* Appliquer le Titre 1 au titre de la pièce précédant l’Acte I ou le Prologue
* Appliquer le style Acte au titre « Prologue » ou « Acte »
*  Le titre de la liste présentant les personnages au début du texte est stylé en Titre 2. La description des rôles est stylée en deux parties : le nom du personnage porte le style &lt;role> et la description &lt;roleDesc> (cf. exemple dans  ''Règles générales'')
* Styler le texte du Prologue comme le texte de la pièce : 
    * la liste des personnages en début de scène ou d’intermèdes est stylée en &lt;stage>
    * le texte en prose en Normal, 
    *  les vers en &lt;l.n>
    *  les vers rompus en &lt;l.n> (pour la première partie du vers) et &lt;l.part>,  
    *  les locuteurs sont stylés en &lt;speaker>, 
    *  les didascalies sont en &lt;stage>
    *  si un titre non-hiérarchique (ex : Lettre) apparaît dans le texte d’une scène, le stylé en &lt;label>
    * si dans une réplique certains passages sont en italique (ex : propos rapportés, langue étrangère, etc.) celui-ci doit être conservé
* La mention indiquant la fin d’un Acte (ex : ''Fin du premier Acte'' ) est stylée en &lt;trailer>  

## Récapitulatif éléments et correspondants sur la feuille de styles

* Titre et sous-titre sur la page de titre = &lt;docTitle>
* Éléments concernant l'impression sur la page de titre (dont la mention "Avec privilège du Roi") = &lt;docImprint>
* Nom de l'auteur sur la page de titre = &lt;docAuthor>
* Date sur la page de titre = &lt;docDate>
* Titre de la pièce précédent l'Acte I ou le Prologue = <b>Titre 1</b>
* Titre dédicace, liste personnages = <b>Titre 2</b>
* Titre d'acte (incluant le titre "Prologue") = <b>Acte</b>
* Sous-titre à l'intérieur d'un acte ou d'un prologue = <b>Scène</b>
* Titre non hiérarchique (ex. : "Fin du premier acte", "Lettre", etc.) = &lt;label>
* Paragraphe en prose = <b>Normal</b>
* Didascalie = &lt;stage>
* Liste des personnages en début de scène = &lt;stage>
* Nom du locuteur = &lt;speaker>
* Vers = &lt;l.n>
* Vers rompu = &lt;l.part> Dans les vers rompus, la première partie du vers est stylée en l.n
* Liste des personnages avant le début de la pièce = &lt;role> (pour le nom du personnage) ; &lt;roleDesc> (pour la description du rôle)

# Rendu automatiques

Cette section recommande des styles CSS pour différents éléments textuels, selon les conventions de la typographie classique. Attention, il ne faut pas utiliser ces présentations au moment de l’établissement du texte, notamment pour les capitales.

## Dans les pièces de théâtre

* Dans la page de titre, sous-titre &lt;titlePart type="sub">, italique
* Nom du personnage dans la liste des personnages en début de pièce &lt;role>, petites capitales
* Nom de l'acteur dans la liste des personnages en début de pièce &lt;actor>, pas de distinction typographique
* Titre d'une division de type "acte" div[@type='act']/head, capitales
* Titre d'une division de type "scene" div[@type='scene']/head, capitales et en italique
* Niveau de titre non structurant &lt;label>, italique centré
* Didascalie &lt;stage>, italique
* Nom des personnages &lt;speaker>, majuscules diminuées (supprimer al capitalisation), sans point à la fin 
* Liste des personnages en début de scène &lt;stage>, petites capitales

## Particularités des livrets et passages de ballet

* Titre d'une division de type "scene" (head) en capitales (corps plus petit que pour titre d'une division de type "acte")
* Titre d'une division à l'intérieur d'une scène (type "Intermède", "Entrée de ballet", etc.) en petites capitales
* Niveau de titre non structurant &lt;label>, italique centré et en petites capitales
* Didascalie &lt;stage> ne sont pas en italique (pas de distinction typographique)
* Vers (paroles chantées) en italique
