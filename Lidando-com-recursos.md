**Problema motivador:** quando eu executo algum código Python pelo PyDev o diretório de execução é o $HOME, e não a pasta do manage.py. Por causa disso, várias coisas vão deixar de funcionar, já que durante o desenvolvimento do Radar o caminho para os recursos foram feitos como caminhos relativos considerando que a execução se dava na pasta do manage.py. No entanto, claro, simplesmente usar caminhos absolutos não é uma opção. Segundo pesquisas do Eduardo, há uma maneira mais apropriada para lidar com isso.

* Jeito certo de colocar o caminho absoluto: https://groups.google.com/forum/?fromgroups=#!topic/django-developers/h6fzAzeUplI

* `PROJECT_DIR = os.path.abspath(os.path.dirname(__file__))` mostra o caminho absoluto para o diretório onde está o arquivo settings.py. Aí baseado nele daria para colocar os outros diretórios `MEDIA_ROOT = os.path.join(PROJECT_DIR, 'media')` 

* Aqui tem um trecho que simplifica: http://djangosnippets.org/snippets/445/