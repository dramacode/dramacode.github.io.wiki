

* Les identifiants sont inscrits en XML dans l’attribut @xml:id.
* Un identifiant doit être strictement unique à l’échelle d’un fichier.
* Dans l’idéal, un patron identifiant doit être compréhensible par un humain, se ranger automatiquement en ordre alphabétique selon la séquence de la pièce, mais, ne pas être un pur numéro séquentiel qui résiste mal aux suppressions et insertions.
* L’acte I `<div type="act" xml:id="I" n="1">` portera l’identifiant I, de même pour II, III, IV, V.
* Le premier intermède `<div type="interlude" xml:id="i">` portera l’identifiant petit i, et ainsi de suite pour les suivants : ii, iii… Distinguer les intermèdes est important pour les traitements, les paroles inscrites sont souvent destinées à être chantées, et non dites, ce qui change le type de langue. De même, les personnages qui apparaissent ne sont généralement pas liés à l’intrigue principale, ce que doit savoir un moteur de graphe.
* Un prologue non numéroté portera la lettre minuscule a.
* Un épilogue (exemple ballet à la fin du Bourgeois gentilhomme) portera la lettre petit z.
* Dans un acte (ou intermède), les scènes sont numérotées séquentiellement sur deux chiffres `<div type="scene" xml:id="II03" n="3">` « Acte II scène 3 ».
* Dans une scène (ou dans certains prologues ou intermèdes courts), les répliques sont numérotées séquentiellement (pas de 0 initial, trop lourd, une scène pouvant comporter 0 à plus de 100 répliques) `<sp xml:id="IV05-5" who="tartuffe">`  « Acte IV scène 5, 5e réplique » (Tartuffe)
* Les identifiants de vers sont construits à partir de leur numérotation. Conformément à la spécification xml, l’identifiant doit commencer par une lettre, car en effet, il n’y a pas de numéro naturel dans un texte (page ? vers ? paragraphe ? mot ?…)
Question à discuter, par quelle lettre faire commencer l’identifiant d’un vers ?
* l ? logique TEI `<l n="102" xml:id="l102">`, ce qui assure qu’il n’y a pas de collision avec d’autre composants textuels (mot=`<w>`, paragraphe=`<p>`, page =`<pb>`…)
* ou v ? pour vers ? (pas encore de collision TEI)
IG: je vote pour l, parce que l'anglais est la langue de circulation TEI la plus répandue, mais je conçois que l'argument soit discutable... En tout cas, l assure une plus grande lisibilité par les non-francophones, qui peuvent avoir besoin d'interroger nos textes.