### Ubuntu ###

* `pip install MySQL-python` gera **EnvironmentError: mysql_config not found**

    Como resolver: `apt-get install libmysqlclient-dev python-dev`
([stackoverflow](http://stackoverflow.com/questions/5178292/pip-install-mysql-python-fails-with-environmenterror-mysql-config-not-found/13697561#13697561))

* `pip install MySQL-python` gera **The required version of distribute (>=0.6.28) is not available, and can't be installed while this script is running**

    Como resolver: `pip install distribute==0.6.28`

* `pip install matplotlib` gera **erro com dependências**

    Como resolver: `apt-get install libfreetype6-dev libpng-dev` ([stackoverflow](http://stackoverflow.com/questions/8359383/error-while-installing-matplotlib)) e ainda `pip install numpy`

* `pip install matplotlib` gera **gcc: error trying to exec 'cc1plus': execvp: No such file or directory**

    Como resolver: `apt-get install g++` ([ubuntuforums](http://ubuntuforums.org/showthread.php?t=345201))


### Arch Linux ###