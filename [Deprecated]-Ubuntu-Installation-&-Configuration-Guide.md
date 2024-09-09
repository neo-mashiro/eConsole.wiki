![logo](https://assets.ubuntu.com/v1/4e9b777c-ubuntu-orange-on-white.gif)
---
> About partition:
  Unless you're anticipating huge data sets in the db's, there's no need to partition. Use the whole disk. If this is a home setup, Just make it one big partition, use automatic partitioning as offered during installation. Manual partitioning of Linux is really a relic of the days when hard disks were measured in megabytes, not gigabytes.

## - Update
```shell
sudo apt-get update
sudo apt-get upgrade  # be careful!
```

## - Remove default apps
```shell
sudo apt-get remove libreoffice-common  # libreoffice
sudo apt-get remove unity-webapps-common  # Amazon
sudo apt-get remove thunderbird totem rhythmbox empathy brasero
sudo apt-get remove simple-scan gnome-mahjongg aisleriot
sudo apt-get remove gnome-mines cheese transmission-common
sudo apt-get remove gnome-orca webbrowser-app gnome-sudoku
sudo apt-get remove onboard deja-dup landscape-client-ui-install
```

## - Adjust mouse sensitivity and monitor display brightness
```shell
xset m 0/0 0

xrandr -q | grep " connected"  # check HDMI/VGA/DP output device
xrandr --output HDMI-1 --brightness 1
xrandr --output HDMI-1 --brightness 0.5

```

## - Update sources.list
```shell
sudo gedit /etc/apt/sources.list
sudo apt-get update
```

## - Edit hosts
```shell
sudo gedit /etc/hosts  # copy and paste hosts from old pc
sudo /etc/init.d/networking restart  # save hosts and refresh the network
```

## - Unity-tweak-tool
```shell
sudo apt-get install unity-tweak-tool
```

## - Install arc-flatabulous dark theme, set in unity-tweak-tool
```
https://github.com/andreisergiu98/arc-flatabulous-theme
```

## - Install macbuntu-os theme (for cursor), set in unity-tweak-tool
```shell
sudo add-apt-repository ppa:noobslab/macbuntu
sudo apt-get update
sudo apt-get install macbuntu-os-icons-lts-v7
sudo apt-get install macbuntu-os-ithemes-lts-v7
```

## - Install ultra-flat icon theme, set in unity-tweak-tool
```shell
sudo add-apt-repository ppa:noobslab/icons
sudo apt-get update
sudo apt-get install ultra-flat-icons
```

## - Customize bash terminal - zsh
```shell
sudo apt-get update
sudo apt-get install zsh

chsh -s /bin/zsh

# if chsh: PAM: Authentication failure, modify /etc/passwd config like this:
sudo vim /etc/passwd/

# first row, /bin/shell change to /bin/zsh, this row is for root user
# last row, /bin/shell change to /bin/zsh, this row is for current user

zsh --version  # check zsh installation
echo $SHELL    # check default shell, should be /bin/zsh after system restart
```

## - Git
```shell
sudo apt-get install git
git version
git config --global user.name "neo-mashiro"
git config --global user.email "neo-mashiro@hotmail.com"
```

## - Oh-my-zsh
```shell
wget --version
wget https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh -O | sh
# restart computer, then `oh-my-zsh` should work, right click inside the terminal to change profile
```

## - Zsh plugin: autosuggestions
```shell
git clone https://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions

vim ~/.zshrc

# add plugins here, separated by space only
# plugins=(
#          git
#          zsh-autosuggestions  'add here'
# )

# add configs at page end
# source $ZSH_CUSTOM/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh

source ~/.zshrc  # refresh
```

## - Zsh plugin: incr (skip)
```shell
# move to this folder
~/.oh-my-zsh/plugins/incr/incr-0.2.zsh

# grant 777 priviledge
chmod 777 ~/.oh-my-zsh/plugins/incr/incr-0.2.zsh

# add config at page end
vim ~/.zshrc
# source ~/.oh-my-zsh/plugins/incr/incr-0.2.zsh

# refresh
source ~/.zshrc
```

## - Zsh plugin: zsh-syntax-highlighting
```shell
# download
git clone https://github.com/jimmijj/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting

# add plugins in config
# plugins=(
#          git
#          zsh-autosuggestions
#          zsh-syntax-highlighting
# )

source ~/.zshrc   # refresh
```

## - Install fonts: monaco, lato, open sans, source code pro, segoe ui
```shell
# download zip at https://github.com/cstrap/monaco-font  
# unzip files, cd into the folder and run:
sudo ./install-font-ubuntu.sh "https://github.com/todylu/monaco.ttf/blob/master/monaco.ttf?raw=true"

# or install from /home/neo-mashiro/Documents/.font
```

## - Right click inside zsh terminal, set profile, color, font(monaco)

## - Java JDK
```shell
sudo apt-get install openjdk-8-jdk

java -version
javac -version

export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
echo $JAVA_HOME

export PATH=$PATH:$JAVA_HOME/bin
echo $PATH
```

## - Indicator-SysMonitor
```shell
sudo add-apt-repository ppa:fossfreedom/indicator-sysmonitor
sudo apt-get update
sudo apt-get install indicator-sysmonitor

# configuration:
<  IP : {publicip}      CPU : {cpu}/{cputemp}      MEM : {mem}  >
```

## - WPS
```shell
# after installation, need to change the default icon and mimetype
cd /usr/share/applications
sudo nano wps-office-pdf.desktop

sudo rm /usr/share/mime/packages/wps-office-et.xml
sudo rm /usr/share/mime/packages/wps-office-pdf.xml
sudo rm /usr/share/mime/packages/wps-office-wps.xml
sudo update-mime-database /usr/share/mime
```

## - Shutter and Peek

To record high-quality MP4 and GIF using Peek, install [gifski](https://gif.ski/) first and Peek will use it as the encoder for recording. Download the gifski CLI version and run the `.deb` package to install.

```shell
https://blog.csdn.net/hanshileiai/article/details/46843713

shutter -s
shutter --select

sudo add-apt-repository ppa:peek-developers/stable
sudo apt update
sudo apt install peek
```

## - Multiple languages
```shell
# Input method
All Settings -> Language Support -> Add Chinese and Japanese, use fcitx input method system
All Settings -> Text Entry -> Add Chinese and Japanese
Sogou settings -> Advanced -> open fcitx input method configuration -> Add Sogou and Mozc

# fix Chinese GBK encodings for text files
gsettings set org.gnome.gedit.preferences.encodings candidate-encodings "['GB18030', 'GB2312', 'GBK', 'UTF-8', 'BIG5', 'CURRENT', 'UTF-16']"
```

## - Python (OS)
```shell
python --version  # check default

# set python 3.5 as default
sudo update-alternatives --install /usr/bin/python python /usr/bin/python2 100
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 150

python --version  # check again
sudo update-alternatives --config python

# test python
python
>> print("hello world!")
>> exit()

# install pip
sudo apt-get install python3-pip

pip3 --version
pip3 list
```

## - Python (others)

In many flavors of Unix such as Ubuntu and Debian, the OS itself is in part implemented in Python 2.7 or 3.5. However, we would also like to use Python in programming or scientific computation context, which may require some additional language features or packages that are only available in a higher Python version (3.8 or above). For this purpose, the best way is to create a virtual Python environment in the home directory that has the latest stable version, install everything (packages) you need in that folder, so that it is independent of the Python bundled with OS. Otherwise, there could be hard-to-fix conflicts that could either cause the malfunction of your program or the corruption of your OS. With an independent virtual environment installed in a separate folder, though, it's much easier to handle. For example, we can simply create a new project in PyCharm and manually select the virtual environment as our Python interpreter so that there are no conflicts.

```shell
# open terminal Ctrl+Alt+T, the current directory is ~(home) by default
# install virtual environment
virtualenv -p python3.8 py_38_env
source py_38_env/bin/activate
(py_38_env) > pip install ipykernel  # for jupyter notebook kernel
(py_38_env) > python -m ipykernel install --user --name=py_38_env

# install packages
(py_38_env) > pip install numpy
(py_38_env) > pip install scipy
(py_38_env) > pip install matplotlib
(py_38_env) > pip install pandas
(py_38_env) > pip install sklearn
(py_38_env) > pip install seaborn
(py_38_env) > pip list

# install jupyter notebook
(py_38_env) > pip install jupyter

# install jupyter notebook nbextensions and manager
(py_38_env) > pip install jupyter_contrib_nbextensions
(py_38_env) > jupyter contrib nbextension install --user  # install javascript and css files
(py_38_env) > jupyter nbextension enable codefolding/main
(py_38_env) > jupyter nbextension enable toc2/main

# to open the jupyter notebook next time
source ~/py_38_env/bin/activate  # switch to the virtual environment
(py_38_env) > jupyter notebook

# enable line soft wrap
https://stackoverflow.com/questions/36419342/how-to-wrap-code-text-in-jupyter-notebooks
```

## - R
```shell
https://cran.rstudio.com/

sudo gedit /etc/apt/sources.list
# add: deb https://cloud.r-project.org/bin/linux/ubuntu xenial/

# update, install
sudo apt-get update
sudo apt-get install r-base
sudo apt-get install r-base-dev

# Secure APT
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
```

## - RStudio
```shell
https://www.rstudio.com/products/rstudio/download/#download
```

## - Atom
```shell
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom

# open atom, search and install package "sync-settings", enter GitHub token and Gist atom_sync id to sync
```

## - Vim, Emacs
```shell
sudo apt-get install vim-gtk

vim --version
apt-cache policy vim

sudo add-apt-repository ppa:kelleyk/emacs
sudo apt update
sudo apt install emacs26
```

## - Qpdfview
```shell
sudo add-apt-repository ppa:b-eltzner/qpdfview
sudo apt-get update
sudo apt-get install qpdfview

apt-cache policy qpdfview
```

## - LaTeX
```shell
sudo apt-get install texlive-full

tex --version
pdflatex --version

# now open RStudio, open "cv.rmd", test `knit to PDF` works, dependencies and packages will be auto installed
```

## - Typora
```shell
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BA300B7755AFCFAE

sudo add-apt-repository 'deb https://typora.io/linux ./'
sudo apt-get update

sudo apt-get install typora

http://theme.typora.io/  # install Vue and Academic themes, set Vue as default
```

## - NVIDIA Graphics drivers
```shell
System settings -> software & updates -> additional drivers -> NVIDIA binary driver -> apply
# the default Nouveau display driver does not support 3D acceleration or Aero theme  
# AMD: not supported by open-source Linux OS since it's proprietary
```

## - Firefox: log in to firefox account and sync, use Lato font

## - FVD Speed Dials and tabliss need to be synced separately

## - SMPlayer
```shell
sudo add-apt-repository ppa:rvm/smplayer
sudo apt-get update
sudo apt-get install smplayer smplayer-themes smplayer-skins
```

## - Rhythmbox
```shell
sudo add-apt-repository ppa:ubuntuhandbook1/apps
sudo apt-get install rhythmbox
rhythmbox --version
rhythmbox --help

# change the default icon to /home/neo-mashiro/Documents/.icon/disc.png
cd /usr/share/applications
sudo nano rhythmbox.desktop
sudo nano rhythmbox-device.desktop
```

## - MongoDB: see online documentation

## - install tree view
```shell
sudo apt-get install tree
tree -dh > tree_view.out
```

## - VPS

## - Install PyCharm, CLion, IntelliJ IDEA using JetBrain Toolbox

## - Install mysql, sl, cmatrix, screenfetch, pdfunite, pdftk, ...

## - Append stars to symbol-linked folders, customize folder icons

## - Check pc info
```shell
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/version
cat /proc/ioports
cat /proc/interrupts
cat /proc/pci
cat /proc/swaps
fdisk -l

uname -a
head -n 1 /etc/issue
hostname
lsusb -tv
lspci -tv
lsmod
env
free -m
df -h
du -sh
du -sh*
grep MemTotal /proc/meminfo
grep MemFree /proc/meminfo
uptime

cat /proc/loadavg
mount | column -t
fdisk -l
swapon -s

ifconfig
iptables -L
route -n
netstat -lntp-
```

## - Clean up
```shell
sudo apt-get autoclean
sudo apt-get clean
sudo apt-get autoremove

# Manually clean firefox cache

sudo apt-get remove xxx          # remove xxx
sudo apt-get --purge remove xxx  # remove xxx and xxx related config files

# Remove config files of removed programs
dpkg -l |grep ^rc|awk '{print $2}' |sudo xargs dpkg -P
```

## - Windows 10: install Netease Music, Steam, Chrome, Galgame

...
