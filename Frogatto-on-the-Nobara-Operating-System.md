[Mitchell or Dunard Garaus on the Discord reports](https://discord.com/channels/225816341737766912/259520788925906954/1083266339046694932):

**BOOM!** Frogatto is now working on Nobara by using the Distrobox + Ubuntu.
![image](https://user-images.githubusercontent.com/862627/224233672-3a0cb45f-7a72-4946-89d4-8fbb60c44c80.png)

In a console, run:
```bash
sudo dnf install distrobox -y
distrobox-create -i ubuntu:22.04 --name ubuntubox
distrobox-enter ubuntubox
```
Open up the Ubuntu terminal by click on the Ubuntu icon on Fedora. Now, we can basically run through [[Compiling-Frogatto-on-Debian]]. As follows:

```bash
sudo apt update -y && sudo apt install ccache libboost-dev libboost-filesystem-dev libboost-iostreams-dev libboost-regex-dev libboost-locale-dev libimgui-dev libsdl2-image-dev libsdl2-mixer-dev libglew-dev libpng-dev libcairo2-dev libfreetype6-dev libvorbis-dev libglm-dev -y && sudo apt install build-essential git libsdl2-ttf-dev -y 
```

cd your Fedora Home folder and then do these. No need to use Fedora terminal. Ubuntu terminal can do it. 
git clone https://github.com/frogatto/frogatto.git && git clone https://github.com/anura-engine/anura.git
cd anura folder and then run these. git submodule init && git submodule update
Run make to build the anura.
After build. Rename frogatto to frogatto4. Move it to anura/modules/

Run ./anura to play.