# Robloader — guide de travail

Guide pour toute IA qui travaille sur le projet (Claude, Codex, Gemini…). Le mainteneur n'est pas
développeur : lui répondre en français, simplement, sans jargon.

Application de bureau (Windows et macOS) qui télécharge des vidéos YouTube, TikTok, Instagram, X et
Weibo, et rend un fichier prêt à monter dans Premiere Pro. Fonctions : [README.fr.md](README.fr.md).

## État (2026-12-26)
- v2.3.1 publiée le 17/10/2026 (interface en français et en anglais).
- À faire, détaillé dans [tauri/TODO.md](tauri/TODO.md) : passer au module de mise à jour officiel de
  Tauri, rendre la mise à jour silencieuse plus visible.

## Architecture (tout est dans `tauri/`)
Tauri v2, React 19, TypeScript, Vite. yt-dlp, ffmpeg, ffprobe et deno sont embarqués.
- `src-tauri/src/engine.rs` : le moteur. Cookies, appels yt-dlp, découpe et conversion ffmpeg,
  file de téléchargements, réglages (`config.json`), mise à jour.
- `src-tauri/src/lib.rs` : fenêtre, matériaux natifs, liste des commandes appelables par le front.
- `src-tauri/src/macos_ui.rs` : interface macOS **native** (NSToolbar + volet AppKit). La webview n'y
  affiche que la file. Contexte : `docs/redesign-macos/`.
- `src-tauri/src/i18n.rs` : langue de l'interface, tenue côté Rust car l'interface macOS est construite
  avant le front. Le front la lit par `get_language` et la change par `set_language`.
- `src/App.tsx` : état commun ; `WinLayout.tsx` et `MacLayout.tsx` : une présentation par système ;
  `src/i18n/fr.ts` et `en.ts` : textes.
- `src-tauri/installer/nsis-hooks.nsh` : désinstalle l'ancienne V1 avant d'installer la V2.

## Commandes (depuis `tauri/`)
```bash
npm install
npm run prepare-bins    # télécharge les binaires embarqués, à faire avant tout build
npm run tauri dev       # lance l'app
npm run build           # vérifie les types et construit le front
npm run tauri build     # installeur pour le système courant
```
Il n'y a pas de tests automatisés. Sous Linux, la fenêtre s'ouvre sans les matériaux Mica/Vibrancy :
le rendu se juge sur Windows 11 et macOS.

## Publier une version
1. Même numéro dans `tauri/package.json`, `tauri/src-tauri/Cargo.toml` et
   `tauri/src-tauri/tauri.conf.json` (et leurs fichiers lock), puis PR vers `main`.
2. Après fusion, pousser un tag `vX.Y.Z` : `.github/workflows/build.yml` construit Windows et macOS, puis
   prépare une release **brouillon**.
3. Le mainteneur teste et publie lui-même : c'est la publication qui propose la mise à jour aux utilisateurs.
- Ne pas renommer les installeurs : `pick_url` (engine.rs) les cherche par leur nom natif Tauri.
- Version de test : pré-release GitHub avec l'installeur joint tel quel (les artefacts d'Actions sont
  zippés). `releases/latest` ignore les pré-releases, les utilisateurs ne la voient donc pas.

## Pièges connus (ne pas réintroduire)
**yt-dlp / YouTube**
- Pas de `formats=missing_pot` : il garde des pistes audio mortes, donc des vidéos sans son.
- Pas de découpe par yt-dlp (`download_ranges`) : blocage sur certaines sessions. On télécharge tout, puis
  ffmpeg coupe.
- Découpe d'un extrait H.264 : ré-encoder (libx264). `-c copy` s'aligne sur l'image clé précédente et
  déborde de plusieurs secondes.
- Clients YouTube : `default,android_vr,web_embedded`. Sans moteur JavaScript (deno), la 1440p et la 4K
  sont bridées ou refusées.
- `--force-ipv4` est volontaire : la route IPv6 vers les serveurs vidéo est cassée sur certains réseaux.
- Firefox passe avant les autres navigateurs pour les cookies : Chrome verrouille sa base quand il est ouvert.
- `detect_browsers()` constate qu'un navigateur est installé, pas que ses cookies sont lisibles. Le secours
  fiable est un fichier `cookies.txt` (emplacements dans `cookie_path()`).

**Application**
- Les libellés de qualité et de format restent les **valeurs françaises** envoyées au moteur ; seul leur
  affichage est traduit.
- Lecture du registre Windows : réutiliser `hkcu_string` / `hkcu_dword`. La constante HKEY doit être étendue
  par des zéros ; `as i32 as isize` donne un handle invalide.
- Tout ce qui touche AppKit tourne sur le thread principal.
- macOS : construire avec le Xcode du workflow, car l'aspect des fenêtres dépend du SDK utilisé.

## Règles de travail
- Une branche par sujet, PR vers `main`, jamais de commit direct. Fusion seulement sur accord du mainteneur.
- Dépôt **public** : aucun secret, donnée personnelle ni information interne dans le code, les commits ou les PR.
