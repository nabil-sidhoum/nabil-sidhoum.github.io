# Six mois après mon plan de sortie : ce qui tient sans Claude Code, et ce qui s'y est couplé sans que je le décide

*Publié le 16 décembre 2026 — Nabil Sidhoum, Senior .NET Tech Lead*

---

En juin, j'ai écrit [un plan de sortie](/blog/tournant-anthropic-plan-de-sortie) : mon outillage reposait presque entièrement sur Claude Code, et deux décisions d'Anthropic m'avaient fait traiter cette dépendance comme un risque. Six mois plus tard, je reviens sur ce plan. Pas pour le défendre : pour mesurer ce qu'il est devenu.

La réponse courte : le template parallèle n'a jamais été construit. Le savoir neutre de mon template s'est consolidé. Sa part propre à Claude Code a grossi, souvent sans que je le décide. Pour le mesurer, j'ai comparé ce que trois outils d'agent attendent d'un dépôt : Claude Code, Codex et Cursor. Le comparatif n'est pas le sujet, c'est l'instrument.

---

## Ce que j'avais promis en juin

Deux promesses concrètes. Monter un template parallèle ciblant Mistral et le tester une fois, à froid. Et abstraire l'actif réel, mes conventions, mes agents, mes skills, pour faire du *write once, deploy both*.

Une semaine plus tard, j'avais déjà renoncé à la seconde. Une couche commune à deux outils, sans second outil en usage réel pour la valider, aurait dérivé ; elle aurait surtout bridé ce que Claude Code fait de mieux. La portabilité devenait une assurance, plus un objectif. Le template parallèle restait prévu.

Il n'a jamais été construit, et ce n'est pas un oubli. Le domaine bouge si vite qu'un template écrit pour un outil donné aurait été périmé avant d'être testé. J'ai préféré rester sur l'outil que j'utilise tous les jours et rendre mon template le plus flexible possible, pour qu'une adaptation future reste à portée.

Le contexte, lui, s'est en partie détendu. La directive d'export qui avait fait retirer les meilleurs modèles d'Anthropic [a été levée le 30 juin](https://www.anthropic.com/news/redeploying-fable-5), deux semaines et demie après son entrée en vigueur ; Fable 5 est revenu pour tout le monde le lendemain, Mythos 5 seulement pour un ensemble d'organisations américaines. La vérification d'identité existe bien, mais [ciblée](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) : elle s'applique « pour quelques cas d'usage », à l'accès à certaines fonctionnalités, pas à tous les comptes. Le signal de juin n'a pas disparu. Il ne s'est pas aggravé non plus.

---

## Ce qu'un outil d'agent attend d'un dépôt

Un outil d'agent lit dans un dépôt cinq sortes de choses : des instructions permanentes, des sous-agents, des skills, des hooks, et des règles qui ne s'appliquent qu'à certains fichiers. Voici ce que chacun en fait, vérifié le 16 décembre 2026 sur les documentations officielles de [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) et de [Cursor](https://docs.grok.com/build/agents-window/rules). La colonne Claude Code vient de mon propre dépôt.

| Mécanisme | Claude Code | Codex | Cursor (Grok Build) |
|---|---|---|---|
| Instructions permanentes | son propre fichier, qui peut importer le fichier commun | [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md), 32 Kio par défaut | [`AGENTS.md`](https://docs.grok.com/build/agents-window/rules), un par dossier si besoin |
| Sous-agents | oui | [oui](https://learn.chatgpt.com/codex/agent-configuration/subagents), format propre | [oui](https://docs.grok.com/build/agents-window/subagents), lit aussi le dossier de Claude Code |
| Skills (`SKILL.md`) | oui | [oui](https://learn.chatgpt.com/codex/build-skills) | [oui](https://docs.grok.com/build/agents-window/skills), lit aussi les dossiers de Claude Code et de Codex |
| Hooks | oui | [oui](https://learn.chatgpt.com/codex/hooks), à approuver avant exécution | [oui](https://docs.grok.com/build/agents-window/hooks), format propre |
| Règles par fichier | oui | non : ses « [rules](https://learn.chatgpt.com/codex/agent-configuration/rules) » contrôlent les commandes ; un `AGENTS.md` par dossier en tient lieu | [oui](https://docs.grok.com/build/agents-window/rules), par motif de fichiers |

Lu ligne à ligne, le tableau donne l'impression que tout le monde fait tout. Lu par famille, il dit autre chose.

**Ce que l'outil lit converge.** Les instructions permanentes et les skills sont des fichiers texte, et leurs formats se rejoignent : le même `SKILL.md` est reconnu partout, et Cursor va jusqu'à lire les dossiers de ses concurrents.

**Ce que l'outil exécute diverge.** Chaque outil déclare ses hooks dans son propre fichier, les noms d'événements changent de casse d'un outil à l'autre, et Codex exige qu'on approuve chaque hook avant qu'il tourne. Les règles par fichier ont trois mécanismes, dont un qui n'en est pas un. Et même quand un outil lit le fichier d'un sous-agent écrit pour un autre, il n'en reprend que le prompt : la décision de déléguer, elle, vit dans l'outil.

C'est en lisant le tableau par familles que j'ai trouvé le défaut le plus net de mon template. Le fichier d'instructions que les deux autres outils lisent ne contenait pas mes conventions. Il contenait les ordres de délégation à mes agents. Un autre outil aurait reçu des consignes qu'il ne peut pas exécuter, sans voir aucune des règles du projet. Le savoir était là, mais pas dans le fichier que les autres lisent.

---

## Ce qui tient sans Claude Code

Un template de workflow n'est pas qu'une pile de skills et d'agents. Il a aussi des garde-fous fixes, qui ne demandent l'avis d'aucun modèle.

**Le build.** Les avertissements sont traités en erreurs et le style de code est vérifié à la compilation. Une convention violée casse le build, quel que soit l'outil qui a écrit la ligne, ou la personne.

**Les hooks git.** Le message de commit est validé, le formatage est vérifié avant le commit. Ils tournent dans n'importe quel terminal, n'importe quel éditeur, avec ou sans agent.

**La CI.** Build, tests et contrôle du formatage sont rejoués à chaque pull request. C'est le filet qui attrape ce que le reste a laissé passer.

Ces trois étages sont l'actif le plus portable du template, et je ne les avais pas pensés comme tels. Je les ai posés pour la qualité du code, pas pour la sortie. Ils n'en restent pas moins la partie du plan qui fonctionnerait dès demain avec n'importe quel outil : ce que l'agent oublie, le build le refuse.

---

## Ce qui s'est couplé sans être décidé

Six mois d'améliorations, et chacune a pris le meilleur mécanisme que l'outil offrait. Un hook de l'agent pour repérer les secrets dans les fichiers écrits. Des règles qui ne se chargent qu'avec les fichiers qu'elles concernent, pour alléger le contexte. Une [jauge de contexte et de quota](/blog/premier-plugin-claude-code) écrite en plugin. Prise seule, chaque décision était rationnelle. Leur somme est une dépendance que personne n'a arbitrée.

On est tenté d'appeler ça une dette technique. L'analogie casse sur un point : une dette se contracte, même à tort, par un choix. Ici, personne n'a choisi. C'est une dérive par accumulation, et elle se traite autrement : on ne la rembourse pas, on la trie.

Car tous ces couplages ne se valent pas :

- **Un équivalent portable existait, et je ne l'ai pas pris.** Le repérage des secrets aurait tenu dans un hook git de pré-commit, qui tourne partout. Je l'ai écrit en hook de l'agent parce que c'était le geste le plus proche. Celui-là est une vraie dette.
- **Pas d'équivalent commun, couplage acceptable.** Les règles par fichier n'existent pas sous la même forme partout : Cursor en a, Codex non. Les garder coûte une réécriture le jour venu, et les retirer coûterait du contexte tous les jours.
- **Propre à l'outil par nature.** La jauge mesure les limites d'un abonnement Claude. Elle n'a pas d'équivalent à porter ; on la laisse derrière, et rien n'est perdu.

Sans ce tri, tout ressemble à de la dette, et rien ne se décide.

Le plus instructif est ailleurs. En juin, je m'étais donné un critère : séparer le savoir neutre de l'emballage propre à l'outil à chaque fois que je touche un fichier. Un critère implicite, appliqué « au fil de l'eau ». J'ai relu mes plans de chantier : plus d'une centaine ont été écrits depuis juillet, et aucun ne parle de portabilité. Un critère implicite n'est jamais appliqué. Il ne tient que s'il devient un champ qu'on remplit.

---

## Changer de modèle sans changer d'outil

Il existe une sortie plus courte que changer d'outil : garder Claude Code et changer le modèle derrière. Une passerelle comme [LiteLLM](https://docs.litellm.ai/docs/tutorials/claude_non_anthropic_models) se place entre les deux. Claude Code continue de parler son format d'API ; la passerelle traduit vers le fournisseur choisi.

Ce qui ne bouge pas : les instructions, les hooks, les règles, les commandes. L'outil est le même, il lit les mêmes fichiers.

Ce qui bouge : le modèle derrière chaque agent, et donc le comportement. Mes tests de comportement des agents, ceux que je rejoue avant une version, seraient tous à refaire. Le vrai coût, comme en juin, est le recalibrage : un autre modèle obéira différemment aux mêmes consignes.

Il y a aussi ce que l'outil suppose sans le dire. La documentation de LiteLLM prévient que Claude Code applique sa propre fenêtre de contexte par défaut à un modèle qu'il ne reconnaît pas : si le modèle réel en a une plus petite, le client continue de remplir un contexte que le fournisseur refusera. Elle ne dit rien des différences dans l'appel d'outils, qui sont pourtant le cœur d'un agent. La page vient de LiteLLM, pas d'Anthropic, et elle indique avoir été vérifiée sur une version précise de Claude Code. Les plugins, enfin, supposent l'écosystème d'origine : ma jauge affiche déjà « n/d » pour les quotas dès qu'on quitte un abonnement.

Cette sortie est réelle, mais personne ne la garantit. Elle déplace le risque de l'outil vers le modèle, et le laisse à ma charge.

---

## Un plan de sortie se périme si on ne le rejoue pas

L'aveu d'abord : je n'ai jamais testé ma sortie. Ni le template parallèle, ni la passerelle. Je m'étais même fixé une cadence de re-test ; elle n'a jamais servi, puisqu'il n'y a jamais eu de premier test.

Et pendant ce temps, le terrain a bougé deux fois. Mon template, d'abord : plus de cinq cents commits depuis juillet, presque chaque semaine. Une sortie testée en juillet aurait mesuré un dépôt qui n'existe plus. Les outils, ensuite : Cursor, l'un des trois de mon tableau, a été [racheté par SpaceX en août](https://cursor.com/blog/joining-spacex) et [renommé Grok Build le 30 novembre](https://grok.com/news/cursor-is-now-grok-build). Un plan de sortie écrit vers Cursor en juin viserait aujourd'hui un produit qui a changé de nom et de propriétaire.

Ce qui change, concrètement :

- **Un réflexe par plan.** Chaque plan de chantier portera une ligne sur son effet sur la portabilité. Pas une interdiction : une ligne qui oblige à voir le couplage au moment où il se crée, et à le classer dans l'un des trois cas.
- **Remettre le savoir dans le bon fichier.** Le fichier d'instructions que les autres outils lisent doit porter les conventions, et laisser l'orchestration à l'emballage de Claude Code. C'est une fiche ouverte dans mon backlog, pas encore un chantier.
- **Remesurer de temps en temps.** Refaire ce tableau, relire ce qui s'est couplé. Je le propose à mon futur moi, je ne le promets pas : je viens de montrer ce que valent mes cadences quand rien ne les force.

En juin, j'écrivais qu'un plan jamais exécuté reste une hypothèse. Six mois plus tard, j'ajoute ceci : une hypothèse qu'on ne remesure pas cesse même d'être une hypothèse sur le présent. Ce que j'ai réellement, ce n'est pas une sortie. C'est un dépôt dont je sais enfin dire ce qui partirait avec moi, ce qui resterait, et ce qui s'est attaché en chemin.

---

*Nabil Sidhoum — Senior .NET Tech Lead, Paris. Spécialisé fintech/wealthtech, Clean Architecture, industrialisation d'agents IA en production.*

*GitHub : [nabil-sidhoum](https://github.com/nabil-sidhoum) — Portfolio : [nabil-sidhoum.github.io](https://nabil-sidhoum.github.io)*
