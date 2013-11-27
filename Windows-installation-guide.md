# How to install WGP on MS Windows.

1. You should have installed python2.7 with modules numpy, matplotlib, h5py and ipython. If these modules have not been installed yet, you can download a free python bundle with preinstalled packages [here](http://continuum.io/downloads) 

1. Download [WPG package](https://github.com/samoylv/WPG/archive/master.zip) and unpack it.

1. Download [SRW library](https://github.com/ochubar/SRW/archive/master.zip) and unpack it in any folder.

1. Copy the following files from the SRW folder to WPG folder:	
	* SRW-master/env/work/srw_python/uti_plot.py to WGP/wpg
	* SRW-master/env/work/srw_python/srwlib.py to WGP/wpg
	* SRW-master/env/work/srw_python/lib/srwlpy2_x64.pyd to WGP/wpg

1. Rename srwlpy2_x64.pyd to srwlpy.pyd

1. Run ```ipython notebook --pylab=inline``` in ```WGP/samples```