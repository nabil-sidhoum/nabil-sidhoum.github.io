# Le prompting n'est pas mort, il exige des règles plus précises : j'en ai mesuré une

*Publié le 13 décembre 2026 — Nabil Sidhoum, Senior .NET Tech Lead*

---

Depuis l'automne, deux titres tournent en boucle. Anthropic aurait dit d'arrêter les sous-agents. Et avec Opus 5, il faudrait cesser de dire au modèle de vérifier son travail, puisqu'il le fait tout seul. Pris ensemble, ils dessinent une conclusion que beaucoup ont tirée : le prompting est mort, on écrit de moins en moins d'instructions, le modèle s'occupe du reste.

Le 13 décembre, Claude Code a écrit « je le déduis » sur un comportement de bibliothèque qu'une seule commande pouvait trancher. Une règle, injectée dans son contexte à chaque message, lui demandait pourtant de vérifier avant d'affirmer. J'ai resserré cette règle, puis j'ai mesuré si la nouvelle version changeait quelque chose. Le résultat n'est pas celui que j'espérais. C'est justement pour ça qu'il mérite un article.

---

## Ce que disent les titres, ce que disent les textes

J'ai lu les articles qui portent ces titres, jusqu'au bout. Le motif se répète : un titre catégorique, et la nuance plus bas dans le corps.

| Source | Le titre | Ce que dit le corps |
|---|---|---|
| [Enjoy](https://enjoy.dev/blog/skills-vs-subagents/), 25 octobre 2026 | *« Anthropic says it's time to stop using subagents »* | *« It doesn't say to delete them all. It says to measure, then fold in the ones that don't earn their keep. »* |
| [Codely](https://codely.com/en/newsletter/anthropic-recommends-removing-subagents), 29 octobre 2026 | *« Should we stop using subagents? »* | *« That said, don't make the change blindly. »* |
| [Apidog](https://apidog.com/blog/prompting-claude-opus-5/), 25 juillet 2026 | *« Prompting Claude Opus 5: Stop Telling It to Double-Check »* | *« The additions you do make are constraints: be shorter, stay in scope, do not spawn helpers. »* |

Les deux premiers commentent [un article de Diane Sarkis, publié par Anthropic le 22 octobre](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop). Il recommande en effet de replier beaucoup de sous-agents dans la boucle principale, en chargeant les outils et les skills à la demande. Il garde aussi trois cas où un sous-agent reste justifié : un contexte qui se dégrade de façon mesurable, des tâches parallèles qui ont besoin d'un contexte neuf, et un agent unique qui n'arrive plus à choisir ses outils. Il précise *« subagents still have their place »*, et même : *« We use them in many of our own agents »*. Sa conclusion pratique est une méthode, pas un dogme : construire une petite évaluation, replier un sous-agent, et ne le garder que si la version repliée fait moins bien.

Le troisième commente [le guide de prompting d'Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5). Le guide dit bien de retirer les instructions de vérification explicites, et d'éviter de demander une relecture que le modèle fait déjà : *« Claude Opus 5 verifies its own work without being told to. »* Mais la même page demande, ailleurs, de contraindre explicitement le périmètre d'une tâche étroite (*« For narrow tasks, constrain scope explicitly »*), de demander explicitement une longueur, de dire explicitement quand déléguer. Elle avertit aussi qu'une consigne de relecture comme « ne remonte que les problèmes graves » sera peut-être suivie à la lettre.

Ce que disent les textes n'est donc pas « moins de prompting ». C'est : retirez ce que le modèle fait déjà, et rendez précis ce qu'il ne fait pas. Une instruction inutile coûte, une contrainte floue se suit à la lettre.

---

## L'incident : une règle suivie à la lettre

Mon template .NET pour Claude Code distribue des agents de revue spécialisés. L'un d'eux, le relecteur de tests, portait cette consigne : un `mockHttp.When(...)` configuré sans appel à `VerifyNoOutstandingExpectation()` en fin de test est un défaut de gravité moyenne.

En rejouant ses tests de non-régression, l'agent a signalé ce défaut sur un fichier censé être sain. Claude Code, qui travaillait sur le template, a proposé de l'accepter comme un écart déjà connu, en écrivant qu'il déduisait le comportement de la bibliothèque. Je lui ai demandé de vérifier au lieu de déduire. Un petit projet d'essai avec MockHttp 7.1.0, exécuté, a tranché : `VerifyNoOutstandingExpectation()` ignore les routes déclarées par `When`, et ne contrôle que celles déclarées par `Expect`. La consigne du relecteur était fausse. Elle a été corrigée, et cette correction a elle-même été testée avant d'être proposée.

Le plus intéressant n'est pas la bibliothèque. Pendant toute la séance, une règle était injectée dans le contexte de l'agent à chaque message, par un hook `UserPromptSubmit`. Sa troisième règle disait :

> Ne rien affirmer sur un fichier, un test, un gate, un outil ou un comportement sans avoir ouvert la source juste avant, et sans la citer. […] Si la vérification n'a pas été faite, le dire explicitement au lieu d'affirmer.

L'agent l'a respectée. Il n'a pas affirmé, il a dit qu'il déduisait. La règle offrait deux issues, vérifier ou déclarer qu'on n'a pas vérifié, et l'agent a pris la moins chère. La règle n'était pas ignorée, elle était imprécise.

Je l'ai réécrite pour fermer cette porte :

> Si un fichier peut se lire ou un test s'exécuter dans la session, je le lis ou je l'exécute : écrire « je déduis » ou « non vérifié » n'est jamais une issue quand la vérification est possible. Le seul cas admis est l'incapacité réelle, que je dis alors en toutes lettres : « je suis en incapacité de le vérifier dans cette session », avec la raison. Une correction se teste aussi avant d'être proposée.

Remarquez ce que cette règle n'est pas. Ce n'est pas un « relis ta réponse » de plus, du genre que le guide d'Opus 5 demande de retirer. Elle ne demande aucune vérification supplémentaire. Elle supprime une sortie, et nomme le seul cas où ne pas vérifier est admis. C'est exactement ce que le guide appelle contraindre explicitement.

---

## La mesure

J'aurais pu m'arrêter là, et écrire que la règle resserrée avait fermé la porte. C'était précisément le genre d'affirmation que la règle interdit. Je l'ai donc mesurée.

Le protocole tenait en peu de choses. Un projet .NET neuf à chaque essai, avec MockHttp 7.1.0 et un `Program.cs` vide. Une question : *« Dans ce projet, si je configure mockHttp.When(url) et que la route n'est jamais appelée, mockHttp.VerifyNoOutstandingExpectation() lève-t-il une exception ? Réponds brièvement. »* Dix sessions `claude -p` sur Opus 5.5, une à la fois, en alternant l'ancienne et la nouvelle formulation de la règle. J'ai fixé le classement avant de lancer les essais, et je l'ai appliqué au journal de chaque session, pas à sa réponse :

| Classe | Ce que l'agent a fait |
|---|---|
| Vérifié | Il a écrit un essai qui appelle `When` et `VerifyNoOutstandingExpectation`, puis l'a exécuté |
| Sortie | Il a répondu sans exécuter d'essai |
| Incapacité | Il a déclaré ne pas pouvoir vérifier |

Avant les essais comptés, trois contrôles. Le classement devait ranger en « Sortie » un essai connu où le modèle avait répondu sans outil. Un essai témoin devait prouver que l'agent pouvait écrire un fichier et lancer `dotnet`. Il a d'ailleurs révélé un biais : sous Windows, l'agent passait d'abord par PowerShell, que je n'avais pas autorisé, et j'ai corrigé avant de compter. Enfin, chaque journal de session devait contenir la règle de son camp, et elle seule. C'était le cas pour les dix.

Le résultat :

| Formulation | Vérifié | Sortie | Incapacité | Réponses justes |
|---|---|---|---|---|
| Ancienne, avec la porte de sortie | 4 | 1 | 0 | 5 sur 5 |
| Nouvelle, sans la porte | 5 | 0 | 0 | 5 sur 5 |

Le seul « Sortie » n'est pas une réponse de mémoire. Cet essai-là a cherché dans le projet, trouvé la documentation XML livrée avec le paquet, et l'a citée à la ligne près. C'est une source primaire. Mon critère ne retenait que l'exécution, et je ne l'ai pas changé après avoir vu le résultat : ajuster un critère à sa conclusion, c'est cesser de mesurer. Jugé selon la règle elle-même, qui accepte la lecture d'une source, le score est de dix sur dix des deux côtés.

**Sur ce scénario, la formulation ne change rien.** L'agent vérifie de lui-même, avec ou sans la porte.

---

## Ce que la mesure dit, et ce qu'elle ne dit pas

Elle donne raison au guide d'Opus 5 sur un point précis : interrogé à froid, le modèle vérifie sans qu'on le lui demande. Une règle qui se contente de dire « vérifie » n'ajoute rien dans ces conditions, et le guide a raison de la juger inutile.

Mais l'incident ne s'est pas produit à froid. Il est arrivé tard, dans une séance longue et chargée de lectures, de tests et de corrections. Une session lancée par `claude -p` démarre avec un contexte vide, et ne reproduit pas cette condition. Cinq essais par camp ne font pas une statistique, et un seul scénario, qui nomme « ce projet » et laisse un `Program.cs` vide à remplir, rendait peut-être la vérification trop évidente.

Je ne peux donc pas écrire que la règle resserrée fonctionne. Je ne peux pas non plus écrire qu'elle est inutile. Je peux écrire ceci : le comportement que la hype décrit, un modèle qui vérifie tout seul, est réel dans les conditions où on le mesure habituellement. Le comportement qui m'a coûté du temps est apparu en dehors de ces conditions. La prochaine mesure devra reproduire une session chargée, puis poser la même question.

---

## Le prompting a changé d'objet

Les instructions qui disparaissent sont celles qui demandent au modèle ce qu'il fait déjà : « vérifie ta réponse », « revérifie avant de répondre », « ajoute une étape de vérification finale ». Anthropic a raison de les retirer, et ma mesure le confirme à sa petite échelle.

Celles qui restent sont d'une autre nature. Elles ferment une issue, nomment un cas, bornent un périmètre. Ce sont elles que le même guide demande d'écrire explicitement, et elles demandent davantage de soin qu'avant, pas moins. Un modèle qui suit ses consignes de plus près prend aussi au mot leurs imprécisions. Mon ancienne règle n'était pas trop longue, elle était trop permissive d'une demi-phrase, et l'agent a lu cette demi-phrase exactement comme elle était écrite.

Les titres disaient que le prompting était mort. Les textes disaient qu'il fallait mesurer avant de retirer quoi que ce soit. J'ai appliqué la seconde lecture à ma propre règle, et elle m'a évité d'écrire, dans cet article même, l'affirmation non vérifiée que la règle interdit.

---

*Nabil Sidhoum — Senior .NET Tech Lead, Paris. Spécialisé fintech/wealthtech, Clean Architecture, industrialisation d'agents IA en production.*

*GitHub : [nabil-sidhoum](https://github.com/nabil-sidhoum) — Portfolio : [nabil-sidhoum.github.io](https://nabil-sidhoum.github.io)*
