% Notice synthétique de l'activité antérieure
% Jill-Jênn Vie

Mes travaux de recherche se situent dans la personnalisation et optimisation de l'apprentissage humain. J'ai eu l'opportunité rare de déployer mes recherches dans des systèmes à fort impact tels que les startups d'État Pix (pour la certification des compétences numériques de 6 millions de Français) et Pass Culture (pour la diversification des pratiques culturelles de 3 millions de jeunes Français).

## Traçage de connaissances : prédire la performance d'étudiants sur des séquences de questions

Le traçage de connaissances (*knowledge tracing*) est une tâche courante en IA pour l'éducation car elle est facile à évaluer. À partir de l'historique d'essais réussis et échoués d'un apprenant sur des questions d'un domaine, il faut prédire pour des essais futurs si elle ou il va répondre correctement à d'autres questions. C'est donc un problème de prédiction de séquence, classification binaire (réussi ou raté) qui s'appuie sur des modèles de vraisemblance simples comme le modèle de Rasch de la théorie de la réponse à l'item, très proche du score Elo mesuré aux échecs. Nous avons proposé quelques modèles pour cette tâche qui ont été acceptés à AAAI 2019 (mon travail le plus cité) et à EAAI 2022, la track éducation de AAAI 2022.

Nos implémentations de modèles de traçage de connaissances, sous licence libre, ont permis à d'autres chercheurs comme Benoît Choffin ex doctorant (frère de thèse) de proposer de nouveaux modèles d'apprentissage et oubli pour la répétition espacée (Best Paper Award EDM 2019) ainsi qu'à Erva Kandemir, ex doctorante en sciences cognitives à l'ENS Ulm, de mesurer l'effet de l'entraînement adaptatif d'internes en médecine sur leur réussite à l'examen (LAK 2024).

## Optimisation de l'apprentissage humain

Depuis que je coencadre des doctorants, nous avons modélisé l'apprentissage humain non pas juste comme une tâche d'apprentissage supervisé, mais plutôt comme un problème d'apprentissage par renforcement : un agent (système de tuteur intelligent ou ITS) doit présenter des exercices à un apprenant en fonction de sa performance passée. Cela comporte de nombreux défis.

Le traçage de connaissances revient à apprendre un modèle de l'environnement : si on sait comment l'étudiant va réagir (si les questions seront trop faciles ou difficiles), alors on peut modifier sa trajectoire d'apprentissage (présenter du contenu à sa portée pour le faire progresser).
Mais **quel objectif optimiser ?** Si on récompense l'agent pour des bonnes réponses, alors il va artificiellement poser des questions trop simples. Ainsi, avec Samuel Girard, nous avons choisi de récompenser l'agent si l'apprenant parvient à répondre à des questions plus difficiles : la récompense est proportionnelle à la difficulté de la tâche résolue par l'apprenant.

L'apprentissage par renforcement a la réputation de nécessiter beaucoup d'épisodes d'apprentissage (machine) pour converger. Or, on ne peut pas interagir arbitrairement longtemps avec un apprenant et on n'a pas forcément accès à des milliers d'apprenants. Par ailleurs, il peut être considéré comme non éthique d'explorer sur des apprenants[^1]. Pour cela, chacun des doctorants que j'ai coencadrés a proposé des solutions différentes.

Samuel Girard s'est d'abord concentré sur **l'apprentissage par renforcement hors ligne** : à partir d'un jeu de données de traces, nous tentons d'estimer le comportement d'une nouvelle *politique* (donc *stratégie*) pour poser des questions. Cela permet d'écarter des politiques non prometteuses dans une simulation avant de les tester sur des vrais étudiants. Ces travaux sont présentés en ce moment à la conférence ECML-PKDD 2026 (Applied Data Science track). Samuel a en outre proposé des garanties *fast-rate* sur la convergence de ses méthodes d'apprentissage de politiques dans le cas particulier des bandits contextuels (récompenses immédiates), qui ont été présentées à la conférence UAI 2026.

 [^1]: Diriger des thèses, par exemple.

<!-- Une fois une politique déployée, les données collectées ont un biais. Ainsi on peut se demander comment débiaiser cela. -->

Jean Vassoyan a lui présenté un environnement d'apprentissage par renforcement (problème jouet), où il modélise la dynamique d'apprentissage dans les espaces de connaissances : l'apprenant évolue dans un DAG (graphe orienté acyclique) de connaissances où les arêtes correspondent à des relations de prérequis. Au départ, l'agent ne sait rien de l'état de connaissances de l'apprenant. Lorsqu'il présente à un apprenant du contenu à la frontière de sa connaissance, celui-ci renvoie un feedback positif et apprend le nœud en question. Le but de l'agent est alors de faire progresser l'élève le plus possible au sein d'un épisode d'apprentissage. Il doit explorer ce que l'élève ne connaît pas mais exploiter ce qu'il sait sur l'élève pour maximiser sa récompense. Ces travaux ont été présentés à la conférence EDM 2023 ainsi qu'à un atelier de la conférence NeurIPS 2024 portant sur les modèles de fondation pour l'évaluation des connaissances.

Pour remédier au fait que les modèles puissent nécessiter beaucoup d'épisodes pour converger, Jean Vassoyan a pré-entraîné son agent sur des graphes synthétiques et a testé sa performance sur un graphe inédit, hors de la distribution d'entraînement. Il a alors montré que l'agent obtient une récompense non triviale dès le premier élève et n'a besoin que d'une dizaine d'élèves pour avoir une bonne performance, contrairement aux méthodes existantes qui nécessitaient des milliers d'élèves (Bassen et al. 2020).

<!-- ## Modèles larges de langue et apprentissage de la programmation

Plus récemment nous avons obtenu une ANR JCJC pour personnaliser l'apprentissage de la programmation. Par exemple, générer des testcases pour rendre les tests plus robustes. Ou casser un code existant avec un effet pédagogique. -->

<!-- Cf. ERC

Nous avons également eu l'opportunité de tester nos recherches sur des vrais étudiants.
Dans le projet de recommandation pour la diversité

J'ai été General Chair de la conférence EDM 2021.
 -->
