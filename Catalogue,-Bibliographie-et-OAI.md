Le chercheur en littérature est confronté à deux problèmes importants : constituer sa bibliographie, consituter un corpus de travail. Pour l'un comme pour l'autre, il est recommendé d'utiliser les catalogues et ressources en ligne ainsi que les entrepots [OIA](https://fr.wikipedia.org/wiki/Open_Archives_Initiative).

La BnF a mis à disposition son propre entrepot OAI pour son Catalogue général et pour [Gallica](http://www.bnf.fr/fr/professionnels/recuperation_donnees_bnf_boite_outils/a.entrepots_oai_bnf.html). 
Il est indispensable de maîtriser la desciption de notice nomme [Dublin Code](https://fr.wikipedia.org/wiki/Dublin_Core).

Il existe un outil simple qui permet de faire une bibliographie personnelle, gratuit mais ne fonctionnant que sur Firefox ou fonctionnant séparémment : [Zotero](https://www.zotero.org/).

Ce sujet est réputé très technique et particulièrement abtrait.

# OBVIL

Sans engager toute la communauté Dramacode, l’OBVIL essaie que toutes les métadonnées utiles à des traitements soient contenues dans le [`<teiHeader>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-teiHeader.html), afin de distinguer ce qui est écrit et ce qui est su. Ainsi par exemple, le nom de l’imprimeur ou le lieu de première représentation peuvent être connus, mais pas imprimés. Ce sont des informations littéraires très importantes, mais il ne faudrait pas qu’un éditeur soit trop interventionniste et par exemple introduise des mentions contemporaines dans une page de titre historique, car on perdrait alors l’information de l’absence, qui est parfois signifiante. Le `<teiHeader>` est un lieu privilégié pour enregistrer tous ces champs d’information pour les traitements.