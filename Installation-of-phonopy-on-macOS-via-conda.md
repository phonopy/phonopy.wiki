The first step is installing miniconda if you don't have conda in your system. Miniconda is downloaded at https://docs.conda.io/en/latest/miniconda.html.

After installing miniconda, open terminal. If you are familiar with conda, it is recommended to create conda-env such as `conda create -n phonopy` and `conda activate phonopy`.

```
% conda install -c conda-forge phonopy seekpath
```
Thermal properties such as heat capacity can be calculated at this step.

(Optional) To draw phonon band structure with matplotlib properly, latex environment is necessary. 
For this, installation of MacTeX is recommended. The detail is found at http://www.tug.org/mactex/.