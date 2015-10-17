Da es bei `homebrew` oder Repository Installation oft zu Problemen kommt (Versionen wechseln, root permissions etc.) hier meine Variante für einfache und stressfreie Linux Installationen für den aktuellen User:

```bash
wget https://nodejs.org/dist/v0.12.7/node-v0.12.7-linux-x64.tar.gz # oder andere Version
tar xzvf node-v0.12.7-linux-x64.tar.gz

# User bin und opt Verzeichnis erstellen
mkdir ~/opt # hier landen manuell installierte Programme fuer den aktuellen User
mkdir ~/bin # und hier nur symlinks bzw. echte binaries

# node und andere Sachen da reinschieben (Webstorm, Java etc. alles was man von Hand installiert)
mv node-v0.12.7-linux-x64 ~/opt

# das bin Verzeichnis in die PATH Variable packen
# dazu die Datei editieren die immer beim Start der Bash (Standard .bashrc) geladen wird editiern
# ganz unten folgendes einfuegen:
# export PATH=$PATH:/home/USER/bin
nano ~/.bashrc

# config neu laden (oder Terminal schliessen und neu oeffnen)
source ~/.basrhc

# Symlinks fuer die binaries machen (damit kann man dann ganz leicht die Versionen austauschen)
ln -s ~/opt/node-v0.12.7-linux-x64/bin/node ~/bin/node
ln -s ~/opt/node-v0.12.7-linux-x64/bin/npm ~/bin/npm

# Falls das so nicht klappt, dann ~ an allen Stellen ausschreiben (v.a. in der .bashrc), ich glaube das hat bei mir mal nicht geklappt

# Testen
node -v
npm -v

# Falls es immer noch nicht geht, dann log out und log in, dann wird alles neu geladen und es sollte passen
```