Cela vaut pour tous les screenshots effectués avec les touches :
- `cmd`+`shift`+`3` (screenshot de l'écran entier)
- `cmd`+`shift`+`4` (screenshot d'une partie sélectionné de l'écran)
- `cmd`+`shift`+`4`+`space` (screenshot d'une fenêtre)

Ouvrir un terminal
```shell
defaults write com.apple.screencapture location /Users/<utilisateur>/Pictures/screenshot/
killall SystemUIServer
```