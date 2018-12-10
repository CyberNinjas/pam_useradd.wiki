## Compiling

1) Fetch source code:

```terminal
git clone https://github.com/linux-pam/linux-pam.git ~/linux-pam

git clone https://github.com/CyberNinjas/pam_useradd.git ~/pam_useradd

cd ~/pam_useradd

git checkout feature-complete-rewrite

cd ~/linux-pam/modules

ln -svf ~/pam_useradd .
```

2) Configure:

- Add `modules/pam_useradd/Makefile`, to `AC_CONFIG_FILES` in `configure.ac`

- Add `pam_useradd`, to `SUBDIRS` in `modules/Makefile.am`

```terminal
./autogen.sh
./configure --disable-regenerate-docu --disable-nls # disable XML documentation or international language support
```

3) Compile:

```terminal
make
```