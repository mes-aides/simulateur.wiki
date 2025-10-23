Le simulateur mes-aides.org peut être interconnecté avec d'autres systèmes d'informations.

Pour le moment nous avons été opportunistes et nous avons peu structuré de documentation technique.

Cela étant dit, un site de démonstration a été réalisé et est [accessible en ligne](https://mes-aides.github.io/interconnexions/), son code [l'est tout autant](https://github.com/mes-aides/interconnexions/).

La structure de données importante dans notre simulateur est la [`simulation`](https://github.com/mes-aides/simulateur/blob/main/lib/types/simulation.d.ts) qui contient les informations saisies sur le parcours dans ce qu'on a appelé [`answer`](https://github.com/mes-aides/simulateur/blob/main/lib/types/answer.d.ts).

Le déroulé de parcours est accessible/consultable dans sa globalité [sur une page dédiée}(https://mes-aides.org/parcours).

Les étapes du parcours donnent des informations sur la structure des données. Grosso-modo
`/simulation/<entityName>(/<id>)?/<fieldName>`

où

- `entityName` peut valoir `famille`, `individu`, `menage`, `parents` ;
- `id` être utilisé pour différencier les infos relatives aux individus, `id` peut valoir `demandeur`, `conjoint` ou `enfant_<n>` et
- `fieldName` correspond au nom des propriétés/caractéristiques qui ont été saisis (là, la liste est plutôt longue).

Une convention sur les `fieldName`s c'est que s'il ne sont utiles qu'à l'affichage ils sont préfixés d'un `_`.