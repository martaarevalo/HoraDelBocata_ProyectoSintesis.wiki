Describe cómo se organiza el código y los archivos principales del proyecto:
- Descripción breve de carpetas y archivos más relevantes

``` 
📂 juego/
│
│── 📂 api/                          # API y archivos de persistencia de datos
│   ├── apis.php  
│   ├── ranking.txt  
│   └── time.txt  
│
│── 📂 assets/                       # Recursos del juego  
│   │  
│   │── 📂 fonts/                    # Fuentes
│   │   ├── MinecraftBold-nMK1.otf  
│   │   ├── MinecraftRegular-Bmg3.otf  
│   │   └── PressStart2P-Regular.ttf  
│   │  
│   │── 📂 images/                   # Sprites, tilesets, UI  
│   │   ├── 📂 characters/  
│   │   ├── 📂 inventory/  
│   │   ├── 📂 maplocations/  
│   │   ├── 📂 objects/  
│   │   ├── 📂 tiles/  
│   │   ├── 📂 helpKeys/  
│   │   ├── 📂 tutorialImg/  
│   │   ├── cookingModal.png  
│   │   ├── dialog.png  
│   │   ├── equis.png  
│   │   ├── fondohierba.png  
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
│   │   ├── ... (otros mapas *.json)  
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
│   │   ├── marcelineHouse.js  
│   │   ├── prismoCube.js  
│   │   ├── scenes.js  
│   │   ├── testMap.js  
│   │   ├── travelingMap.js  
│   │   ├── treeHouse.js  
│   │   └── trompiHouse.js  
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
│── credits.html                    # Paǵinas con sus respectivos css y js
│── credits.css  
│── credits.js  
│── game.html  
│── game.css  
│── game.js  
│── gameOver.css  
│── gameOver.js  
│── gameOver.php  
│── index.html  
│── index.css  
│── index.js  
│── introduction.html  
│── introduction.css  
│── introduction.js  
│── ranking.php  
│── ranking.js  
│── ranking.css  
│── phaser.min.js  
│── styles.css  
│── README.md  

```