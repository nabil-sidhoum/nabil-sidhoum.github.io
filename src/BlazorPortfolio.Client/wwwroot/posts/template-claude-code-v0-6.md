# Mon relecteur de sécurité ne lisait que le C# : la version 0.6 de mon template Claude Code

*Publié le 19 décembre 2026 — Nabil Sidhoum, Senior .NET Tech Lead*

---

Le 26 novembre, en lisant le skill d'audit de sécurité de Cloudflare, je suis retourné voir ce que faisait le relecteur de sécurité de mon template .NET pour Claude Code. Sa définition le limitait aux fichiers `.cs`. Je le savais, puisque je l'avais écrite, mais je n'avais pas mesuré la conséquence : son rapport ne signalait pas cette limite.

Sur une modification qui touchait une classe C# et une page Razor, il lisait la classe, ignorait la page et concluait « aucune vulnérabilité détectée ». Sur une page Razor seule, il s'arrêtait, et la relecture de PR pouvait approuver le tout sans qu'aucun relecteur de sécurité ait tourné.

J'avais déjà consacré [la version 0.4.1](/blog/template-claude-code-v0-4-1) aux outils qui échouent en silence, et la 0.5 aux étapes qui manquaient au workflow, comme la relecture d'un plan avant sa validation. La 0.6, publiée le 17 décembre, reprend le sujet du silence côté sécurité. Cet article raconte ce qu'elle change, ce que mes essais ont contredit, et ce qui reste à vérifier.

---

## La version en une minute

Pour ceux qui préfèrent commencer par une vue d'ensemble, voici la version résumée en vidéo :

![La version 0.6 de mon template .NET expliquée sur un tableau blanc](/posts/assets/version-0-6-720p.mp4)

Une précision sur les « 70 % de contexte en moins » annoncés dans la vidéo : ils portent sur les consignes que le template envoie à chaque requête, et non sur tout le contexte d'une session. Le détail du calcul est donné plus bas.

---

## Un relecteur qui ouvre les vues et les scripts

Beaucoup de failles d'un site ou d'une application mobile se trouvent en dehors des classes C# : une vue qui affiche un commentaire sans l'encoder, un script qui range un jeton de connexion dans le navigateur, un manifeste Android qui autorise le HTTP en clair.

[![Avant, sur une modification qui mêle une classe C# et une page Razor, le relecteur lit la classe, ignore la page et conclut « aucune vulnérabilité détectée ». Après, il lit les deux, et a pour consigne de n'annoncer « aucune vulnérabilité » que si chaque fichier de son périmètre a été relu](/posts/assets/relecture-securite-v0-6.svg)](/posts/assets/relecture-securite-v0-6.svg)

Le relecteur lit maintenant six types de fichiers au lieu d'un : le C#, les vues `.cshtml` et `.razor`, le JavaScript, et deux fichiers de configuration Android, le manifeste et la configuration réseau. Ses critères sont rangés par type de fichier, et il ne charge que ceux dont la modification a besoin. Le CSS et les bibliothèques JavaScript copiées dans le projet restent hors de son périmètre.

Deux choix ont guidé l'écriture de ces critères :

- **chaque critère décrit aussi le code correct qui ressemble à une faille.** Un `Html.Raw` appliqué à une constante écrite par le développeur ne présente pas de danger. Si le relecteur le signale quand même, on finit par ne plus lire ses rapports ;
- **une absence de critères se voit dans le rapport.** On adopte mon template en recopiant ses fichiers, et il est facile d'en oublier. Si l'agent arrive sans ses critères, il a pour consigne de nommer chaque fichier laissé de côté, et de ne pas conclure « aucune vulnérabilité ».

---

## Ce que l'agent savait déjà

Avant d'ajouter un critère, je fais tourner l'agent sans lui, sur un code où j'ai placé des défauts exprès. Je m'attendais à le voir échouer, puis réussir une fois le critère écrit. Sur deux séries d'essais, il avait déjà tout trouvé :

| Ce que je testais | Sans le critère | Ce que le critère apporte |
|---|---|---|
| Les vues et le JavaScript | Rien : les fichiers n'étaient pas ouverts | Les cinq défauts placés sont trouvés |
| Une API ouverte à tous les sites, un WebSocket et un message JavaScript dont l'origine est mal contrôlée | Les trois défauts étaient **déjà trouvés** | Une sévérité fixée d'avance pour un cas limite |
| Trois actions qu'un autre site peut déclencher à la place de l'utilisateur (CSRF) | Les trois défauts étaient **déjà trouvés** | Un test qui préviendra si une version future ne les trouve plus |
| Qui a le droit de lire quelle donnée | L'accès aux achats d'un autre client était signalé, l'accès au stock interne ne l'était pas | L'agent compare le code à une règle écrite |

Chaque ligne repose sur un ou deux essais, ce qui ne fait pas une statistique. J'en tire tout de même une indication pour la suite : le modèle connaît les failles classiques, et lui réciter la documentation lui apporte peu. Le gain est venu des fichiers qu'il n'ouvrait pas et des décisions qu'il ne pouvait pas connaître.

La dernière ligne du tableau illustre ce second cas. Rien dans le code n'indique si le stock d'un produit est public ou réservé aux employés, parce que cette décision appartient au métier. Le template pose donc la question avant d'écrire une fonctionnalité : qui peut lire cette donnée, et qui peut la modifier ? La réponse est consignée dans le dépôt avec un nom et une date, et la relecture y compare ensuite le code.

Il reste des fichiers qu'aucun relecteur du template ne sait juger : les hooks, les scripts et les workflows de CI, qui contiennent pourtant du code exécuté. Dans l'application qui a adopté le template la première, une PR de ce genre avait été approuvée sans qu'un seul relecteur ait tourné. Le rapport nomme désormais ces fichiers, et son verdict ne dépasse pas AVERTISSEMENT tant qu'une personne ne les a pas lus.

---

## Des protections posées dès le départ

Les en-têtes de sécurité, par lesquels un site indique au navigateur ce qu'il doit refuser, manquent souvent dans un projet neuf. Les faire signaler par le relecteur aurait produit la même remarque à chaque PR. Le template les ajoute donc lui-même quand Claude crée le démarrage d'un site.

Les en-têtes sans risque sont actifs d'office. Pour ceux qui dépendent du projet, Claude pose la question, par exemple pour savoir si le site doit pouvoir s'afficher à l'intérieur d'un autre. Sur un projet existant, il se contente de les proposer, et un refus écrit en commentaire suffit pour qu'il n'y revienne plus.

La CSP, qui liste entre autres les scripts que le navigateur a le droit d'exécuter, demande plus de précautions. Si l'on oublie d'y inscrire le prestataire de paiement, les clients ne peuvent plus payer. Avant d'écrire la consigne, j'ai voulu savoir comment Claude s'y prendrait sans elle, sur un site d'essai : il a activé le blocage d'emblée, sans passer par une phase de test. Sur un vrai site, c'est le risque que je voulais écarter. Le template impose donc un ordre : chercher les scripts, proposer la liste, l'essayer sans rien bloquer, puis l'activer seulement avec l'accord d'une personne.

---

## Le build : deux règles sans effet, un contrôle absent

Le reste de la version durcit le build. Dans les deux premiers cas, la règle était écrite et je la croyais active. Dans le troisième, je n'avais rien prévu.

**Le nommage.** La convention demande d'écrire un champ privé en `_camelCase`. L'application adoptante en avait une vingtaine écrits autrement, et son build ne l'avait jamais signalé. Je pensais qu'il suffisait de passer la règle de suggestion à avertissement, mais l'essai n'a rien donné : `dotnet build` ne remonte aucune violation de nommage tant que cette ligne manque au `.editorconfig` :

```ini
dotnet_diagnostic.IDE1006.severity = warning
```

Comme le template traite les avertissements en erreurs, un champ mal nommé casse maintenant le build. Le mien a cassé le premier, sur deux champs de mes propres tests d'architecture.

**Le passage à .NET 10.** Microsoft ne corrige plus .NET 8 depuis le 10 novembre 2026, et le template demande donc le SDK 10. En rejouant mes tests après la migration, j'ai vu que deux règles ne bloquaient plus le build : l'interdiction de `var` et les accolades obligatoires. Un ancien `:silent`, posé ailleurs dans le même fichier et sans effet jusque-là, l'emportait désormais sur le `error`. Je l'ai su grâce à un test qui compile du code volontairement fautif et vérifie que le build échoue.

**Les paquets NuGet.** Un paquet installé en amène souvent d'autres, et l'un d'eux peut contenir une faille grave. J'avais déjà raconté [une CI cassée par ce type de dépendance](/blog/ci-cassee-dette-invisible), mais le template ne réglait rien à ce sujet. Il refuse maintenant de construire dans ce cas. Le contrôle a servi aussitôt : un de mes projets d'essai utilisait EF Core 8.0.8, qui amène un paquet touché par une faille grave.

---

## 70 % de consignes permanentes en moins

Le template envoie une partie de ses consignes au modèle à chaque requête. Avec tout ce que la 0.6 ajoute, ce volume aurait dû augmenter. Il a baissé, parce que j'ai revu le moment où les règles se chargent.

[![Ce que le template charge à chaque requête : environ 17 100 tokens en version 0.5, environ 5 200 tokens en version 0.6](/posts/assets/contexte-charge-v0-6.svg)](/posts/assets/contexte-charge-v0-6.svg)

Jusqu'ici, sept règles de C# partaient à chaque requête, même pour rédiger un plan ou corriger un workflow de CI. Elles déclarent maintenant les fichiers qu'elles concernent dans un en-tête `paths:`, et n'arrivent que lorsque Claude en ouvre un : un `.cs` pour toutes, et pour certaines un fichier de configuration comme `.editorconfig`.

La part permanente passe ainsi de 64 993 à 19 768 octets. Converti en tokens, à raison d'environ 3,8 octets par token, cela donne à peu près 17 100 tokens avant et 5 200 après, donc près de 12 000 de moins par requête. Le chiffre ne concerne que les consignes du template, et non tout le contexte de la session. Il ne vaut pas non plus pour une séance de développement : dès que Claude ouvre un fichier C#, les sept règles reviennent. Le gain porte sur tout ce qui se fait sans toucher au code.

---

## Ce qui reste ouvert

- **Le chargement des règles n'est pas encore vérifié sur un vrai projet.** Sur une copie du template, les sept règles arrivent bien à l'ouverture d'un `.cs`, et pas avant. Il faudra lire les traces d'une application réelle pour confirmer qu'aucun agent ne perd une règle dont il a besoin.
- **SignalR n'est pas couvert.** Je n'ai pas trouvé dans la documentation de Microsoft ce qui protège la connexion WebSocket d'un hub, donc je n'ai pas écrit de critère.
- **La mise à jour peut casser un build.** Les nouveaux contrôles s'appliquent aussi au code existant, et le SDK 10 devient nécessaire si l'on reprend la configuration du template. Les notes de version commencent par ces ruptures, avec la façon de corriger ou de différer chacune.
- **Cette relecture ne remplace pas un audit.** Le relecteur lit une modification, sans rien exécuter, et il ne voit ni le serveur ni le cloud.

---

## Ce que je retiens

J'avais commencé cette version en pensant apprendre la sécurité à un agent. Mes essais m'ont surtout appris où mes consignes étaient utiles, et deux séries sur quatre ont montré qu'elles n'ajoutaient presque rien à ce que le modèle savait.

Pour la suite, je garde l'habitude de faire tourner l'agent sans la consigne avant de l'écrire. Et quand je lis un rapport sans anomalie, je regarde d'abord la liste des fichiers qu'il a ouverts.

---

*Nabil Sidhoum — Senior .NET Tech Lead, Paris. Spécialisé fintech/wealthtech, Clean Architecture, industrialisation d'agents IA en production.*

*GitHub : [nabil-sidhoum](https://github.com/nabil-sidhoum) — Portfolio : [nabil-sidhoum.github.io](https://nabil-sidhoum.github.io)*
