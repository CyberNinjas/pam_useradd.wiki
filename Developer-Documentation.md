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