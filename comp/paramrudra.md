---
layout: default
---

# PARAM Rudra

Add to your `~/.bashrc`

```bash
export CGSEM_DIR=$HOME/cgsem
export SPACK_ROOT=/home/apps/spack
.  $SPACK_ROOT/share/spack/setup-env.sh
```

On first login

```shell
spack reindex
spack repo update
```

Find deal.II

```shell
spack find -l dealii
-- linux-rocky9-cascadelake / %c,cxx,fortran=gcc@13.4.0 ---------
w4of4ao dealii@9.7.0  q5p4yl5 dealii@9.7.0
```

Load deal.II

```shell
spack load /w4of4ao
```

You can add the above line to your `~/.bashrc` file.

## To ssh into HPC

Add this to your `~/.ssh/config` file

```shell
Host rudra
  HostName paramrudra.cdacb.in
  Port 4422
  User praveenc.tifrbng
  ForwardX11 yes
  ForwardX11Trusted yes
```

## To pull your own projects through git

Create ssh key

```shell
ssh-keygen -t ed25519
```

Add the key from `~/.ssh/id_ed25519.pub` to your remote git repository.

Add this to your `.ssh/config`

```text
Host *
   IdentityFile ~/.ssh/cluster
   StrictHostKeyChecking=no

Host github.com
   HostName ssh.github.com
   Port 443
   StrictHostKeyChecking=yes
```

## Resources

* CFP portal: <https://cfpparamrudra.com>
* FAQ: <https://docs.paramrudra.cdacb.in/faq.html>
* PARAM Rudra 20PF HPC System Access URL: <https://ood.paramrudra.cdacb.in>
* PARAM Rudra Documentation: <https://docs.paramrudra.cdacb.in>
