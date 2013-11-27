# How to install WGP on MS Windows.

1. You should have installed python2.7 with modules numpy, matplotlib, h5py and ipython. If havn't this modules you can download [free python bundle with preinstalled packages](http://continuum.io/downloads) 

1. Download [WPG package](https://github.com/samoylv/WPG/archive/master.zip) and unpack it.

1. Download [SRW library](https://github.com/ochubar/SRW/archive/master.zip) and unpack it in any folder.

1. Copy some files from SRW folder to WPG folder:	
	* SRW-master/env/work/srw_python/uti_plot.py to WGP/wpg
	* SRW-master/env/work/srw_python/srwlib.py to WGP/wpg
	* SRW-master/env/work/srw_python/lib/srwlpy2_x64.pyd to WGP/wpg and rename it to srwlpy.pyd

1. Run ```ipython notebook --pylab=inline``` in ```WGP/samples```