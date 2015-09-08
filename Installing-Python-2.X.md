*** [How do I install python 2.7.2 on Ubuntu?]
(http://askubuntu.com/questions/101591/how-do-i-install-python-2-7-2-on-ubuntu)

```bash
-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
cd ~/Downloads/
wget http://python.org/ftp/python/2.7.5/Python-2.7.5.tgz
tar -xvf Python-2.7.5.tgz
cd Python-2.7.5
./configure
make
sudo checkinstall
```
** [How to Install Pip on Ubuntu 14.04 LTS]
(http://www.liquidweb.com/kb/how-to-install-pip-on-ubuntu-14-04-lts/)


*** [pyenv installer]
(https://github.com/yyuu/pyenv-installer)
```bash
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
pyenv update
```