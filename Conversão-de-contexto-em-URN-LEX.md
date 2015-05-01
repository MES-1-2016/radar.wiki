A [*URN LEX*](https://en.wikipedia.org/wiki/Lex_(URN)) é o padrão adotado pelo [LexML-Brasil](https://pt.wikipedia.org/wiki/LexML_Brasil) e outras autoridades pelo mundo, para identificar univocamente e de forma transparente documentos legislativos e jurídicos. Quanto à *URN LEX* ser um nome transparente, ver o [mini-tutorial](http://projeto.lexml.gov.br/documentacao/destaques-lexml#nomes-persistentes).

Apesar de existirem [glossários razoáveis](http://www.febrac.org.br/novafebrac/index.php?option=com_content&view=article&id=740), a melhor fonte para obter os descritores que precisamos aqui no Radar, está no Git do LexML. Conforme lembrado [neste resumo](https://github.com/lexml/lexml-coleta-validador/blob/master/doc/validacoes.txt) a URN LEX deve estar toda em letras minúsculas (sem acentos e com pontos no lugar de espaços) e deve iniciar com 
`urn:lex:<localidade>:<autoridade>:<tipo-documento>`
podendo ser seguida por `:<descritor>`.

Justamente o mapeamento das siglas para `<autoridade>` e `<tipo-documento>` já foi realizado por eles, e está bem estruturado em XML (ex.  nos [dados abertos do Senado](http://dadosabertos.senado.gov.br/dataset/vocabul-rios-controlados-da-urn-lex)), sendo o melhor já pegar tudo junto num XML só, que é o [lexcomp/configuracao.xml](https://github.com/lexml/lexcomp/blob/master/qc-presentation/web/xml/configuracao.xml).

...