# Valorant Auto Launcher
This project automates the process of launching Valorant using python image search.

You will need to replace `oyna.png`(your play button screenshot) and `guncelle.png`(update button screenshot but not necessary if your auto updates are turned on) with your own screenshots to make it work.

### >Note: Don't forget to unpack the compressed file before changing the files and running it.

## How it works:
  1. Runs the Valorant shortcut that's already provided inside the compressed file to activate Riot Client with valorant configs
  2. Runs an image search process until the play button appears
  3. Detects button position, clicks automatically
  then terminates itself so won't use any resources in background
