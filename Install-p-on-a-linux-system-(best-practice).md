# Download p binary

First goto you bin folder (and eventually create it if it does not exist):

```
mkdir ~/bin
cd ~/bin
```

and download the p binary from github:

```
wget https://github.com/binbash23/p/raw/master/dist/linux/p
```
Make sure that the ~/bin folder is in the PATH environment. If not, put this line in your .bashrc file:
```
export PATH=$PATH:~/bin
```
Now create a folder where the password database should be saved:
```
mkdir ~/p
```
For easy use also put this line into the .bashrc file. This ensures that no matter in which directory you are, p will use the p.db file in your ~/p folder:
```
export P_DATABASE="/home/<your username>/p/p.db"
```
That is all. You can start a new shell or source the .bashrc like this to set all the environment variables:
```
. ~/.bashrc
```
Now you can use p from any directory. Just type p:
```
p
```
and the password manager will start using the database: **~/p/p.db**