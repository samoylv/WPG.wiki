# On server

1. Select were you want to work
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
#Init karabo
export PATH=/afs/desy.de/group/exfel/software/karabo/extern/bin:$PATH

#Download WPG-package
wget http://github.com/samoylv/WPG/archive/develop.zip

#Extract package
unzip develop.zip

#Change the directory
cd WPG-develop

# Build library. This will download and build FFTW2 and SRW
make all
```

1. Run web interface (ON YOUR_UNIQUE_PORT_NUMBER). YOUR_UNIQUE_PORT_NUMBER should be >1024
``` sh
cd samples
ipython notebook --pylab=inline --no-browser --ip='*' --port=YOUR_UNIQUE_PORT_NUMBER
```
1. Open your local browser in
``` url
http://exflwgs03:YOUR_UNIQUE_PORT_NUMBER
```

# On ubuntu workstation

1. Download 
2. unzip
3. cd in directory
4. Make all
5. cd samples
6. ipython notebook --pylab=inline

# On ubuntu laptop
1.

```
sudo apt-get update
sudo apt-get install -y build-essential python-dev unzip python-numpy python-matplotlib python-pip python-h5py
sudo pip install pyzmq jinja2 tornado ipython
```

2. Download 
3. unzip
4. cd in directorycd
5. Make all
6. cd samples
7. ipython notebook --pylab=inline

# if you have SRW
Just copy srwlib.py, uti_plot.py and srwlpy.so in 'wpg' folder 