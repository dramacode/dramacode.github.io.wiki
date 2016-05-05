La **didascalie** ou indication de scène est une information qui n'est pas prononcée sur scène. La définition que l'on peut trouver sur [Wikipedia](https://fr.wikipedia.org/wiki/Didascalie_%28th%C3%A9%C3%A2tre%29) fait le tour de la question. 
Par ailleurs, la TEI.P5 recommande l'utilisation de la balise [`<stage>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-stage.html).
La personne encodant un texte de théâtre en XML suivant la DTD TEI doit faire le part des choses en se posant quelques questions : 
* l'entête de scène avec sa liste de personnage est-elle une disdascalie ?
* Est-il utile d'utiliserl'attibut type ?

# OBVIL

Les propositions suivantes n’engagent pas toute la communauté dramacode mais conduisent les projets d’édition de l’OBVIL (ainsi que la bibliothèque dramatique du CELLF). Il ne s’agit pas d’une doctrine littéraire mais de propositions assez cohérentes pour être mémorables, comme une grammaire que l’on parle sans besoin de la remettre en cause à chaque phrase.

[Remarque PF : Qui est OBVIL ? Est ce que les propositions OBVIL ont fait l'objet de décisions formelles par un comité idoine. Sinon il convient de signer avec ses initiales.]

Nous accordons aux types de didascalies distinguées par Wikipedia, en conséquence d’une définition plus large. Un texte imprimé de théâtre s’adresse d’abord à une troupe de théâtre. Une didascalie est tout ce qui est écrit, qui ne se prononce pas, et qui n’est pas autre chose (page de titre, préface…). De cette définition négative il résulte que beaucoup de composants textuels sont des didascalies, correspondant à plus d’un élément XML/TEI :

* La distribution ou liste de personnages en tête de pièce [`<castList>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-castList.html) est une didascalie à destination de la troupe pour annoncer les rôles, emplois, et relations. La dramaturgie automatique a besoin de cette information, de manière plus précise et plus structurée.
* La distribution de scène relève de la didascalie ; le titre d’acte, de tableau ou de scène, aussi. Il en résulte que l’on peut se demander si on ne peut pas mettre la liste de personnages dans le “titre” [`<head>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-head.html). Ce qui nous conduit ici n’est pas une définition philologique mais un point de vue pratique. On considère qu’un automate courant construit une table des matières par le contenu de l’élément `<head>`. L’OBVIL estime que le titre en table est juste le numéro de scène « Scène 1. », et non « Scène 1. Phèdre, Hippolyte. », car la liste des personnages peut être diversement longue et mêlée d’autres indications scéniques. La liste de personnages en tête de scène est donc contenue dans un élément [`<stage>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-stage.html) qui est juste après le `<head>`. Cette structure ne doit pas présumer d’une présentation typographique (ex : le tout sur une ligne). La dramaturgie automatique a besoin de cette information, de manière plus précise et vérifiée.
* Les noms de personnages en tête de réplique [`<speaker>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-speaker.html) sont des didascalies, raison qui justifie TEI de ne pas y autoriser [`<stage>`](http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-stage.html) (comme on ne peut pas mettre un paragraphe dans un paragraphe). Il en résulte que les mots qui ne sont pas des noms de personnage ont le même statut de didascalie, les distinctions ne sont que typographiques.
<br/>`<speaker>Pipi <hi rend="i">et</hi> quatorze, <hi rend="i">riant</hi></speaker>`

