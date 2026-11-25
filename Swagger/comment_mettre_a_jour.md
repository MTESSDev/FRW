# Instructions pour mettre à jour la doc du swagger

`readme.md` est généré à partir du document OpenAPI réel du PR, tel que l'exposent les paliers autres que `sa` :
`PublicApiTransformer` n'y laisse que l'API publique (routes `/api/v1/SIS/*` sauf `ObtenirSchema` et `DeployerSysteme`, et
`Document/Telecharger/{nomFichierProtege}`). Le palier `sa` expose toutes les routes internes : ne pas l'utiliser pour cette doc.

Les convertisseurs en ligne (jsonformatter, swagger-markdown-ui) ne gèrent que l'OpenAPI 3.0 : avec le 3.1 du PR ils perdent les
corps de requête, les types des réponses et tous les contrats. Le générateur les conserve.

## Procédure

Le générateur vit dans le dépôt principal FRW (`Scripts/Swagger/`), pas dans ce dépôt. Depuis la racine de FRW (Node.js requis) :

```powershell
./Scripts/Swagger/Generer-DocumentationApi.ps1
```

Le script compile les tests du PR, extrait le document OpenAPI (test explicite `ExtraireOpenApiPr`) et écrit `FRW-Github/Swagger/FRW.API.yaml` (le document OpenAPI) et `FRW-Github/Swagger/readme.md` (le markdown).
Options : `-Filtre /api/v1/SIS/` (ne garder que les chemins contenant ce texte dans le markdown; le YAML reste complet), `-Sortie <fichier>`, `-SortieYaml <fichier>`, `-Palier sa` (toutes les routes, diagnostic seulement).

Ne pas modifier `readme.md` ni `FRW.API.yaml` à la main : ils sont réécrits à chaque génération. Conformément aux conventions du dépôt, la modification du sous-module
doit se faire dans une branche du même nom que la branche courante de FRW.

## Points à savoir

- Le document n'est complet que pour les types que les endpoints référencent. Un endpoint dont le corps est `object` ou dont le retour est
  `IActionResult`/`ActionResult` sans type s'affiche « JSON libre » ou « corps non typé » : pour documenter son contrat, il faut le typer dans le code
  (`[FromBody] MonContrat`, `ActionResult<MonRetour>`, `[ProducesResponseType<MonRetour>]`).
- Certains paramètres de développement sont retirés de la doc (`PARAMETRES_INTERNES` dans `generer-markdown.mjs`, ex. `bypassSecurite`).
