# About 

This is an interactive framework for wave front propagation part of [SRW library](https://github.com/ochubar/SRW).

# Getting Started

Go to the folder with examples, samples/srw_python. The folder wavefront (this project) should be a sub-folder here or explicitly specified in PYTHON_PATH. 

If the wavefront structure was created using srw_python library.

```python
#...
wfr = SRWLWfr()
#...
do_smth()
#...

```

then one can do the following:

* first, include the library

```python
import wpg
```

* Create an object and save it as hdf5 file, in accordance with corresponding glossary @@link (that can be done directly in a SRWLIB example @@link)

```python
wf=wpg.Wavefront(srw_wfr)
wf.store_hdf5('my_wave.h5')
```

* Or load if from hdf5 file

```python
wf=wpgt.Wavefront()
wf.load_hdf5('my_wave.h5')
```

* Look at glossary

```python
wpg.print_glosary()
```

* Get access to wavefront fields through attributes:

```python
print wf.params.Mesh.xMin
wf.params.xCentre=0.57
```

* Get wavefront components as numpy.ndarray


```python
print wf.data.arrEhorr
```

* Get wavefront in the swr_py format

```python
srw_wf=wf._srw_wf
```

* Get the intensity, real and imagery part of 3D wavefront (a slice)

polarization: 'total' (default),'vertical', 'horizontal'

If parameter  **slice** is not specified, the functions return  the whole wavefront (default).

```python
import pylab
# ...
x=wf.get_intensity(slice=0,polarization='total') #intensity
x=wf.get_phase(slice=0,polarization='total') #phase
x=wf.get_real_part(slice=0,polarization='total') #real_part
x=wf.get_imag_part(slice=0,polarization='total') #imag_part

# draw image with corresponding wavefront size (check if x and y axis are not switched)
pylab.figure()
pylab.imshow(x, extent=wf.get_limits())
pylab.colorbar()
pylab.imshow()

# or save the figure
pylab.savefig('x.png')
```

# Beamline print
```python
from wpg.useful_code.wfrutils import print_beamline
```

# An example 

## SRWLIB Example 4

1. Run SRWLIB_Example04_mod.py. This example is identical to O.Chubar example, but before and after propagationg the wavefront is saved in hdf5 files.
2. Look at the  ex_4_short.py. This script loads the hdf5 file from Example 4 as a wavefront, propagates the wavefront and save the result.

#Conversion from PHASE to SRW_PY format

From samples/srw_python/wavefront/convertors directory, run

```
python convert_from_phase.py -i Input_file_name -o output_file_name
```


# The comments and suggestions on the shell functionality, possible extensions, etc., are very appreciated.