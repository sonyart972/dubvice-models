# dubvice-models

Modèle vocal français utilisé par l'app DubVice, téléchargé une seule fois depuis l'onglet **Releases** et vérifié (taille et SHA-256). Ce dépôt ne contient pas le code de DubVice.

## Contenu de la version `fr6-1`

- Pocket TTS français 6 couches, converti en Core ML (fp16).
- Huit états de voix de synthèse DubVice (Victor, Axel, Léa, Nina). Aucune personne réelle n'est imitée.
- Pas d'encodeur : ces fichiers ne permettent pas de cloner une voix.

`modele-rapide.json` donne la taille et l'empreinte SHA-256 de chaque fichier.

## Licence et attribution

Creative Commons Attribution 4.0 International (CC BY 4.0). Voir `LICENSE` et `ATTRIBUTION.md`.

- Pocket TTS, Kyutai, CC BY 4.0 : https://huggingface.co/kyutai/pocket-tts-without-voice-cloning
- Conversion Core ML d'origine, FluidInference, CC BY 4.0 : https://huggingface.co/FluidInference/pocket-tts-coreml
- Modifications par DubVice : décrites dans `ATTRIBUTION.md`.

Fourni sans garantie. Ni Kyutai ni FluidInference n'approuvent DubVice.

## Usages interdits

Comme le demande Kyutai pour Pocket TTS : pas d'imitation d'une personne sans son consentement explicite et légal, pas de désinformation ni de tromperie (dont faire passer un son généré pour un vrai enregistrement), pas de contenu illicite, haineux, harcelant ou portant atteinte à la vie privée. Voir https://github.com/kyutai-labs/pocket-tts#prohibited-use
