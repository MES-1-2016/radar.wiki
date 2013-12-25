### Configuração do banco de dados
Após a instalação do projeto, é necessário configurar o banco de dados MySQL. Para um ambiente de desenvolvimento de usuário `root` e senha `root`, crie um banco chamado `radar`:

`$ mysql -u"root" -p"root" -e "create database radar";`

Também é preciso criar um arquivo de `settings`, que será utilizado pelo Django. Use como modelo o próprio arquivo de template:

`$ cp settings/development.py.template settings/development.py`

Lembre-se de trocar as variaveis `'NAME'`, `'USER'` e `'PASSWORD'` para aqueles previamente configurados (`root`, `root` e `radar`):

`$ sed -i 's/coloque_a_senha_aqui/root/g' settings/development.py`

### Rodando o projeto localmente
Uma vez configurado o banco de dados, basta fazer:

`$ python manage.py shell`
