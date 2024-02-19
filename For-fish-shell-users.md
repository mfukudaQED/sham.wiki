- [Installation of fish shell by spack](https://github.com/mfukudaQED/sham/wiki/install-packages-%28by-spack%29)

- activate fish shell
```
$ fish
```

- Install fisher (type the following in the fish shell)
```
curl -sL https://git.io/fisher | source && fisher install jorgebucaran/fisher
```

- Package installations of fish
  - z: `$ fisher install jethrokuan/z`
  - bd: `$ fisher install 0rax/fish-bd`
  - bass: `$ fisher install edc/bass`
  - peco: `$ fisher install oh-my-fish/plugin-peco`
  - fzf: `$ jethrokuan/fzf`

- spack setting in fish shell
```
source /home/fukuda/program/spack/share/spack/setup-env.fish
spack load fish fd the-silver-searcher python     
```