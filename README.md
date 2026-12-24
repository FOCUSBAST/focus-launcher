# Focus Launcher

Focus Launcher est le lanceur Windows de ce projet. Le dépôt contient le code du lanceur et du moteur de jeu associé, avec une interface rebrandée Focus Launcher.

## Build

- Installe Rust via `rustup` et Node.js avec `pnpm`.
- Depuis `launcher/`, lance `pnpm install`, puis `pnpm tauri build`.
- Le binaire de développement est produit sous `launcher/src-tauri/target/release/`.

Le dépôt ne fournit pas de fichiers de jeu. Utilise uniquement une copie du jeu que tu es autorisé à utiliser.

## Licence et attribution

Le projet reprend et modifie le travail de skuza-oss, publié sous GPL-3.0-or-later. Le fichier `LICENSE` et les avis de licences des dépendances sont conservés. Focus Launcher est un projet communautaire et n’est pas une publication officielle de l’auteur d’origine.