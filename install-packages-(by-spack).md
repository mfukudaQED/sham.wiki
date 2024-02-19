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
  - python (> ver.3.7) : `$ spack install python`

- load installed packages (write in ~/.bashrc)
```
spack load fish fd the-silver-searcher python
```

