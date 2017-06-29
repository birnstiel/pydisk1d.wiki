# Quick intro

Import python module (needs to be in the python path and needs the widget module).

```
#!python
from pydisk1D import *
```

Read from folder or HDF5 file (if exists, `data_somename.hdf5` is read, otherwise folder `data_somename/` is used):

```
#!python
d = pydisk1D('data_somename')
```

Save data to compressed HDF5 file:

```
#!python
d.save_diskev()
```

Variables can be accessed as attributes, e.g. plotting the temperature

```
#!python
loglog(d.x/AU,d.T[0])
```

Also some calls to the widget are available, such as

```
#!python
d.plot_sigma_d_widget()
d.plot_sigma_g_widget()
d.plot_d2g_widget()
```