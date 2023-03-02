Steps how I installed Linuxcnc 2.9 + QtPyVCP + ProbeBasic GUI following various guides
***
**This install is intended for mesa card if you use Ethernet mesa card to run linuxcnc**
### Linuxcnc 2.9 install
After fresh Debian 11 install:

- The [5.10.0-18-rt-amd64](https://packages.debian.org/bullseye/amd64/linux-image-5.10.0-18-rt-amd64/download) linux-image has been found to work well with Mesa ethernet cards. Later kernels have latency issues with the ethernet port.
```
sudo apt install build-essential devscripts gdebi git grub-customizer
```

Download and install RT kernel

Reboot the computer and when you get to boot up select Advanced options for Debian GNU/Linux and pick the 5.10.0-18 -rt-amd64 kernel.

After you boot up go to System > Synaptic Package Manager and search for linux-image. Mark the 5.xx kernel for complete removal and apply. Next time you start the computer it will have the 5.10.0-18-rt kernel.

When booting up select Advanced options for Debian GNU/Linux and pick the rt kernel.
```
sudo apt update
sudo apt dist-upgrade
sudo apt autoremove
```
Then install the dependencies:
```
sudo apt install -y geany git debhelper dh-python libudev-dev tcl8.6-dev tk8.6-dev bwidget tclx libeditreadline-dev asciidoc dblatex docbook-xsl dvipng ghostscript graphviz groff imagemagick inkscape python3-lxml source-highlight w3c-linkchecker xsltproc texlive-extra-utils texlive-font-utils texlive-fonts-recommended texlive-lang-cyrillic texlive-lang-french texlive-lang-german texlive-lang-polish texlive-lang-spanish texlive-latex-recommended asciidoc-dblatex python3-dev python3-tk libxmu-dev libglu1-mesa-dev libgl1-mesa-dev libgtk2.0-dev libgtk-3-dev gettext intltool autoconf libboost-python-dev libmodbus-dev libusb-1.0-0-dev psmisc yapps2 libepoxy-dev python3-xlib python3-pyqt5 python3-dbus.mainloop.pyqt5 python3-pyqt5.qtopengl python3-pyqt5.qsci python3-pyqt5.qtmultimedia python3-pyqt5.qtquick qml-module-qtquick-controls gstreamer1.0-plugins-bad  libqt5multimedia5-plugins pyqt5-dev-tools python3-dev python3-setuptools python3-wheel python3-pip python3-yapps dpkg-dev python3-serial libtk-img qttools5-dev qttools5-dev-tools python3-wheel espeak espeak-data espeak-ng freeglut3 gdal-data gstreamer1.0-tools libaec0 libarmadillo10 libarpack2 libcfitsio9 libcharls2 libdap27 libdapclient6v5 libepsilon1 libespeak1 libfreexl1 libfyba0 libgdal28 libgdcm3.0 libgeos-3.9.0 libgeos-c1v5 libgeotiff5 libgif7 libglew2.1 libgtksourceview-3.0-dev libhdf4-0-alt libhdf5-103-1 libhdf5-hl-100 libimagequant0 libkmlbase1 libkmldom1 libkmlengine1 liblept5 libmariadb3 libminizip1 libnetcdf18 libodbc1 libogdi4.1 libopencv-calib3d4.5 libopencv-contrib4.5 libopencv-core4.5 libopencv-dnn4.5 libopencv-features2d4.5 libopencv-flann4.5 libopencv-highgui4.5 libopencv-imgcodecs4.5 libopencv-imgproc4.5 libopencv-ml4.5 libopencv-objdetect4.5 libopencv-photo4.5 libopencv-shape4.5 libopencv-stitching4.5 libopencv-video4.5 libopencv-videoio4.5 libportaudio2 libpq5 libproj19 libprotobuf23 libqhull8.0 librttopo1 libsocket++1 libspatialite7 libsuperlu5 libsz2 libtbb2 libtesseract4 liburiparser1 libxerces-c3.2 libxml2-dev mariadb-common mesa-utils mysql-common odbcinst odbcinst1debian2 proj-bin proj-data python3-configobj python3-espeak python3-gi-cairo python3-olefile python3-opencv python3-opengl python3-pil python3-pil.imagetk python3-pyqt5.qtsvg python3-pyqt5.qtwebkit tcl-tclreadline geotiff-bin gdal-bin glew-utils libgtksourceview-3.0-doc libhdf4-doc libhdf4-alt-dev hdf4-tools odbc-postgresql tdsodbc ogdi-bin python-configobj-doc libgle3 python-pil-doc python3-pil-dbg python3-pil.imagetk-dbg python3-sqlalchemy netcat
```
```
cd ~
mkdir -p dev/
cd dev/
git clone https://github.com/LinuxCNC/linuxcnc.git
```
```
cd linuxcnc/
git checkout 2.9
```
Run debian configure with without docs
```
debian/configure no-docs
```
Check for any build dependencies with
```
dpkg-checkbuilddeps
```
To build the Debian packages:
```
dpkg-buildpackage -b -uc
```
All the Debian packages will now be in this directory (~/dev/linuxcnc). To install the packages:
```
cd ..
sudo dpkg -i linuxcnc-uspace_2.9.0~pre0_amd64.deb
```

### Installation of QtPyVCP
These packages should be installed prior to attempting to install QtPyVCP.
```
sudo apt install python3-pyqt5 python3-dbus.mainloop.pyqt5 python3-pyqt5.qtopengl python3-pyqt5.qsci python3-pyqt5.qtmultimedia python3-pyqt5.qtquick ml-module-qtquick-controls gstreamer1.0-plugins-bad libqt5multimedia5-plugins pyqt5-dev-tools python3-dev python3-setuptools python3-wheel python3-pip ython3-six python3-docopt python3-qtpy python3-pyudev python3-psutil python3-markupsafe python3-opengl python3-vtk9 python3-pyqtgraph python3-simpleeval python3-jinja2 python3-deepdiff python3-sqlalchemy python3-distro
```
```
cd ~/dev
git clone https://github.com/kcjengr/qtpyvcp
cd qtpyvcp
python3 -m pip install --editable .
cp scripts/.xsessionrc ~/
```
**Log out and log back in again.** This is necessary to ensure .local/bin is now part of your execution search path.

Testing the Install
Confirm that QtPyVCP installed correctly and is available by running:
```
qtpyvcp -h
qtpyvcp -i
```

**Upgrade QtPyVCP**

As improvements are made to QtPyVCP you can upgrade the pip install with

`python3 -m pip install --upgrade qtpyvcp`

### Installation of ProbeBasic GUI
```
cd ~/dev
git clone https://github.com/kcjengr/probe_basic.git
git clone https://github.com/kcjengr/qtpyvcp.conversational-gcode.git
```
```
cd ~/dev/probe_basic
git checkout origin/python3
qcompile .
python3 -m pip install --no-deps -e .
cp -r ~/dev/probe_basic/config/probe_basic/ ~/linuxcnc/configs/
```
```
cd ~/dev/qtpyvcp.conversational-gcode
git checkout origin/python3
python3 -m pip install -e .
```
### Installation of MesaFlash
```
cd dev/
git clone https://github.com/LinuxCNC/mesaflash.git
```
Install required libraries:
```
sudo apt install libpci-dev libmd-dev pkg-config
```
```
cd mesaflash
sudo make install
```
That should be all to launch Linuxcnc 2.9 with ProbeBasic GUI