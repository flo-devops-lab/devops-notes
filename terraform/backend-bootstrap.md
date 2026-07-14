# Terraform - Bootstrap du backend S3/DynamoDB

## Le paradoxe du "chicken-and-egg"
Pour utiliser un backend distant S3, il faut que le bucket S3 (et la table DynamoDB de lock) existent déjà - mais les créer nécessite un `apply`, qui a lui-même besoin d'un endroit où stocker SON state. 
Solution : un dossier séparé (`bootstrap/`), en state **local**, dont le seul rôle est de créer ces deux ressources une fois pour toutes.
Ce state local ne doit jamais être migré vers le bucket qu'il vient de créer (dépendance circulaire si jamais il fallait un jour le détruire/recréer).

## Les blocs fondamentaux
- `provider` : configure le fournisseur cloud (ici AWS + région)
- `resource` : déclare une ressource à créer/gérer
- `variable` : déclare un paramètre d'entrée (valeur fournie ailleurs : `.tfvars`, CLI, env), pas assignée au même endroit contrairement à une variable Python classique
- `output` : expose une valeur calculée après `apply`, réutilisable ailleurs (autre module, CI/CD)
- `state` (`terraform.tfstate`) : mémorise la correspondance entre le code déclaré et les ressources réelles sur AWS — sans ça, Terraform ne peut pas savoir quelle ressource AWS correspond à quel bloc de code
- `backend` : où et comment ce state est stocké — local (fichier sur disque) ou distant (S3, entre autres)

## Pourquoi un remote backend même en solo
Pas seulement pour le travail en équipe : protège aussi contre la perte du state (disque HS), évite qu'il traîne versionné par erreur dans Git, et surtout permet le **lock** 
- utile même seul, si un `apply` manuel en local se déclenche pendant qu'un pipeline CI/CD lance le sien en parallèle sur la même infra.

## Le lock DynamoDB (`LockID`)
- `LockID` est le nom **imposé** (casse exacte) de l'attribut de partition attendu par Terraform — pas une valeur à choisir, juste le nom de la colonne.
- Terraform écrit un item avec cette clé au début d'un `apply`, le supprime à la fin. Un deuxième `apply` concurrent ne peut pas écrire le même item tant qu'il existe → attend ou échoue proprement, au lieu de corrompre le state.
- 
## Note : dynamodb_table vs use_lockfile
Le paramètre `dynamodb_table` dans le backend S3 est marqué **deprecated** par HashiCorp au
profit de `use_lockfile = true` (verrouillage natif via S3, sans DynamoDB). Décision : je
garde `dynamodb_table` volontairement pour l'instant : mécanisme encore couvert par la
certif Terraform Associate visée, et la table DynamoDB est déjà provisionnée et sécurisée.
À réévaluer une fois la certif passée.

## Séparer les fichiers `.tf` (network.tf, compute.tf...)
Terraform fusionne tous les fichiers `.tf` d'un même dossier - le découpage en plusieurs fichiers n'a **aucun effet sur l'exécution**, c'est uniquement pour la lisibilité humaine.

## Erreur de conception à éviter : gérer ses propres droits IAM avec Terraform
Modifier la policy IAM de l'utilisateur qui exécute Terraform, via ce même Terraform, recrée le même paradoxe circulaire que le state. Pour un ajustement ponctuel de droits sur son propre compte, la console AWS reste le bon outil — Terraform se réserve à l'infra applicative.
