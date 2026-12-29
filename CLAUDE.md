# ansible-role-element-web — instructions du dépôt Ansible

Lire `../CLAUDE.md` et les documents communs si présents. Si ce dépôt est cloné seul, demander les exigences et contrats pertinents. Inspecter l'état Git et le contenu réel du rôle avant d'affirmer une structure ou un comportement.

## Périmètre
Ce dépôt gère le déploiement et la configuration d'Element Web. Ne pas y introduire la logique métier d'ARN-Messager, la persistance des autorisations ou les tâches d'orchestration propres au bot. Toute modification de parcours utilisateur, d'authentification, de configuration Matrix ou de chiffrement doit être évaluée contre le contrat global et les comportements réels d'Element.

## E2EE et parcours utilisateur
Le POC ARN-Messager actuel n'implémente pas E2EE. Ne pas supposer que les conversations privées créées par Element sont non chiffrées, ni qu'un message non chiffré est lisible dans un salon chiffré. Le support E2EE du bot est une évolution future distincte, non une fonctionnalité à activer ici par défaut. Toute adaptation UX liée aux antichambres nécessite une décision explicite et des tests.

## Validation
Préserver l'idempotence et la compatibilité du rôle ; vérifier les templates, variables, versions et méthodes de test réellement présentes. Ne pas déployer ni modifier un environnement réel sans accord.

## Gouvernance Git du dépôt

La section « Gouvernance Git » de `../CLAUDE.md` s'applique intégralement à ce dépôt. Si ce fichier parent est absent (clone autonome), demander ces règles au propriétaire avant toute opération Git autre qu'une consultation ; en tout état de cause, Claude ne crée jamais de commit.
