# Description

When you get a reverse shell in _netcat_ could be useful to have a fully interactive shell in order to get a priv esc. 
However, upgrade a shell to a fully interactive is pretty simple and this guide shows you how you can get it.
This method requires python on the victim machine. 
### Your machine
- execute /bin/bash on your terminal just to be sure to have a clear shell
- `stty -a` ( and take rows and cols number ) 
-  `nc -lvp` [PORT]
### Victim machine
- `python -c "import pty;pyt.spawn('/bin/bash')"`
- `crtl +z `( push nc in background )
### Your machine
- `stty raw -echo` 
- `%1` ( get fg process )
### Victim machine
- `stty rows` [set your rows number]
- `stty cols` [set your cols number]
- `export TERM=screen`

Now you have a fully interactive shell !!