# Install

1. Install ZSH
2. Install [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh#basic-installation) as root.
3. Move the install to /usr/share so is system-wide
```
sudo su
cd ~
mv ~/.oh-my-zsh /usr/share/oh-my-zsh
```

4. Move into the dir and copy the zshrc template to zshrc (which will be the default for users)
```
cd /usr/share/oh-my-zsh/
cp templates/zshrc.zsh-template zshrc
```

5. Nab the patch file from MarcinWieczorek's AUR Package and apply to the zshrc file with wget
```
wget https://aur.archlinux.org/cgit/aur.git/plain/0001-zshrc.patch\?h\=oh-my-zsh-git -O zshrc.patch && patch -p1 < zshrc.patch && rm zshrc.patch
```
or with curl
```
curl https://aur.archlinux.org/cgit/aur.git/plain/0001-zshrc.patch\?h\=oh-my-zsh-git > zshrc.patch && patch -p1 < zshrc.patch && rm zshrc.patch
```
6. You can change default configuration (eg. theme) in `/usr/share/oh-my-zsh/zshrc` file.

# Configure

* For any pre-existing users with oh-my-zsh override existing configuration:
```
mv ~/.zshrc  ~/.zshrc.org
cp /usr/share/oh-my-zsh/zshrc ~/.zshrc
```
or extend shared:
```
mv ~/.zshrc  ~/.zshrc.org
echo "source /usr/share/oh-my-zsh/zshrc" > ~/.zshrc
```
* Auto Updates are disabled since new users do not have permissions to update the `/usr/share/oh-my-zsh` files. To update oh-my-zsh just pull it from git with `cd /usr/share/oh-my-zsh/ && sudo git pull`
* The oh-my-zsh cache will be handled per-user within each user dir under `~/.oh-my-zsh-cache/` (automatically created)



Source: https://stackoverflow.com/a/42193058/2910183
