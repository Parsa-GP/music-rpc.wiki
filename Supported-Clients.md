# cmus
![cmus-demonstration](https://github.com/user-attachments/assets/824670ab-aa57-4700-bdb7-6d689b02739c)
> [!IMPORTANT]
> 1. You have to install tmux for it to work
> 2. it _might not_ work in windows/wsl

Execute this command in your cmus
and it'll take care of ~~you~~ i mean the client:
``` sh
set status_display_program=/PATH/TO/display-hook.sh
```
and edit the clone directory in `display_hook.sh:14`.

# listen.moe
![listen-moe-demonstration](https://github.com/user-attachments/assets/77a773af-088e-424c-9c72-704e49497e5d)
> [!NOTE]
> Because listen.moe do not have a desktop client, we have to play the tracks online with the script \
> meaning you listen to listen.moe with the client

For running this you need `mpv` and `websockets` packages from pip, install it with:
``` sh
pip install websockets mpv
```
then run it via:
``` sh
python client-listen-moe.py
```