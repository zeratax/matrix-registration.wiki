## location
Due to the multitude of different python installs on different setups there are multiple locations where a configuration file is expected

the directories where to look for are determined by:
  - the parent directory of the location of the installation
  - `~/.config/matrix-registration/config.yaml`
```
>>> import site
>>> import sys
>>> sys.prefix + '/config/'
>>> site.USER_BASE + '/config/'
```
in this order

### virtualenv
after executing 
```
virtualenv -p /usr/bin/python3.7 .
source bin/activate
python -m matrix-registration
``` 
you should end up with the following file structure:
```
tree -L 1 
.
├── bin
├── config
├── db.sqlite3
├── include
├── lib
└── m_reg.log
```
with the `config.yaml` in `config/`

### user 