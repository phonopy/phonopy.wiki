Miniconda can be downloaded at https://docs.conda.io/en/latest/miniconda.html.

After installing miniconda, open Anaconda Powershell Prompt. If you are familiar with conda, maybe the following steps are performed under an conda-env made by `conda create`.

```
> conda install -c conda-forge phonopy seekpath
```
To draw phonon band structure, latex environment is necessary. For this, MiKTeX is installed by
```
> conda install -c conda-forge miktex
```
Three fonts that are not installed with MiKTeX are necessary for phonopy, which are
```
type1cm
cm-super
zhmetrics
```
These are installed using miktex-console that is opened by
```
> miktex-console
```
In the miktex-cosole, go to Packages, and search these fonts and install them.