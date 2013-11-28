# On ubuntu laptop
1. Install dependencies  
```
sudo add-apt-repository -y ppa:jtaylor/ipython
sudo apt-get update
sudo apt-get install -y build-essential python-dev unzip python-numpy python-matplotlib 
sudo apt-get install -y python-pip python-scipy python-h5py ipython-notebook
```
1. Select the directory where WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
#Download WPG-package
wget http://github.com/samoylv/WPG/archive/master.zip

#Extract package
unzip master.zip

#Change the directory
cd WPG-master

# Build library. This will download and build FFTW2 and SRW
make all
```

1. Run web interface.
``` sh
cd samples
ipython notebook --pylab=inline
```
1. If web page not pop up automatically, open your browser in [[http://localhost:8888]]


# Mac OS X
1. Install dependencies. You should have XCode and [MacPorts](http://www.macports.org/install.php) installed.  
```
# For numpy and hdf5
sudo port install py27-numpy py27-h5py py27-matplotlib

# For ipython notebook:
sudo port install py27-tornado py27-zmq py27-nose py27-jinja2 py27-sphinx py27-pygments py27-readline py27-ipython py27-scipy

# For wget automatic downloading
sudo port install wget

# For security certificates on github
sudo port install curl-ca-bundle
echo CA_CERTIFICATE=/opt/local/share/curl/curl-ca-bundle.crt >> ~/.wgetrc

```
1. Select the directory were you WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
#Download WPG-package
wget http://github.com/samoylv/WPG/archive/master.zip

#Extract package
unzip master.zip

#Change the directory
cd WPG-master

# Build library. This will download and build FFTW2 and SRW
make all
```

1. Run web interface.
``` sh
cd samples
ipython notebook --pylab=inline
```
1. If web page not pop up automatically, open your browser in [[http://localhost:8888]]

# On xfel servers

1. Select the directory where WPG will be located
``` sh
cd  /diskmnt/a/<username>/<your_work_directory> or similar
```
1. Download and build the library
``` sh
#Export path to karabo environment  
export PATH=/afs/desy.de/group/exfel/software/karabo/extern/bin:$PATH

#Download WPG-package
wget http://github.com/samoylv/WPG/archive/master.zip

#Extract package
unzip master.zip

#Change the directory
cd WPG-master

# Build the library. This will download and build FFTW2 and SRW
make all
```

1. Run web interface (ON YOUR_UNIQUE_PORT_NUMBER). YOUR_UNIQUE_PORT_NUMBER should be >1024. And this is fixed number during all installation process. 
``` sh
cd samples
ipython notebook --pylab=inline --no-browser --port=YOUR_UNIQUE_PORT_NUMBER
```
1. **Please to you LOCAL terminal**. Build ssh tunnel to xfel server.
```
#If you have Linux or MacOS X on your laptop open your local terminal and type
ssh -l <you_server_user_name> -f -N <server_name, ex. exflwgs03>  -LYOUR_UNIQUE_PORT_NUMBER:localhost:YOUR_UNIQUE_PORT_NUMBER
```
On Windows you can use putty and setup ssh tunnel in the following way: [putty.pdf](https://github.com/samoylv/WPG/wiki/putty.pdf)


1. Open your local browser with the following web address: 
``` url
http://localhost:YOUR_UNIQUE_PORT_NUMBER
```

# On ubuntu workstation

1. Select the directory were you WPG will located
``` sh
cd <your_working_directory>
```
1. Download and build library
``` sh
#Download WPG-package
wget http://github.com/samoylv/WPG/archive/master.zip

#Extract package
unzip master.zip

#Change the directory
cd WPG-master

# Build library. This will download and build FFTW2 and SRW
make all
```

1. Run web interface.
``` sh
cd samples
ipython notebook --pylab=inline
```
1. If web page not pop up automatically, open your browser in [[http://localhost:8888]]

# For visualization and browsing HDF5 files.

Please download HDFVeiw tool from [[http://www.hdfgroup.org/hdf-java-html/hdfview/]]  

# If you have SRW already installed
Just copy `srwlib.py`, `uti_plot.py` and `srwlpy.so` in 'wpg' folder 

