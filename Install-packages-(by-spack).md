## Spack

- [how to use spack](https://spack.readthedocs.io/en/latest/index.html)

```
git clone https://github.com/spack/spack.git
```
For setup of spack, write the following in ~./bashrc,
```
source ${HOME}/spack/share/spack/setup-env.sh
```

- install packages
  - fish: `$ spack install fish`
  - fd-find: `$ spack install fd`
  - the silver-searcher(ag): `$ spack install the-silver-searcher`
  - python (> ver.3.9) : `$ spack install python`

- load installed packages (write in ~/.bashrc)
```
spack load fish fd the-silver-searcher python
```

## Install python module in python installed by Spack
```
spack load python
python3 -m ensurepip --upgrade
python3 -m pip install numpy
```
You should not use "pip install numpy". The pip can be a different python module from Spack's one.
