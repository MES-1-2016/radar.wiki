#### Esta página servirá como agregador de problemas e dificuldades com a API da Câmara dos Deputados

### Possíveis Problemas

**1. Endpoints confusos:**

Os endpoints estão confusos tanto nos nomes quanto nos sub-items. Ex: 

* ObterDeputados, ListarProposicoes (os dois fazem a mesma acão, mas com verbos diferentes)
* Dentro de Orgaos temos: ObterEmendasSubstitutivoRedacaoFinal. Esta é apenas um exemplo, mas acredito que deveria estar em "Proposicoes".

É uma boa prática utilizar-se do modelo REST[1]. Ela usa 4 métodos para representar as ações:
GET, POST, PUT and DELETE. Então neste caso, o usuario pode fazer GET em um endpoint de lista, ou endpoint específico:

    # Retornaria a lista de deputados;
    GET http://api.example.com/v1/deputados/
   
    # Retornaria os detalhes do deputado 1.
    GET http://api.example.com/v1/deputados/1/ 

Outro exemplo é ObterProposicaoPorID que poderia ser:

    GET http://api.example.com/v1/proposicoes/23232/

### Sugestões