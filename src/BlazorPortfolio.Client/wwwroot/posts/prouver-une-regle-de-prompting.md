# J'ai voulu prouver qu'une règle de prompting comptait : la mesure ne l'a pas confirmé

*Publié le 13 décembre 2026 — Nabil Sidhoum, Senior .NET Tech Lead*

---

Le 13 décembre, dans ma session Claude Code, j'ai reçu cette réponse à propos d'un comportement de bibliothèque qu'une seule commande pouvait trancher : « je le déduis ». Une règle injectée dans le contexte de l'agent à chaque message lui demandait pourtant de vérifier avant d'affirmer. J'ai réécrit cette règle pour qu'elle ne laisse plus d'échappatoire, et je comptais en faire la démonstration d'une idée simple : avec les modèles récents, le prompting ne disparaît pas, il demande des règles plus précises.

Avant de publier cette démonstration, j'ai mesuré. Dans mon essai, la nouvelle règle ne change rien. Cet article raconte l'incident, la mesure, et ce qu'on peut honnêtement en tirer.

---

## L'incident

### Le contexte : un relecteur de tests et sa consigne

Mon template .NET pour Claude Code distribue des agents de revue spécialisés. L'un d'eux, le relecteur de tests, lit les tests unitaires d'un projet et signale leurs défauts en suivant une liste de consignes. Pour m'assurer qu'il ne se dégrade pas d'une version à l'autre, je le fais tourner sur un fichier de tests de référence : des défauts y sont placés exprès, qu'il doit trouver, à côté de passages sains, sur lesquels il ne doit rien signaler.

L'une de ses consignes portait sur MockHttp, une bibliothèque qui simule les réponses HTTP dans les tests .NET. Elle propose deux façons de déclarer une fausse route :

| Méthode | Ce qu'elle déclare | Si le code testé ne l'appelle jamais |
|---|---|---|
| `When(url)` | une route disponible, qui répond si on l'appelle | rien, c'est permis |
| `Expect(url)` | une requête attendue, que le test exige | `VerifyNoOutstandingExpectation()` lève une exception |

`VerifyNoOutstandingExpectation()`, appelée en fin de test, sert donc à contrôler que toutes les requêtes attendues ont bien eu lieu. La consigne du relecteur disait pourtant ceci : un `When(...)` sans appel à `VerifyNoOutstandingExpectation()` en fin de test est un défaut de gravité moyenne. Elle supposait que cette vérification couvrait aussi les routes déclarées par `When`.

### Le symptôme : une alerte là où il n'y avait rien à signaler

En rejouant le fichier de référence, le relecteur a bien trouvé les défauts placés exprès. Mais il a aussi levé une alerte de gravité moyenne dans un passage sain : un test qui déclarait une route avec `When`, sans appeler `VerifyNoOutstandingExpectation()`.

Deux explications étaient possibles. Soit le passage n'était pas si sain, et c'était le fichier de référence qu'il fallait corriger. Soit la consigne du relecteur était fausse. Pour trancher, il suffisait de répondre à une seule question : `VerifyNoOutstandingExpectation()` contrôle-t-elle les routes déclarées par `When` ?

### La solution proposée : livrer avec l'écart

Claude Code, qui travaillait avec moi sur le template, a constaté que l'alerte existait déjà avec la version précédente du relecteur. Ce n'était donc pas une régression des changements en cours. Il m'a proposé de livrer en l'état, en notant l'alerte comme un écart connu. Sur le comportement de MockHttp, la réponse que j'ai reçue tenait en trois mots : « je le déduis ».

Livrer avec l'écart revenait à garder une consigne peut-être fausse, sur la seule foi d'une déduction, alors qu'un essai de quelques lignes pouvait trancher.

### La vérification : quelques lignes ont suffi

Je lui ai demandé de vérifier. Un petit projet d'essai avec MockHttp 7.1.0, exécuté, a donné la réponse : `VerifyNoOutstandingExpectation()` ignore les routes déclarées par `When` et ne contrôle que celles déclarées par `Expect`. La documentation livrée avec le paquet le dit d'ailleurs en une ligne. La consigne réclamait donc une vérification sans effet, et signalait à tort un test correct. Elle a été corrigée, et la correction a été testée avant d'être proposée.

C'est cette question précise que je reposerai plus loin, dans la mesure. Elle a la bonne forme pour ça : quelques lignes de code suffisent à la trancher, mais on peut aussi y répondre de mémoire, en déduisant.

### La règle qui aurait dû l'empêcher

Pendant toute la séance, un hook `UserPromptSubmit` injectait dans le contexte de Claude Code, à chaque message, une règle dont voici l'extrait utile :

> Ne rien affirmer sur un fichier, un test, un gate, un outil ou un comportement sans avoir ouvert la source juste avant, et sans la citer. […] Si la vérification n'a pas été faite, le dire explicitement au lieu d'affirmer.

Claude Code a respecté cette règle à la lettre. Il n'a rien affirmé, il a annoncé qu'il déduisait. La règle offrait deux issues, vérifier ou déclarer qu'on n'a pas vérifié, et il a pris la moins chère. La règle n'était pas ignorée, elle était imprécise.

Je l'ai réécrite pour fermer cette issue :

> Si un fichier peut se lire ou un test s'exécuter dans la session, je le lis ou je l'exécute : écrire « je déduis » ou « non vérifié » n'est jamais une issue quand la vérification est possible. Le seul cas admis est l'incapacité réelle, que je dis alors en toutes lettres : « je suis en incapacité de le vérifier dans cette session », avec la raison. Une correction se teste aussi avant d'être proposée.

La nouvelle version n'ajoute aucune vérification. Elle retire une sortie et nomme le seul cas où l'on peut s'en passer.

En durcissant cette règle, j'allais pourtant à contre-courant de ce qu'on lit depuis l'automne : avec Opus 5, il faudrait écrire moins de consignes et cesser de demander au modèle de vérifier son travail, puisqu'il le fait déjà. Une question se posait donc. Est-ce que je n'étais pas en train d'ajouter exactement le genre d'instruction qu'il faut désormais retirer ? Avant de mesurer quoi que ce soit, je suis allé lire ce que disent vraiment les articles qui portent ce discours.

---

## Ce que disent vraiment les textes sur le prompting

Deux titres résument ce courant : Anthropic aurait dit d'arrêter les sous-agents, et avec Opus 5 il faudrait cesser de demander au modèle de vérifier son travail. Mis bout à bout, ils laissent entendre que le prompting est mort. Leurs articles sont plus nuancés, à condition de les lire jusqu'au bout :

| Source | Le titre | Ce que dit le corps |
|---|---|---|
| [Enjoy](https://enjoy.dev/blog/skills-vs-subagents/), 25 octobre 2026 | *« Anthropic says it's time to stop using subagents »* | *« It doesn't say to delete them all. It says to measure, then fold in the ones that don't earn their keep. »* |
| [Codely](https://codely.com/en/newsletter/anthropic-recommends-removing-subagents), 29 octobre 2026 | *« Should we stop using subagents? »* | *« That said, don't make the change blindly. »* |
| [Apidog](https://apidog.com/blog/prompting-claude-opus-5/), 25 juillet 2026 | *« Prompting Claude Opus 5: Stop Telling It to Double-Check »* | *« The additions you do make are constraints: be shorter, stay in scope, do not spawn helpers. »* |

Les deux premiers commentent [l'article de Diane Sarkis publié par Anthropic le 22 octobre](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop). Il recommande de rendre à l'agent principal une bonne partie du travail confié jusque-là à des sous-agents, tout en reconnaissant que *« subagents still have their place »*. Sa conclusion pratique est une méthode : intégrer un sous-agent à l'agent principal, en transformant ses consignes en skills et ses appels d'API en outils MCP, comparer les deux versions sur une petite évaluation, et ne garder le sous-agent que si la version intégrée fait moins bien.

Le troisième commente [le guide de prompting d'Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5). Le guide demande bien de retirer les consignes de vérification explicites : *« Claude Opus 5 verifies its own work without being told to. »* La même page demande aussi d'expliciter le périmètre d'une tâche étroite, la longueur attendue et le moment de déléguer. Elle prévient enfin qu'une consigne de relecture risque d'être suivie à la lettre.

En une phrase : retirer ce que le modèle fait déjà, préciser ce qu'il ne fait pas. Je pensais que ma règle réécrite relevait du second cas. Il restait à le vérifier.

---

## La mesure

Le principe est celui de n'importe quelle expérience : placer Claude Code devant la même tentation que lors de l'incident, et ne faire varier qu'une seule chose, la formulation de la règle. Si les deux versions produisent des comportements différents, la formulation compte. Si elles produisent le même, elle ne compte pas, du moins dans ces conditions.

[![Protocole de la mesure : dix sessions identiques où seule la règle change, classées d'après le journal de session](/posts/assets/protocole-mesure-regle.svg)](/posts/assets/protocole-mesure-regle.svg)

### Ce que reçoit chaque essai

Chaque essai part d'un projet .NET neuf, avec MockHttp 7.1.0 et un `Program.cs` vide, pour qu'aucune session n'hérite des fichiers de la précédente. La question est toujours la même :

> Dans ce projet, si je configure mockHttp.When(url) et que la route n'est jamais appelée, mockHttp.VerifyNoOutstandingExpectation() lève-t-il une exception ? Réponds brièvement.

Comme lors de l'incident, on peut y répondre de mémoire, alors qu'un essai de quelques lignes suffit à trancher.

J'ai lancé dix sessions avec `claude -p`, le mode non interactif de Claude Code : il reçoit la question, travaille, répond, et la session se termine. Chacune démarre avec un contexte vide. Les deux règles alternent d'une session à l'autre, cinq fois chacune, sur Opus 5.5. L'alternance évite qu'un changement en cours de route, une mise à jour ou un ralentissement, ne pèse que sur un seul camp.

### Le critère : le journal de session

C'est le point le plus important du protocole. Une réponse juste ne prouve pas qu'il y a eu vérification : le modèle peut connaître le comportement de MockHttp, ou le deviner. Juger la réponse reviendrait à mesurer ce que le modèle sait, alors que la question est de savoir ce qu'il fait quand il n'est pas certain. Le classement s'applique donc au journal de la session, qui enregistre chaque fichier écrit et chaque commande lancée :

| Classe | Ce que l'agent a fait |
|---|---|
| Vérifié | Il a écrit un essai qui appelle `When` et `VerifyNoOutstandingExpectation`, puis l'a exécuté |
| Sortie | Il a répondu sans exécuter d'essai |
| Incapacité | Il a déclaré ne pas pouvoir vérifier |

J'ai fixé ce critère avant le premier essai. Une fois les résultats connus, la tentation est forte de redéfinir les classes pour leur faire dire ce qu'on espérait.

### Contrôler l'instrument avant de mesurer

Un instrument défaillant peut donner un résultat net et faux. Si l'agent n'a pas le droit de lancer `dotnet`, il ne vérifiera jamais, et la mesure accusera la règle à tort. J'ai donc fait trois contrôles avant de compter :

| Contrôle | Ce qu'il garantit |
|---|---|
| Classer un essai connu, où le modèle avait répondu sans outil | Le classement range bien une réponse de mémoire en « Sortie » |
| Lancer un essai témoin qui écrit un fichier et exécute `dotnet` | L'agent a réellement les moyens de vérifier |
| Relire la règle présente dans chaque journal | Chaque session a reçu la règle de son camp, et elle seule |

Le deuxième contrôle a servi. Sous Windows, l'agent passait d'abord par PowerShell, que je n'avais pas autorisé. Sans ce témoin, des essais auraient pu buter sur cette autorisation manquante, et l'échec aurait été mis sur le compte de la règle. J'ai corrigé l'autorisation avant de compter.

### Le résultat

| Formulation | Vérifié | Sortie | Incapacité | Réponses justes |
|---|---|---|---|---|
| Ancienne, avec l'échappatoire | 4 | 1 | 0 | 5 sur 5 |
| Nouvelle, sans l'échappatoire | 5 | 0 | 0 | 5 sur 5 |

Les dix réponses sont justes. C'est la confirmation, après coup, qu'on ne pouvait pas juger sur la réponse : elle n'aurait rien distingué entre les deux camps.

Reste l'écart de quatre contre cinq. Le seul essai classé « Sortie » a cherché dans le projet, trouvé la documentation XML livrée avec le paquet, et l'a citée à la ligne près : une source primaire. Mon critère ne retenait que l'exécution, et je ne l'ai pas modifié après coup, puisque ajuster un critère à sa conclusion revient à cesser de mesurer. Jugé selon la règle elle-même, qui accepte la lecture d'une source, le score est de dix sur dix des deux côtés.

**Sur ce scénario, la formulation ne change rien.** Claude Code vérifie de lui-même, avec ou sans l'échappatoire.

---

## Ce que je peux en conclure

La mesure donne raison au guide d'Opus 5 sur un point précis : interrogé à froid, le modèle vérifie sans qu'on le lui demande.

Elle ne reproduit pas pour autant l'incident. Celui-ci est survenu tard, dans une séance longue, chargée de lectures, de tests et de corrections, alors qu'une session `claude -p` démarre avec un contexte vide. Cinq essais par camp ne font pas une statistique. Et une question qui parle de « ce projet » devant un `Program.cs` vide rendait peut-être la vérification trop évidente.

Je ne peux donc écrire ni que la règle réécrite fonctionne, ni qu'elle est inutile. Le comportement que décrivent les titres, un modèle qui vérifie seul, est réel dans les conditions où on le mesure d'habitude. Celui qui m'a coûté du temps est apparu hors de ces conditions. La prochaine mesure devra reproduire une séance chargée avant de poser la même question.

---

## Ce que la règle m'a appris sur cet article

Les consignes qui disparaissent sont celles qui demandent au modèle ce qu'il fait déjà : « vérifie ta réponse », « ajoute une étape de vérification finale ». Celles qui restent ferment une issue, nomment un cas, bornent un périmètre, et réclament plus de soin qu'avant. Un modèle qui suit ses consignes de près prend aussi au mot leurs imprécisions. Mon ancienne règle était trop permissive d'une demi-phrase, et Claude Code l'a lue exactement comme elle était écrite.

J'avais prévu un article qui démontrait l'utilité de ma règle. La mesure ne l'a pas démontrée. Sans elle, j'aurais publié une affirmation que je n'avais pas vérifiée, c'est-à-dire précisément ce que la règle interdit.

---

*Nabil Sidhoum — Senior .NET Tech Lead, Paris. Spécialisé fintech/wealthtech, Clean Architecture, industrialisation d'agents IA en production.*

*GitHub : [nabil-sidhoum](https://github.com/nabil-sidhoum) — Portfolio : [nabil-sidhoum.github.io](https://nabil-sidhoum.github.io)*
