Se você quiser usar o Eclipse pra desenvolver o Radar Parlamentar (assim como o qualquer projeto Python com ou sem Django) vai aí umas dicas:

* Site do projeto: http://pydev.org/
* Para o projeto radar Parlamentar o valor da variável DJANGO SETTINGS MODULE é radar_parlamentar.settings
* Para que tudo funcione é preciso acrescentar a pasta raiz do projeto django (a que contem o manage.py) ao PYTHONPATH
* Quando você executar qualquer coisa diretamente pelo Eclipse, o diretório de execução vai ser o seu $HOME, o que vai ferrar todos os caminhos relativos para recursos (ex: XMLs com dados a serem importados). Por isso, temos que saber [lidar adequadamente com caminhos para recursos](wiki/lidando-com-recursos).