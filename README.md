# INZA TOOLS - General Osiris (Stutter Vocal & Drum + Reverse)
Plugin AU (Mac) + VST3 (Mac/Windows). 20 presets VOCAL + 20 presets DRUM. Menu SIZE : 50 / 60 / 70 / 80 / 100 %.

## Installer (utilisateur)
**Mac** : double-clic sur `Inza_General_Osiris_Mac.pkg` et suivre les etapes (installe VST3 + AU). Si macOS bloque : clic droit > Ouvrir, ou Reglages Systeme > Confidentialite et securite > "Ouvrir quand meme".
**Windows** : double-clic sur `Inza_General_Osiris_Setup_Windows.exe` et suivre les etapes (installe le VST3). Si SmartScreen s'affiche : "Informations complementaires" > "Executer quand meme".
Relancer ensuite le DAW.

## Utilisation
1. CAPTURE (ou STOP) : enregistre l'audio entrant (jusqu'a 12 s). Lancez la lecture de votre piste.
2. Clic sur la forme d'onde = position du mot ; molette = longueur du mot.
3. PLAY WORD = ecoute le mot ; PREVIEW = ecoute le stutter ; DRAG TO DAW = glisser le WAV dans une piste.
4. Note MIDI (si l'hote envoie du MIDI au plugin) = declenche le stutter.
5. Menu en haut : SIZE (taille de la fenetre) et PRESETS (VOCAL / DRUM). Bouton REVERSE = lecture inversee.
Le BPM suit l'hote automatiquement.

## Compiler (sans rien installer : GitHub)
1. Creez un depot GitHub et envoyez tout ce dossier.
2. Onglet Actions > "Build Inza Osiris" > attendre ~10 min.
3. Telechargez les artefacts "Mac-Installer" (.pkg) et "Windows-Installer" (.exe).

## Compiler en local
`cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --config Release`
(CMake 3.22+, Xcode ou Visual Studio 2022 ; JUCE 7.0.12 est telecharge automatiquement.)
