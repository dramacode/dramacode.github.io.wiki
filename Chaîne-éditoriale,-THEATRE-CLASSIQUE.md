Un ensemble d'opérations manuelles décrites ci dessous permettent d'encoder un fichier TEI.

*     Ouverture du document + Ctrl-A + Ctrl-C + Fermeture du document
*     Ouverture de Notepad++, Ctrl-V
*     Positionnement sur le premier vers Remplacer **\r\n** par **</l>\r\n\t<l id="">**
*     Se déplacer sur chaque entête de scène et d'acte utiliser les macro notepad++ prévues à cet effet
*     Retourner au début du texte : Traitement de l'entête du fichier XML/TEI (copier./coller depuis un existant) : titre, auteur, préface, privilège, castlist, métadonnées etc...
*     Sélectionner pour chaque personnage "\t<l id="">NOM_DU_PERSONNAGE</l>" par "</sp>\r\n<sp who="NOM DU PERSONNAGE"><speaker>NOM DU PERSONNAGE.</speaker>"
*     Aller à la fin du fichier : insérer la fin de fichier XML
*     Enregistrer et tester la conformité avec Firefox, corriger tant que anomalie.
*     Numérotation des vers et repérage des didascalies (macro qui fait <stage></stage> sur une ligne), ajustements divers.
*     Vérification du comptage tous les 100 vers avec l'outil-maison numvers.php
*     Insertion de notes et corrections orthographiques.
*     Passage dans différents programmes de Théâtre classique dont edition.php , vérification du libellé des entête de scènes.
*     REvu une dernière fois de l'entête, insertion de l'information taille du document (nombre de vers)
*     Passage dans edition_pdf.php, balayage global.
*     Enregistrement du PDF, déplacement du fichier traité du répertoire : documents_prochains dans document_a_livrer