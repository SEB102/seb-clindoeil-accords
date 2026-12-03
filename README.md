# SEB-CLINDOEIL-ACCORDS

Même principe que SEB-CLINDOEIL-MIDI-MÉLO, mais l'app ne joue pas une gamme : elle joue les notes d'une **grille d'accords** que l'on saisit. L'ouverture des paupières est répartie sur les notes de l'accord courant, à partir de la basse de l'accord, sur 1 ou 2 octaves au choix. La basse (fondamentale, ou note après la barre oblique : C/E) est placée à l'octave 2 (DO2 = 36) et redoublée à l'octave 1.

Sorties : **Audio (piano)**, **MIDI** (note ou contrôleur), **OSC**.

## Grille d'accords
Accords séparés par des espaces, virgules ou « | » : `C Am F G`, `Dm7 G7 Cmaj7`, `F#m7 Bsus4 E`, `C/E`, ou en français `Do Lam Fa Sol7`.
Qualités reconnues : M, m, 7, maj7, m7, dim, dim7, m7b5, aug, sus2, sus4, 6, m6, 9, maj9, m9, add9, 5 (power chord). Un accord non reconnu est affiché en rouge et sauté.

## Changer d'accord
- **Barre d'espace** (toujours active, sauf pendant une saisie de texte).
- **Regard franc** à droite ou à gauche (au choix), tenu environ 0,4 s. Pour rechanger, ramener d'abord le regard vers le centre.
- **Toucher l'écran** (téléphone, tablette), hors boutons et réglages.
- Clic sur un accord de la grille.
La grille tourne en boucle.

## Lancer
Mac : `lancer.command` (Node.js). Windows : `LANCER.bat` (Node.js, plus loopMIDI pour le MIDI). Page : http://localhost:8802/ — Chrome, Edge ou Opéra pour le MIDI.

Piano : Salamander Grand Piano (A. Holm, CC BY 3.0) via Tone.js. Détection : MediaPipe (Google, Apache 2.0). Licence : CC BY-NC 4.0.
