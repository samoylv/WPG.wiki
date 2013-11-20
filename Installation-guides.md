# On exflwgs0x servers

1. Select the direcotry were you WPG will located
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

1. Select the direcotry were you WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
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
ipython notebook --pylab=inline --no-browser
```
1. Open your local browser in
``` url
http://127.0.0.1:8888
```

# On ubuntu laptop
1. Install dependencies  
```
sudo add-apt-repository -y ppa:jtaylor/ipython
sudo apt-get update
sudo apt-get install -y build-essential python-dev unzip python-numpy python-matplotlib python-pip python-h5py ipython-notebook
```
1. Select the direcotry were you WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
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
ipython notebook --pylab=inline --no-browser
```
1. Open your local browser in
``` url
http://127.0.0.1:8888
```

# MacOS
1. Install dependencies. You should have XCode installed.  
```
# For numpy and hdf5
sudo port install py27-numpy py27-h5py py27-matplotlib

# For ipython notebook:
sudo port install py27-tornado py27-zmq py27-nose py27-jinja2 py27-sphinx py27-pygments py27-readline py27-ipython 

# For wget automatic downloading
sudo port install wget

# For security certificats on github
sudo port install curl-ca-bundle
echo CA_CERTIFICATE=/opt/local/share/curl/curl-ca-bundle.crt >> ~/.wgetrc

```
1. Select the direcotry were you WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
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
ipython notebook --pylab=inline --no-browser
```
1. Open your local browser in
``` url
http://127.0.0.1:8888
```
# For visualisation and browsing HDF5 files.

Please download HDFVeiw tool from [[http://www.hdfgroup.org/hdf-java-html/hdfview/]]  

# If you have SRW
Just copy `srwlib.py`, `uti_plot.py` and `srwlpy.so` in 'wpg' folder 