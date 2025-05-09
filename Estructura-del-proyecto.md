Describe cómo se organiza el código y los archivos principales del proyecto:
- Descripción breve de carpetas y archivos más relevantes

``` 
📂 juego/
│── 📂 api/  
│   ├── apis.php
│   ├── ranking.txt
│   └── time.txt
│
│── 📂 assets/                       # Recursos del juego
│   │── 📂 fonts/
│   │   └── PressStart2P-Regular.ttf
│   │
│   │── 📂 images/                   # Sprites, tilesets, UI
│   │   ├── 📂 characters/
│   │   ├── 📂 inventory/
│   │   ├── 📂 maplocations/
│   │   ├── 📂 objects/
│   │   ├── 📂 tiles/
│   │   ├── cookingModal.png
│   │   ├── dialog.png
│   │   ├── equis.png
│   │   ├── fondohierba.png
│   │   ├── help_*.png (varios archivos)
│   │   ├── helpIconModal.png
│   │   ├── icono_con_musica.png
│   │   ├── icono_sin_musica.png
│   │   ├── indexBackground.png
│   │   ├── mainMenuProvisional.png
│   │   ├── modalAyuda.png
│   │   ├── notificacion.png
│   │   └── rankingcomealong.png
│   │
│   │── 📂 maps/                    # Mapas en JSON
│   │   ├── bubblegumLab.json
│   │   ├── lake.json
│   │   ├── mainMap.json
│   │   ├── ... (otros mapas)
│   │
│   │── 📂 sounds/                  # Sonidos y música
│   │   ├── background_music_edit.mp3
│   │   ├── ending_song.mp3
│   │   ├── win_sound.mp3
│   │   └── README.md
│
│── 📂 src/                         # Código fuente del juego
│   │── 📂 scenes/                  # Escenas del juego
│   │   ├── baseScene.js
│   │   ├── bubblegumLab.js
│   │   ├── lake.js
│   │   ├── ... (otras escenas)
│   │
│   │── 📂 objects/                 # Clases de objetos
│   │   ├── location.js
│   │   ├── NPC.js
│   │   └── player.js
│   │
│   │── 📂 utils/                   # Utilidades y datos
│   │   ├── cookingUI.js
│   │   ├── dialogs.json
│   │   ├── gameTimer.js
│   │   ├── helpUI.js
│   │   ├── inventoryItems.js
│   │   ├── inventoryUI.js
│   │   ├── NPCData.js
│   │   └── positionsScenesTravelingMap.js
│
│── 📂 errors/                      # Páginas de error
│   ├── error403.html
│   ├── error404.html
│   └── errorsStyles.css
│
│── credits.html
│── credits.css
│── credits.js
│── game.html
│── game.css
│── game.js
│── gameOver.php
│── gameOver.css
│── gameOver.js
│── index.html
│── index.css
│── index.js
│── phaser.min.js
│── ranking.php
│── ranking.css
│── ranking.js
│── styles.css
│── README.md
```