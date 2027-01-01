<p align="center"><img src="images/icone.png" alt="" width="128"></p>

<h1 align="center">Sakura Wars 3 on PC</h1>

<p align="center">
  A recompiler that turns your own copy of <i>Sakura Wars 3</i> (Dreamcast, 2001) into a native Windows game, in Japanese or in French.<br>
  <i>Un recompilateur qui fabrique un vrai jeu Windows à partir de votre propre copie de Sakura Wars 3, en japonais ou en français.</i>
</p>

<p align="center">
  <a href="https://github.com/kitsugeteam/sakura-wars-3-pc/releases/latest"><b>⬇ Download for Windows</b></a> · <a href="#en-français">En français</a> · <a href="https://github.com/kitsugeteam/sakura-wars-3-fr">French translation</a> · <a href="https://github.com/kitsugeteam">Kitsuge Team</a>
</p>

> You need your own copy of the **three Japanese discs** (GDI, CUE or CHD). **No program, artwork, sound or video file from the game is included**: the installer reads your discs and builds the game on your PC.

| | |
|:---:|:---:|
| <img src="images/combat.jpg" alt="A battle in widescreen" width="420"><br>*Battles in true widescreen* | <img src="images/place.jpg" alt="A square in Paris" width="420"><br>*A stroll through Paris* |
| <img src="images/installer_dossier.jpg" alt="Choosing the folder" width="420"><br>*Choose where the game goes* | <img src="images/installer_fabrication.jpg" alt="Building the game" width="420"><br>*The game is built from your discs* |

## Install

1. Download `Sakura-Wars-3-PC-….exe` from the [latest release](https://github.com/kitsugeteam/sakura-wars-3-pc/releases/latest), open it and choose its language: Japanese, French or English.
2. Show the folder that contains your three discs, choose the original Japanese game, our French patch or another team's patch, then the folder for the game.
3. Wait a few minutes: the program on your disc is translated to C++, compiled and checked. A desktop shortcut is created.

Your discs are only read, never copied or changed. Leave them where they are: the game needs them to run. Allow about 2 GB. Windows may show a blue warning, because the program is not signed: click *More info*, then *Run anyway*.

64-bit Windows 10 or 11 and a graphics card with Vulkan. This is an **early version**, still being tested.

## What it adds

- **Widescreen** 16:9 or 16:10 (it follows your screen) for battles and many scenes; the others keep their original 4:3 frame, never stretched.
- **High resolution** 3D battles, with a free camera on the right stick. The 2D art keeps its original look: no AI upscaling.
- **Four save states**, fast-forward, scene skip, display filters: press *Select*.
- **Several memory cards (VMU)**: create a new one with *Y* on the game's own memory card screen, up to eight. Each has its own saves and its own four save states.
- **Resume where you left off**: after the logos, the game offers your latest save state, with its picture, date and episode.
- **Menu in six languages**: Japanese, French, English, Spanish, German and Italian (the story itself is in Japanese or French).
- **No disc swapping**: the three discs follow each other.
- **Our French translation**: switch between Japanese and French from the menu.
- **Another team's patch**, if you bring it: compatible with the [English patch by second-save](https://github.com/second-save/sakura-wars-3-en) (version 1.1). See below.

## Playing in English (or with another team's patch)

Download the patch from its own page, without applying it. In the installer, show your three Japanese discs, choose *Another team's patch*, then the `.zip` you downloaded. Already patched discs (GDI, CUE or CHD) work too. On an installed game, go through *Game language*.

We tried the [English patch by second-save](https://github.com/second-save/sakura-wars-3-en), version 1.1: start of the game and battles of the first two episodes. It is not our work and is not included here; please report translation issues to its authors. Other patches may work, without any guarantee. In-game saves and save states are kept apart from those of the other versions.

## Updates

When the game starts, it looks for a newer version of itself and of the French translation, and asks before installing. Saves and save states are kept.

## Source code and credits

The source code is attached to each [release](https://github.com/kitsugeteam/sakura-wars-3-pc/releases/latest) (GPL-2.0). The engine is based on [dream-recomp](https://github.com/phobos665/dream-recomp). The installer carries [GCC and binutils](https://gcc.gnu.org), [FFmpeg](https://ffmpeg.org) and MAME's `chdman` and [xdelta3](https://github.com/jmacd/xdelta-gpl); their licences are listed in the installer.

AI-assisted, human-directed. AI tools: Claude (Anthropic), with ChatGPT and Codex (OpenAI). The lettering of the French logo, used in the icon, was made with Gemini (Google).

Unofficial, free, fan-made project, not affiliated with SEGA. *Sakura Wars* belongs to SEGA.

---

## En français

**[Télécharger pour Windows](https://github.com/kitsugeteam/sakura-wars-3-pc/releases/latest)** : prenez `Sakura-Wars-3-PC-….exe`.

1. Ouvrez l'installateur, choisissez sa langue (japonais, français ou anglais), puis montrez-lui le dossier qui contient vos trois disques japonais (GDI, CUE ou CHD).
2. Choisissez le jeu japonais d'origine, notre patch français ou le patch d'une autre équipe, puis le dossier où enregistrer le jeu.
3. Attendez quelques minutes : le jeu est fabriqué à partir de vos disques, et un raccourci est créé sur le bureau.

**Rien du jeu n'est fourni** : ni programme, ni image, ni son, ni vidéo. Vos disques sont seulement lus. Laissez-les à leur place, le jeu en a besoin pour tourner. Comptez environ 2 Go. Si Windows affiche un avertissement bleu : *Informations complémentaires*, puis *Exécuter quand même*.

Au lancement, le jeu cherche les nouvelles versions de lui-même et de la [traduction française](https://github.com/kitsugeteam/sakura-wars-3-fr), et demande avant de les installer. Vos sauvegardes sont gardées.

Après les logos, le jeu propose de reprendre votre dernière save state. Dans l'écran de choix de la carte mémoire, *Y* crée un nouveau VMU (huit au plus), avec ses propres sauvegardes et ses quatre save states. Le menu *Select* existe en japonais, français, anglais, espagnol, allemand et italien.

**Patch d'une autre équipe** : si vous l'apportez vous-même (`.zip`, `.xdelta` ou disques déjà patchés), l'installateur s'en sert. Compatible avec le [patch anglais de second-save](https://github.com/second-save/sakura-wars-3-en), version 1.1, essayé sur le début du jeu et les combats des deux premiers épisodes. Il n'est pas de nous et n'est pas fourni ici.

C'est une **première version**, encore en cours d'essai.

Projet de fans, non officiel et gratuit, réalisé avec l'aide de l'IA. *Sakura Wars* appartient à SEGA.
