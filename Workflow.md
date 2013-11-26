## About 

This is an interactive framework for wave front propagation part of [SRW library](https://github.com/ochubar/SRW).

## Getting Started

Go to the folder with examples, samples/srw_python. The folder to wpg (this project) should be  specified in PYTHON_PATH. 

If the wavefront structure was created using srw_python library.

```python
#...
wfr = SRWLWfr()
#...
do_smth()
#...

```

then one can do the following:

### Include the library

```python
import wpg
```

### Create an object and save it as hdf5 file 
in accordance with corresponding glossary @@link (that can be done directly in a SRWLIB example @@link)

```python
wf=wpg.Wavefront(srw_wfr)
wf.store_hdf5('my_wave.h5')
```

### Or load it from hdf5 file

```python
wf=wpgt.Wavefront()
wf.load_hdf5('my_wave.h5')
```

### Look at glossary

```python
wpg.print_glosary()
```

### Get access to wavefront fields through attributes:

```python
print wf.params.Mesh.xMin
wf.params.xCentre=0.57
```

### Get wavefront components as numpy.ndarray


```python
print wf.data.arrEhorr
```

### Get wavefront in the swr_py format

```python
srw_wf=wf._srw_wf
```

### Get the intensity, real and imagery part of 3D wavefront (a slice)

polarization: 'total' (default),'vertical', 'horizontal'

If parameter  **slice** is not specified, the functions return  the whole wavefront (default).

```python
import pylab
# ...
x=wf.get_intensity(slice=0,polarization='vertical') #intensity
x=wf.get_phase(slice=0,polarization='vertical') #phase
x=wf.get_real_part(slice=0,polarization='vertical') #real_part
x=wf.get_imag_part(slice=0,polarization='vertical') #imag_part

# draw image with corresponding wavefront size (check if x and y axis are not switched)
pylab.figure()
pylab.imshow(x, extent=wf.get_limits())
pylab.colorbar()
pylab.imshow()

### or save the figure
pylab.savefig('x.png')
```

### Beamline print
```python
from wpg.useful_code.wfrutils import print_beamline
```

### The comments and suggestions on the shell functionality, possible extensions, etc., are very appreciated.