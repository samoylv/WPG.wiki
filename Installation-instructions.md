# On server

0. Select were you want to work

1. Init karabo
```sh
export PATH=/afs/desy.de/group/exfel/software/karabo/extern/bin:$PATH
```

2. Download WPG-package
```sh
wget http://github.com/samoylv/WPG/archive/develop.zip
```

3. Extract package
```sh
unzip develop.zip
```

4. Change the directory
```sh
cd WPG-develop
```

5. Build library. This will download and build FFTW2 and SRW
```sh
cd WPG-develop
```

6. Run web interface (ON YOUR UNIQUE PORT). YOUR_UNIQE_PROT should be >1024

```sh
cd samples
ipython notebook --pylab=inline --no-browser --ip='*' --port=YOUR_UNIQE_PROT
```

7. Open your local browser in

```
http://exflwgs03:YOUR_UNIQE_PROT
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