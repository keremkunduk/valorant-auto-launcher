# Valorant Auto Launcher
This project automates the process of launching Valorant using python image search.

You will need to replace `oyna.png` (your play button screenshot) and `guncelle.png` (update button screenshot but not necessary if your auto updates are turned on) with your own screenshots to make it work.

> **Note:** Don't forget to unpack the compressed file before changing the files and running it.

## How it works:
  1. Runs the Valorant shortcut that's already provided inside the compressed file to activate Riot Client with valorant configs
  2. Runs an image search process until the play button appears
  3. Detects button position, clicks automatically
  4. Then terminates itself so it doesn't use any resources in the background

I wrote it for myself and have been using it with no problems since then, but I cannot give any guarantee that it won't create any problems in the future. However since it doesn't affect anything related to in-game files or the game itself, it should be fine
