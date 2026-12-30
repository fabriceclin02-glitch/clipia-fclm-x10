# Clipia — FCLM X10 — Release v1 (Windows)

## Clipia-Setup.exe — ce qu'il fait

- Installe le **moteur llama.cpp officiel** (version b13840, Windows x64 CPU) dans `%LOCALAPPDATA%\Clipia`.
- Installe l'**interface locale Clipia** : personnage femme officiel, toujours animée, états en couleurs (cyan = écoute, violet = réfléchit, rouge-orangé = parle).
- Crée le **raccourci « Clipia » sur le Bureau** et ouvre l'interface dans le navigateur par défaut.
- **Discussion fonctionnelle** : statut du moteur local affiché honnêtement, moteur réellement utilisé indiqué sous chaque réponse.
- **Modèles cloud gratuits branchables** avec la clé personnelle de l'utilisateur (masquée, stockée localement) : **Groq — ultra rapide — en premier**, puis les autres fournisseurs gratuits et payants, chacun avec son lien officiel « Créer ma clé ».
- **Mode local prêt** : si le fichier du modèle est présent dans le dossier `modele`, le serveur local démarre tout seul (127.0.0.1:8080, alias `fclm-x10-clipia`).

## Vérification

- Fichier : `Clipia-Setup.exe` — 22 195 068 octets (22,2 Mo), PE32+ Windows x86-64, autonome (payload embarqué).
- SHA256 : `41917e96e0cd22334181162625694193809c28db085570703d85f192a31711d5`
- Testé sous émulation Windows (Wine) : extraction complète des 27 fichiers, raccourci créé, moteur correctement non démarré tant qu'aucun modèle n'est présent.
- Non encore testé sur un PC Windows réel.

## Limite honnête de cette v1

**Le modèle FCLM S3 n'est PAS inclus dans l'installateur.** Le fichier du modèle (GGUF) n'existe pour l'instant que dans la sortie du notebook d'entraînement Kaggle ; sa récupération est en cours. Conséquences :

- l'application fonctionne dès l'installation en **mode cloud gratuit** (dès qu'une clé gratuite est branchée, Groq recommandé) ;
- le **mode local FCLM S3** s'activera dès que le GGUF récupéré et converti sera déposé dans le dossier `modele` — aucune réinstallation nécessaire.

Conformément à la règle Clipia, les poids du modèle ne seront jamais publiés en libre accès : on vend l'accès, pas le fichier.

## Suite prévue

- v2 : fonction appel complète, mémoire locale enrichie, personnalisation (manière de parler, choix de la voix), téléchargement du modèle en morceaux avec barre de progression dès sa récupération.
- S4, puis FCLM V10.
