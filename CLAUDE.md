# zipsoft.fr

Le fonctionnement du site (construire, ajouter une réalisation, déployer) est décrit dans [README.md](README.md) : le lire avant de commencer.

## Wiki des projets

Règles du wiki, version 2026-12-28c.
David tient un wiki de tous ses projets : dépôt privé `davidp57/wiki-projets`, cloné d'habitude dans `D:\dev\wiki-projets`.
Les mêmes règles, en entier, sont dans son `CLAUDE.md`, section « Règles de gestion imposées aux sessions de projet ».
**Ce dépôt-ci est public : n'y recopier aucun contenu du wiki, ni dans un fichier, ni dans un commit, une PR ou une issue.**

- **Trouver ses pages** : `grep -rl "davidp57/zipsoft.fr" wiki/projets`, qui lit l'en-tête `depots: [propriétaire/dépôt, …]` ; un projet peut avoir plusieurs dépôts et plusieurs pages.
  Si aucune page ne sort, le dire à David dès le début et proposer d'en créer une depuis `wiki/projets/_modele/index.md`, `depots:` renseigné ; ne la créer qu'avec son accord.
- **Au début** : `git pull` sur le wiki ; si ses règles sont plus récentes que la version notée ici, le dire à David et proposer la mise à jour.
  Lire les pages du projet, et une doc ou une page de `wiki/sujets/` seulement si son `resume:` touche au travail du jour.
  Rappeler à David ce qui, dans « À faire », est en retard, bloqué ou lié à sa demande.
- **À la fin**, seulement si une décision a été prise, si quelque chose de réutilisable a été appris ou si « À faire » a changé : mettre à jour la page (ou une doc, ou une règle de `sujets/`), ajouter une ligne à `log.md`, `git pull --rebase`, pousser sur `main` du wiki. Sinon, ne rien écrire.
- **Qui va où, pour ce projet** :
  - Ici : le fonctionnement du site et son déploiement dans le README, la configuration de son conteneur dans `server/`, les bugs et les idées dans les issues, le travail en cours dans les PR.
  - « À faire » du wiki : ce que David fait lui-même (relire un texte, fournir une capture, essayer, décider, donner un accès). Ce qui est déjà suivi ici y tient en une ligne de renvoi.
  - Reste du wiki : les décisions sur le site, et tout ce qui concerne le serveur au-delà de ce site.
- **Forme** : toute page a `type:` et `resume:` (une phrase) ; la page d'entrée reste courte (environ 100 lignes), le détail va dans `docs/` ; « À faire » est une liste simple, sans numéro ni date ; « État » tient en quelques lignes stables, sans version, nombre de tickets ni date de release.
  Avant de committer le retrait d'une ligne de « À faire », dire pourquoi à David (fait, ticket #n, obsolète) et créer le ticket manquant si l'idée est à garder. L'`index.md` à la racine est généré : ne pas le modifier.
- **Fond** : le code, le README et les tickets font référence, le wiki n'en recopie rien ; aucun secret (emplacement et nature suffisent), pas de journal de session brut. Une règle DCS non évidente porte un statut (`etabli`, `suppose` ou `contredit`), sa vérification, la version de DCS et la date.
