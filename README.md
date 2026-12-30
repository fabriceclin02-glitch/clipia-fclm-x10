# FCLM X10 Clipia — S3

**Le modèle de langage de Clipia Studio, conçu pour tourner en LOCAL sur Windows.**

![Clipia — l'assistante de FCLM X10 Clipia](assets/clipia-femme.webp)

> ⚠️ **Version S3 — encore en apprentissage.**
> La S3 est une étape d'entraînement terminée et vérifiée, pas la version finale. La S4 suivra, puis la version finale **FCLM V10**.
> **Les poids du modèle ne sont pas téléchargeables ici.** Clipia vend l'accès au modèle, jamais le fichier. Tout accès se fait de façon contrôlée, via Clipia X10 Ultra.

## C'est quoi ?

**FCLM X10 Clipia** est le modèle personnel créé par **Clipia Studio** (France).

- Un **modèle local** : il s'exécute sur la machine de l'utilisateur, via llama.cpp / GGUF, sans envoyer ses conversations à un cloud tiers.
- Une assistante intégrée : **Clipia**, l'assistante du modèle FCLM X10 Clipia — un personnage unique, toujours animé, qui discute par écrit ou en **mode appel** (micro, voix française, bouche animée au rythme de la voix).
- Un modèle pensé pour le français, le dialogue naturel et direct, le code, la création (images, vidéo, clips, voix) et le pilotage d'outils et d'agents spécialisés.

## Ce que l'application fait

- **Discussion écrite** avec les résultats affichés dans le fil (images, code, documents).
- **Mode appel** : on parle à Clipia comme au téléphone, elle répond à voix haute.
- **Import universel de fichiers** dans la conversation : images, PDF, documents, audio, vidéo, code, archives.
- **Mémoire locale** : Clipia retient ce qu'on lui apprend, sur la machine de l'utilisateur — rien ne sort sans son accord.
- **Discussions et projets** organisés, cherchables, renommables.
- **Modèles cloud gratuits branchables** (clé personnelle de l'utilisateur) : **Groq — ultra rapide — en tête**, puis Cerebras, SambaNova, OpenRouter, Gemini gratuit, Mistral, Hugging Face, GitHub Models, ou tout endpoint compatible OpenAI. Routage automatique : Clipia choisit le moteur selon la demande, avec repli sur le modèle local.
- **Deux profils selon la machine** : petite machine → cloud gratuit d'abord, modèle local en repli ; grosse machine → modèle local en pleine puissance, cloud en renfort.
- **Simple et accessible** : gros boutons, gros caractères, français simple — pensé aussi pour les personnes âgées.

## Installation (Windows)

1. Téléchargez **Clipia-Setup.exe** (dossier `installateur/` de ce dépôt, ou la dernière *Release*).
2. Lancez-le : il installe le moteur llama.cpp officiel, crée le raccourci « Clipia » sur le Bureau et ouvre l'interface locale.
3. Branchez gratuitement un modèle cloud (Groq en premier, lien « Créer ma clé » dans l'application) ou utilisez le modèle local dès qu'il est livré avec votre accès.

> **Limite honnête de la v1** : le fichier du modèle FCLM S3 n'est **pas** inclus dans l'installateur. Il est en cours de récupération depuis la plateforme d'entraînement. L'application fonctionne dès maintenant en mode cloud gratuit ; le mode local s'activera dès le modèle déposé dans son dossier.

## Caractéristiques — S3

| Caractéristique | Valeur vérifiée |
|---|---|
| Nom officiel | FCLM X10 Clipia |
| Étape présentée | S3 (la S4 suivra) |
| Modèle de base | Qwen 2.5 7B Instruct (Apache 2.0) |
| Méthode d'entraînement | QLoRA (affinage, pas un entraînement from scratch) |
| Entraînement S3 | Kaggle, 2× GPU T4 |
| Durée S3 | 2 h 45 min 57 s (9 956,7 s) |
| Pas d'entraînement | 754 / 754 — terminés |
| Perte finale (loss) | 0,098 |
| Point de départ S3 | Checkpoint S2 (`fclm-s2-final`) |
| Adaptateur S3 | `fclm-s3-final` — 349,24 Mo — **non public** |
| Modèle fusionné S3 | `fclm-x10-merged` — 7,48 Go — **non public** |
| Export GGUF S3 | Échoué en S3 (conflit de dépendances) — rattrapage prévu dans la suite de l'entraînement |
| Format de service visé | GGUF (llama.cpp) — la v4 servait un GGUF Q4_K_M de 4,4 Go, alias `fclm-x10-clipia`, contexte 32 768 |
| Langue principale | Français |
| Exécution | **Locale** — llama-server / llama.cpp, sur la machine de l'utilisateur |

## Aperçus de l'interface

Le fil de discussion, avec les résultats affichés en ligne et le moteur réellement utilisé indiqué sous chaque réponse :

![Discussion](captures/maquette-1-discussion.webp)

Le mode appel, avec les états du personnage (elle écoute / elle parle) :

![Appel](captures/maquette-2-appel.webp)

Les branchements : modèles gratuits et payants, chacun avec son lien pour créer sa clé :

![Plugins et modèles](captures/maquette-3-plugins-modeles.webp)

## Accès

Pas de téléchargement libre des poids — ni ici, ni ailleurs.

L'accès au modèle se fait uniquement via **Clipia X10 Ultra** :
- Site : https://clipiax10-ultra.com
- Formules : 9,90 € à 49,90 € / mois selon l'offre, formule Universelle 400 € / an
- Contact : **Clipia Studio — 07 51 88 06 50**
- Le modèle reste servi par la machine Clipia ou installé en local chez le client dans le cadre de son accès — **l'accès est vendu, pas le fichier**.

## État et suite

- [x] S1 / S2 — étapes d'entraînement
- [x] **S3 — terminée et vérifiée** (754/754 pas, loss finale 0,098)
- [x] Installateur Windows v1 (moteur + interface + mode cloud)
- [ ] Récupération du modèle S3 et conversion GGUF
- [ ] S4 — à suivre (cette page sera mise à jour)
- [ ] S5 « Répondant » — identité et français renforcés, à partir de la base fusionnée S3
- [ ] **FCLM V10 — version finale visée** : codage renforcé, jeux complets, films et clips pilotés de bout en bout, outils images/vidéo/voix intégrés

## Licence

Présentation publique uniquement. Le modèle FCLM X10 Clipia, ses adaptateurs et ses poids sont la propriété de Clipia Studio. Aucune redistribution, aucun téléchargement des poids n'est autorisé depuis ce dépôt.
