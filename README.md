# Focus Launcher

Focus Launcher est le lanceur Windows de ce projet. Le dépôt contient le code du lanceur et du moteur de jeu associé, avec une interface rebrandée Focus Launcher.

## Build

- Installe Rust via `rustup` et Node.js avec `pnpm`.
- Depuis `launcher/`, lance `pnpm install`, puis `pnpm tauri build`.
- Le binaire de développement est produit sous `launcher/src-tauri/target/release/`.

Le dépôt ne fournit pas de fichiers de jeu. Utilise uniquement une copie du jeu que tu es autorisé à utiliser.

## Licence et attribution

Focus Launcher reprend des travaux issus de LARP et de VODKA. Le code est publié sous GPL-3.0-or-later; `LICENSE` et les avis des dépendances sont conservés. Les remerciements et crédits sont indiqués dans [CREDITS.md](CREDITS.md) et dans les fichiers concernés.
