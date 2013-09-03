### Ubuntu ###

* `pip install MySQL-python` gera **EnvironmentError: mysql_config not found**

    Como resolver: `apt-get install libmysqlclient-dev python-dev`
([stackoverflow](http://stackoverflow.com/questions/5178292/pip-install-mysql-python-fails-with-environmenterror-mysql-config-not-found/13697561#13697561))

* `pip install matplotlib` gera **erro com dependências**

    Como resolver: `apt-get install libfreetype6-dev libpng-dev` ([stackoverflow](http://stackoverflow.com/questions/8359383/error-while-installing-matplotlib))

* `python manage.py runserver` gera **_mysql_exceptions.OperationalError: (2002, "Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)")**

    Como resolver: instalar MySQL Server: `apt-get install mysql-server`

### Arch Linux ###