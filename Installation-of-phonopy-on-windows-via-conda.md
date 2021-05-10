The first step is installing miniconda if you don't have conda in your system. Miniconda is downloaded at https://docs.conda.io/en/latest/miniconda.html.

After installing miniconda, open Anaconda Powershell Prompt. If you are familiar with conda, it is recommended to create conda-env such as `conda create -n phonopy` and `conda activate phonopy`.

```
> conda install -c conda-forge phonopy seekpath
```
Thermal properties such as heat capacity can be calculated at this step.

(Optional) To draw phonon band structure with matplotlib properly, latex environment is necessary. For this purpose, MiKTeX may be installed by
```
> conda install -c conda-forge miktex
```
Three additional fonts are necessary. These are installed as follows.
```
> miktex-console
```
Click "Package", search the following font names, and install them.

```
type1cm
cm-super
zhmetrics
```