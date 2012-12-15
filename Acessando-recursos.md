**Recursos:** arquivos de dados a serem acessados ou escritos pelos scripts em nosso projeto Django. 

* Nunca utilize caminhos absolutos diretamente!

* Mas também não use caminhos relativos assumindo um determinado diretório como diretório de execução (no qual é executado o comando "python").

* Use `MODULE_DIR = os.path.abspath(os.path.dirname(__file__))` para acessar o diretório onde está o módulo em execução.

* Caso o recurso não esteja na pasta do módulo, um exemplo: `DATA_DIR = os.path.join(MODULE_DIR, 'dados')`. Este é um exemplo a ser seguido na app "importadores", por exemplo.  
