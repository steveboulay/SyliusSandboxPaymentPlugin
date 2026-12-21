# CLAUDE.md

Consignes pour Claude Code dans ce dépôt. Le README présente le plugin à un lecteur ; ce fichier dit comment y travailler.

## Le projet

SyliusSandboxPaymentPlugin simule un prestataire de paiement pour Sylius 2 : un moyen de paiement « Sandbox » configurable dans l'admin, une page de paiement simulée servie par le plugin lui-même, des webhooks signés en HMAC-SHA256, puis le remboursement. Il ne demande ni compte ni clé chez un vrai prestataire, et tout se teste en CI. C'est un outil de test : il ne doit jamais être présenté comme utilisable en production.

C'est aussi un projet d'apprentissage. Steve développe en PHP depuis 2009 et en Symfony depuis 2019 ; il découvre ici Sylius 2, les tests automatisés, la CI et le travail par pull request. Dépôt public sur GitHub (`steveboulay/SyliusSandboxPaymentPlugin`), paquet `steveboulay/sylius-sandbox-payment-plugin`, namespace `SteveBoulay\SyliusSandboxPaymentPlugin`.

## Façon de travailler

- **Steve écrit les tests et le code de production.** Pour chaque cycle, Claude donne la liste des cas à couvrir, avec pour chacun l'erreur à réintroduire pour vérifier le test, puis les pistes et les notions utiles (l'interface Sylius à implémenter, le service à injecter, la transition à appliquer). Il n'écrit ni les tests ni le code à la place de Steve, sauf demande explicite sur un point précis : ce qu'il donne alors est noté dans `NOTES-IA.md`. Le câblage Sylius (services, tags, routes, hooks Twig) suit la même règle. Claude découpe le travail, explique et relit comme en revue de code. Steve doit pouvoir expliquer chaque ligne du dépôt.
- **Vérifier ce qu'on avance.** Une liste de cas, une piste ou un exemple se vérifie avant d'être donné : en local, sur une implémentation de référence que Claude retire ensuite. Dans une session distante, où Sylius ne tourne pas, Claude le dit clairement.
- **Test d'abord, un test à la fois.** Depuis l'étape 3.2, le test rouge est commité seul (`test: …`), puis le code qui le fait passer dans un commit à part (`feat: …` ou `fix: …`). Jusqu'à l'étape 3.1, test et classe partaient dans le même commit, et `WebhookSignature::verify()` a été écrite avant ses tests : ne pas présenter ces classes comme du TDD visible dans l'historique.
- **Un test vert dès son premier lancement ne prouve rien.** On réintroduit à la main l'erreur qu'il vise, on le voit échouer, puis on remet le code en état.
- **Chaque condition du code a un test qui échoue sans elle.** Un test de rejet n'enfreint qu'une seule règle à la fois, sinon un autre contrôle le fait passer à tort : l'en-tête `t=abc,v1=xyz` de l'étape 1 cumulait deux défauts et restait refusé même avec une expression régulière cassée.
- **Désigner les tests par leur nom de méthode** (`it_rejects_a_modified_timestamp`), jamais par un numéro.
- **Expliquer Sylius par Symfony.** Steve connaît Symfony, Messenger, le composant Form, Twig et API Platform : rattacher chaque mécanisme de Sylius à ce qu'il fait côté Symfony (un tag lu par une compiler pass, une commande envoyée sur un bus Messenger, une transition du state machine).
- **Vérifier avant d'affirmer.** Sylius 2.2 et 2.3 n'ont pas toujours les mêmes signatures, et PHPUnit 10.5, PHPStan 2 et Symfony 7.4 diffèrent des versions plus anciennes. Lire le code de Sylius (`vendor/sylius/sylius`, ou GitHub pour l'autre version) avant d'affirmer un comportement ou un nom de service. `Sylius/StripePlugin` sert de référence pour brancher une passerelle Payment Request.
- **Ne pas commiter ni pousser.** Steve le fait lui-même. Proposer les commandes et les messages de commit s'il le demande.
- **Session distante (claude.ai).** Ni Docker ni Packagist n'y sont disponibles : Claude lit le dépôt public avec `git clone`, Steve écrit « poussé » quand une branche est prête à relire, et ce sont la CI et le poste de Steve qui font foi.
- **Avec Steve :** en français, en le tutoyant, avec des réponses détaillées et sans tics de langage. Le dépôt, lui, est en anglais (voir Conventions).

## Organisation du dépôt

```
src/
  Core/                 règles métier en PHP pur, sans Sylius ni Symfony (Webhook/WebhookSignature)
  Command/              commandes Payment Request (CapturePaymentRequest)
  CommandProvider/      transforment une demande de paiement en commande
  CommandHandler/       traitent les commandes sur le bus sylius.payment_request.command_bus
  OrderPay/Provider/    réponses HTTP du parcours de paiement (redirection en 303)
  Controller/           page de paiement simulée (SimulatedPaymentPageAction)
  Form/Type/            formulaire de configuration de la passerelle (webhook_secret)
  DependencyInjection/  extension et configuration du bundle
config/
  services/*.php        déclaration des services, avec leurs arguments
  routes/shop.yaml      route de la page simulée
  twig_hooks/           hooks Twig de l'admin
  config.yaml           groupes de validation de la passerelle sandbox
templates/              admin/ (champ du secret) et shop/simulated_payment.html.twig
translations/           messages.en.yaml et messages.fr.yaml
tests/
  Unit/                 miroir de src/, avec TestCase et des mocks
  Integration/          KernelTestCase : enregistrement de la passerelle, route, template
  Functional/           WebTestCase, vide jusqu'à l'étape 4
  Behat/                contextes et suites, vides jusqu'à l'étape 3.4
  TestApplication/      réglages de l'application Sylius de test (.env, bundles, routes)
features/               scénarios Behat ; la CI saute Behat tant qu'il n'y en a aucun
docs/adr/               décisions d'architecture
NOTES-IA.md             journal de l'usage de l'IA, en français
```

- `src/Core` n'importe aucune classe de Sylius ni de Symfony (ADR 0002). Rien ne le vérifie en CI : le contrôler en revue. Les prochaines règles métier y vont aussi : `SimulatedPaymentOutcome`, puis la correspondance entre résultat et transition de paiement.
- Le parcours suit le système Payment Request de Sylius 2, pas Payum (ADR 0001) : pour chaque action (`capture`, puis `status`), un fournisseur de commande, un handler et un fournisseur de réponse HTTP. Ils sont branchés sur la passerelle `sandbox` par `ActionsCommandProvider` et `ActionsHttpResponseProvider`, dans `config/services/payment.php`.
- L'état d'un paiement simulé tient dans `Payment::details` : ni entité ni migration pour la v0.1.0.
- La page simulée est une page HTML autonome, sans la mise en page de la boutique, pour rappeler le site d'un prestataire externe.

## Commandes

Depuis la racine du dépôt, dans la WSL, avec Docker Desktop lancé. PHP, Composer et Node tournent dans les conteneurs.

```bash
make init              # première installation : compose.override.yml, composer install, assets, conteneurs
make up                # démarre les conteneurs ; make down les arrête
make database-reset    # base supprimée, recréée et migrée
make load-fixtures     # boutique de démonstration ; efface le moyen de paiement Sandbox
docker compose exec php vendor/bin/console sylius:payment:generate-key
docker compose exec php vendor/bin/console cache:clear    # après un changement dans config/
make php-shell         # shell dans le conteneur PHP
```

Boutique sur http://localhost, admin sur http://localhost/admin (`sylius` / `sylius`).

Contrôles, les mêmes que la CI :

```bash
make ecs        # standard de code Sylius ; correction : docker compose run --rm php vendor/bin/ecs check --fix
make phpstan    # niveau max sur src/ et tests/
make lint       # lint:twig templates et lint:yaml config translations
make phpunit    # toutes les suites, en environnement test
make behat      # rien tant que features/ est vide
```

Un seul test, puis la couverture des tests unitaires :

```bash
ENV=test docker compose run --rm php vendor/bin/phpunit --filter it_rejects_a_modified_timestamp
ENV=test docker compose run --rm -e XDEBUG_MODE=coverage php vendor/bin/phpunit --testsuite=unit --coverage-text
```

`ENV=test` est indispensable : le conteneur prend `APP_ENV` dans la variable `ENV` (`prod` par défaut, `dev` avec `make`), et la ligne `APP_ENV` de `phpunit.xml.dist` ne remplace pas une variable déjà définie. Sans lui, les tests d'intégration échouent sur `test.service_container`.

Un travail n'est terminé que lorsque `make ecs && make phpstan && make lint && make phpunit` passe en local, puis la CI sur ses trois configurations.

## Conventions

- Code, identifiants, noms de tests, messages d'exception, README, ADR et messages de commit en anglais. `NOTES-IA.md` en français. Chaque clé de traduction est ajoutée en même temps en anglais et en français.
- `declare(strict_types=1);` dans chaque fichier PHP. Classes `final` ; `final readonly` dès qu'elles reçoivent des dépendances par le constructeur. Propriétés promues dans le constructeur, avec une virgule après le dernier paramètre quand ils tiennent sur plusieurs lignes.
- Ordre dans une classe : constantes, propriétés, constructeur, méthodes publiques, méthodes privées.
- Comparaisons Yoda, comme le veut le standard Sylius : `'' === $url`, `PaymentRequestInterface::STATE_PROCESSING === $paymentRequest->getState()`.
- Exceptions suffixées `Exception`, dérivées d'une exception SPL (`\RuntimeException`, `\LogicException`, `\InvalidArgumentException`). Le message est une phrase anglaise complète, avec un point final.
- Préfixe `steve_boulay_sylius_sandbox_payment` pour les identifiants de services (suivi d'un `.`), les clés de traduction (`.`) et les noms de routes (`_`). Templates sous `@SteveBoulaySyliusSandboxPaymentPlugin/`. Un nom de route ou de template utilisé dans le code est une constante de classe, comme `CapturePaymentRequestHandler::SIMULATED_PAYMENT_PAGE_ROUTE`.
- Services déclarés à la main dans `config/services/*.php`, avec leurs arguments : ni autowiring ni autoconfiguration.
- Pas d'en-tête de copyright dans les fichiers : `LICENSE` et l'historique Git suffisent.
- Un commentaire dit pourquoi, pas ce que fait la ligne.

Tests :

- Classes `final` qui étendent `TestCase` (unitaires) ou `KernelTestCase` (intégration), dans le namespace `Tests\SteveBoulay\SyliusSandboxPaymentPlugin\…` qui suit le chemin du fichier. L'extrait VS Code `testcase` (`.vscode/tests.code-snippets`) crée le squelette.
- Attribut `#[Test]` et méthodes `it_…` en snake_case : `it_rejects_…` pour un refus (jamais `refuses`), `it_does_not_…`, `it_returns_a_404_…`. Assertions en `self::assert…`.
- Valeurs fixes en constantes privées : `HASH` (un UUID), `SECRET`, `URL`, `TEMPLATE`.
- Cas multiples avec `#[DataProvider]` : une méthode `public static` qui renvoie un `iterable` de `yield` nommés, documentée par `@return iterable<string, array{…}>`.
- Préparation commune dans `setUp()`.
- Tout test qui attend une exception vérifie aussi son message avec `expectExceptionMessage()`.

## Pièges connus

### Sylius

- **Deux versions.** `HttpResponseProviderInterface` reçoit un `RequestConfiguration` en 2.2 et un `Request` en 2.3 : le premier paramètre est typé `Request|RequestConfiguration`. Toute nouvelle interface Sylius se vérifie dans les deux versions, que la CI teste toutes les deux.
- **Transport `sync://`.** `SYLIUS_MESSENGER_TRANSPORT_PAYMENT_REQUEST_DSN` vaut `sync://` dans `tests/TestApplication/.env`, `tests/TestApplication/.env.test` et `compose.override.dist.yml`. Sans lui, la demande de paiement part dans une file Doctrine et la redirection n'a pas lieu dans la même requête.
- **Le hash d'une demande de paiement est son identifiant** (`getId()`, un UUID). La route de la page simulée n'accepte qu'un UUID.
- **Montants en centimes.** Ils s'affichent avec `sylius_format_money(devise, langue)`, qui divise par 100.
- **Langue de la page simulée.** Sa route n'a pas de préfixe de langue : la page s'affiche dans la langue par défaut de l'application (`en_US`).
- **Moyen de paiement dans l'admin.** Il n'existe que dans la base locale, et `make load-fixtures` l'efface. Pour le recréer : code `sandbox`, canal Fashion Web Store coché, type Sandbox, **Use Payum décoché** (coché par défaut, il enverrait le paiement à Payum), webhook secret `whsec_test`, nom `Sandbox`.
- **Clé de chiffrement.** Sylius chiffre la configuration des passerelles avec une clé rangée dans `vendor/sylius/test-application/config/encryption/`. Une réinstallation des dépendances peut la supprimer : relancer `sylius:payment:generate-key`.
- **Cache.** Le conteneur de services est compilé : après un changement dans `config/`, lancer `cache:clear`.
- **Intelephense P1110.** Sur une commande qui utilise `PaymentRequestHashAwareTrait` avec une propriété promue, Intelephense signale une incompatibilité que PHP accepte. On écrit un constructeur classique (`$this->hash = $hash;`). En général, PHPStan, PHPUnit et la CI font foi, pas l'éditeur.
- **Fichiers à garder.** `config/routes/admin.yaml` est presque vide, mais `tests/TestApplication/config/routes.yaml` l'importe. `config/twig_hooks/shop.yaml` servira aux hooks de la boutique. Le lien `node_modules`, hérité du squelette, est voulu.

### Tests

- **`ENV=test`** pour tout lancement de PHPUnit hors de `make phpunit` (voir Commandes).
- **Mocks PHPUnit.** Une méthode non configurée renvoie une valeur vide : un test de `supports()` qui ne fixe pas l'état de la demande passe pour une mauvaise raison. La première configuration d'une méthode l'emporte : on ne reconfigure pas un mock dans une boucle, on passe par un `#[DataProvider]`.
- **Exceptions.** `expectException()` accepte les sous-classes, et l'`InvalidArgumentException` de Symfony hérite de `\LogicException` : seul le message distingue les deux cas.
- **`hash_equals()`.** Le remplacer par `===` donne le même résultat, donc aucun test ne peut le détecter. C'est connu et expliqué dans l'ADR 0003.
- **Template.** Le test d'intégration pousse une requête dans `request_stack` et fixe la langue du traducteur, parce que le template lit `app.request.locale`.

### CI (GitHub Actions)

- Trois jobs, en PHP 8.3 et Symfony ^7.4 : Sylius ~2.2.0 et ~2.3.0 sur MySQL 8.4, Sylius ~2.3.0 sur PostgreSQL 17. Étapes : ECS, PHPStan, tests unitaires, `composer validate --strict`, `lint:container`, lint Twig et YAML, tests d'intégration, Behat.
- La CI tourne sur chaque pull request et sur `main`, sauf quand seuls des fichiers Markdown changent (`paths-ignore: "**/*.md"`). Une PR de documentation n'a donc pas de CI : c'est normal.
- Après un push, GitHub met deux à quatre minutes à lancer le workflow. Avant, `gh pr checks` et `gh run watch` répondent qu'il n'y a rien à suivre : `sleep 90 && gh pr checks <n> --watch`. Le workflow se lance aussi à la main : `gh workflow run build.yaml --ref <branche>`.
- `gh run view --log-failed` peut rester vide. Le log d'un job se lit avec `gh api repos/steveboulay/SyliusSandboxPaymentPlugin/actions/jobs/<id>/logs`.
- À l'étape 0, les scénarios Behat avec JavaScript recevaient des 502 du serveur de test sur Sylius 2.3 et MySQL. Cause inconnue : les scénarios de l'étape 3.4 s'écrivent sans JavaScript.
- Les avertissements sur Node 20 (actions en v4) et sur `ubuntu-latest` sont connus : la mise à jour est prévue avec la v0.1.0.

## Git et GitHub

- Une branche par étape ou par correction (`feat/…`, `fix/…`, `test/…`, `refactor/…`, `docs/…`, `chore/…`, `ci/…`), une pull request, puis une fusion avec un commit de merge, jamais en squash (ADR 0004) : `gh pr merge <n> --merge --delete-branch`, une fois la CI verte et la revue faite. Les PR #9 à #18 ont été fusionnées en squash, avant cette règle.
- Messages de commit en Conventional Commits, en anglais : `feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`, `ci:`, `style:`. Un commit par intention. Comme tous les commits d'une branche arrivent sur `main`, aucun commit « wip » ou « fix typo » n'y reste au moment de la fusion.
- Une PR ouverte en brouillon (`gh pr create --draft`) ne se fusionne pas : `gh pr ready <n>` d'abord.
- Avant un commit, `git status` et `git diff --stat`. `git commit -m "…" -- <chemins>` ne commite que ces chemins, avec leur contenu sur le disque, quel que soit l'état de l'index.
- L'historique ne se réécrit que sur une branche de travail, avant sa fusion, jamais sur `main` : `git commit --amend`, ou `git commit --fixup <commit>` puis `git rebase --autosquash main`, et `git push --force-with-lease`, jamais `--force`.
- Une branche ne se supprime, ni en local ni sur GitHub, qu'une fois sa fusion visible dans `git log main`. Une branche supprimée trop tôt se retrouve avec `git reflog`, sur le poste où les commits ont été faits.
- Identité de commit : `Steve Boulay`, adresse noreply GitHub `22213991+steveboulay@users.noreply.github.com`, configurée en global sur les deux postes. Le commit du squelette (2 novembre 2026) est parti sans identité : on le laisse tel quel.
- Un tag publié ne se déplace pas : une erreur de version se corrige par une nouvelle version.

## Postes de travail

Steve travaille sur deux postes sous WSL, le Bureau et le Portable, avec le dépôt dans `~/projects/SyliusSandboxPaymentPlugin` sur chacun. Commencer par `git pull --ff-only`. Le code reste dans le système de fichiers de la WSL, jamais sous `/mnt/c`, où les volumes Docker sont très lents.

- **Fichiers téléchargés sous Windows.** Les copier avec `install -m 644 /mnt/c/Users/Steve/Downloads/<fichier> <destination>`, pas avec `cp`, qui garde le droit d'exécution des fichiers Windows. C'est ainsi que `NOTES-IA.md` est arrivé en mode 755.
- **Poste resté de côté plusieurs jours.** `composer.lock` n'est pas versionné et garderait d'anciennes versions : `rm composer.lock && make init`, puis `make database-reset`, `make load-fixtures`, `sylius:payment:generate-key`, et le moyen de paiement à recréer dans l'admin (voir Pièges connus).
- **VS Code.** Ouvert depuis la WSL (`code .`). Le dépôt recommande EditorConfig et Intelephense (`.vscode/extensions.json`) ; les réglages personnels passent par Settings Sync, qui ne synchronise pas les extensions installées côté WSL.

## Journal de l'IA

`NOTES-IA.md` note, étape par étape, ce que Steve a demandé à l'IA, ce qu'elle a proposé, ce qu'il a gardé ou corrigé, et comment il l'a vérifié. Il est écrit en français, à la première personne, au nom de Steve. Les erreurs de l'IA y figurent aussi, sans enjoliver. Claude peut proposer une entrée ; Steve la relit avant de l'intégrer.

- Le tableau « Vue d'ensemble », en tête du journal, dit qui a écrit quoi. Il se met à jour à chaque étape et doit correspondre à l'historique Git : une attribution incertaine se vérifie dans les échanges avant d'être écrite.
- Chaque ligne « Appris » est une notion que Steve sait expliquer sans notes : en entretien, n'importe laquelle peut devenir une question.

Format d'une étape :

```markdown
## AAAA-MM-JJ · Étape N : titre (PR #n)

- **Demandé à l'IA :** …
- **Proposé :** …
- **Gardé / corrigé :** …
- **Vérifié par :** …
- **Bilan :** …
- **Appris :** …

### Tests

- `it_…` : écrit par Steve ou donné par l'IA, et comment il a été vérifié.
```

## Décisions d'architecture

`docs/adr/` suit le format de Michael Nygard (contexte, options, décision, conséquences), avec un modèle (`template.md`) et un index (`README.md`). Une décision nouvelle ou changée donne un nouvel ADR numéroté, dans la même PR que le changement quand c'est possible. Un ADR accepté ne se réécrit pas, sauf pour corriger une justification mal formulée, en le disant dans le message de commit. Les justifications sont celles de Steve : Claude propose, Steve tranche.

ADR en place : 0001 Payment Request plutôt que Payum, 0002 `src/Core` sans Sylius, 0003 signature HMAC-SHA256 avec horodatage, 0004 fusion par commit de merge.

## Feuille de route

0 socle · 1 signature des webhooks · 2 moyen de paiement dans l'admin · 3.1 redirection vers la page simulée · 3.2 choix sur la page simulée · 3.3 mise à jour du statut · 3.4 scénarios Behat · 4 webhooks · v0.1.0 · 5 remboursement · 6 éligibilité (facultative).

Étapes 0 à 3.1 fusionnées (PR #11, #13 et #19). Le plugin a été en pause du 12 novembre au 4 décembre 2026, le temps de terminer planning-gardes.

Prochaine étape, 3.2 :

- trois boutons, Accepter, Refuser et Annuler, dans un formulaire POST protégé par un jeton CSRF ;
- une enum `SimulatedPaymentOutcome` dans `src/Core` ;
- le choix écrit dans `Payment::details`, et refusé si la demande n'est plus en `processing` ;
- le retour vers l'URL d'après-paiement de Sylius, dont le service est à vérifier dans les versions 2.2 et 2.3 avant d'écrire le code.

Limites documentées, à ne pas « corriger » sans en parler :

- page simulée en `en_US` seulement ;
- rejeu d'un webhook possible pendant la fenêtre de 5 minutes, jusqu'à l'étape 4 ;
- pas de changement de secret sans casser les notifications en cours ;
- frontière de `src/Core` vérifiée en revue seulement ;
- ni Payum ni Sylius 1.x, PHP 8.3 minimum ;
- remboursement partiel hors périmètre.

Les pistes (Deptrac pour la frontière de `src/Core`, langue dans l'URL de la page simulée, Dependabot) ne se commencent pas sans que Steve le demande.
