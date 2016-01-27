#Genre d’une pièce

La théorie des genres a une longue histoire que les humanités numériques ne trancheront pas. Il est indispensable d’enregistrer l’intitulé tel que l’auteur l’indique sur le livre imprimé, mais, on observe que derrière l’apparente variété ([jusqu’à 80](http://cesar.org.uk/cesar2/titles/index.php)), les genres les plus massivement représentés sont [la tragédie et la comédie](http://theatre-classique.fr/pages/programmes/tableauCroise.php?l=genre&c=vers), d’autant plus si la tragi-comédie est ramenée à la tragédie, ou la farce à la comédie. La question simple à résoudre, c’est de spécifier où inscrire cette information dans un fichier XML/TEI.P5. Le vrai problème vient ensuite, c’est d’arrêter une liste de termes si possible close pour rapprocher les genres proches, notamment lorsque l’on veut faire des statistiques comparées (ex : proportion des sexes selon les genres).

    <!-- Enregistrer le genre d’une pièce dans le <teiHeader> d’un fichier XML/TEI.P5  -->
    <TEI xmlns="http://www.tei-c.org/ns/1.0" xml:lang="fr">
      <teiHeader>
        <profileDesc>
          <textClass>
            <keywords>
              <!-- 
    D’autres termes peuvent être librement ajoutés, 
    par exemple pour le lieu où se passe l’histoire, le théâtre de la première,
    cela demande à fixer une liste close de valeurs pour l’attribut @type.
    Le contenu de l’élément est libre, ce qui permet d’enregistrer l’intitulé
    exact voulu par l’auteur.
    L’attribut @subtype permet d’arrêter une liste de valeurs regroupantes pour les
    applications et les analyses.
    -->
              <term type="genre" subtype="comedy">Comédie ennuyeuse</term>
            </keywords>
          </textClass>
        </profileDesc>
      </teiHeader>
    </TEI>

