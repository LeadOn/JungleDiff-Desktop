# Installer JungleDiff

[Télécharge la dernière version](https://github.com/LeadOn/JungleDiff-Desktop/releases/latest), puis suis les étapes de ton
système.

## Windows

1. Lance `JungleDiff_<version>_x64-setup.exe`. Aucun droit administrateur n'est nécessaire.
2. Si SmartScreen affiche « Windows a protégé votre ordinateur », choisis **Informations complémentaires**, puis
   **Exécuter quand même**.
3. Ouvre JungleDiff depuis le menu Démarrer.

## macOS

La version macOS n'est pas encore publiée ici.

1. Ouvre `JungleDiff_<version>_universal.dmg` et glisse JungleDiff dans **Applications**.
2. Lance l'application. macOS refuse de l'ouvrir la première fois.
3. Va dans **Réglages Système**, **Confidentialité et sécurité**, tout en bas, et choisis **Ouvrir quand même**.

Si macOS dit que l'application « est endommagée », lance cette commande dans le Terminal, puis rouvre-la :

```bash
xattr -cr /Applications/JungleDiff.app
```

## Première ouverture

Connecte-toi dans la fenêtre, puis lance League of Legends : l'application trouve le client toute seule. Elle ne le
modifie jamais.

Pour voir les overlays en jeu, règle League sur **Sans bordure** dans ses options vidéo.
