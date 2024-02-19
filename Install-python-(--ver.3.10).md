- Prepare spack (see [here](https://github.com/mfukudaQED/sham/wiki/Install-packages-%28by-spack%29))

- Install python
  - confirm versions: `$ spack info python`
  - Install python by spack `$ spack install python@3.11.7`
  - `spack load python`

- Install pip
  - `python3 -m ensurepip --default-pip`
  - `pip install --upgrade pip`

- Install python modules
  - `python3 -m pip install --user --upgrade [module_name]`