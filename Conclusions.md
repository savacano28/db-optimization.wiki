# CONCLUSIONS
* La création des index est liée à type d'attribut sur lequel on voudrais travailler, si est un atributte avec une cardinalité bas on devrait travailler avec un index bitmap, dans le cas contraire on pourrait choisir un index b-tree.  
* Il est préférable de limiter les index sur les tables fortement modifiées (INSERT, UPDATE, DELETE) pour éviter le ralentissement des traitements.  
* L’utilisation d’une vue matérialisée permet stocker les résultats d’une requête ce qui permet d’obtenir un gain de performance significatif lorsque la requête est fréquemment exécutée.  
