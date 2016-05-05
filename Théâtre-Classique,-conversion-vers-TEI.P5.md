Le corpus Théâtre Classique de Paul Fièvre est homgène, mais avec de l'historique. Comme une maison vénérable, on n'en déplace pas les murs sans précaution. Derrière, ce sont des lignes de code et des fonctionnalités qui se cassent, avec un public que l'on prive. Cette page énumère différents points qui seraient utiles pour faciliter la convergence des encodages. Il ne s'agit pas d'une manie d'informaticien qui ne veut voir qu'une tête (la sienne), mais d'un inventaire ordonné de pratiques qui simplifierait le code d'exploitation des fichiers. Les apports visés pour Théâtre Classique sont dans l’ordre :

* génération automatique d'epubs
* graphes de parole et navigations charline
* scénographie des entrées sorties

# SOUHAITABLE

* élément racine `<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:lang="fr">`, Paul dit que rien n'est bloquant
* encodage UTF-8, des outils ne supportent plus l'ISO (éditeur en ligne de GitHub), mais Paul dit que c'est bloquant pour lui
* `<titlePage>`(docTitle, docDate, docAuthor, docImprint...), permet de grouper ce qui peut constituer la page de titre d'un epub
* @type="acte" => @type="act", si on utilise @type="scene" sans accent, alors on est en anglais
* `<l id="2">` => `<l n="2" xml:id="l2">`, l'attribut id n'existe plus en TEI P5, l'attribut @xml:id est standard en XML, un parseur détecte automatiquement les doublons
* `<(apostrophe|dedicace|examen|preface...)>` => `<div type="$1">`

# FAIT 

* encodage UTF-8, des outils ne supportent plus l'ISO (éditeur en ligne de GitHub), mais Paul dit que qu'il ssouffre mais qu'il le fait
* élément racine `<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:lang="fr">`, Paul dit que c'est fait
* @type="acte" => @type="act", si on utilise @type="scene" sans accent, alors on est en anglais
* `<(apostrophe|dedicace|examen|preface...)>` => `<div type="$1">`

# LIVR&Eacute;
Tout est livré avec des révision sur les attributs des castItems. (PF le 30 avril 2016)
Exception fait de xmlId.
