# SAPL: Sistema de Apoio ao Processo Legislativo

Esta página reúne informações úteis ao desenvolvimento atual do SAPL.

Para maiores informações sobre a versão corrente do sistema (2.5) visite a [página do projeto na wiki do Interelgis](https://colab.interlegis.leg.br/wiki/ProjetoSapl)

## Diretrizes gerais para a implementação da versão 3.1

Reproduzir exatamente (ou o mais próximo possível) a funcionalidade existente. As melhorias serão feitas nas versões a partir da 3.2

### Instalação do Ambiente de Desenvolvimento

Instalar as seguintes dependências de sistema (no Ubuntu):

    sudo apt-get install python3-dev libpq-dev graphviz graphviz-dev \
      postgresql postgresql-contrib pgadmin3 python-psycopg2


* Criar um virtualenv usando python 3 para o projeto e ativá-lo. Se vc usa o
  [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/install.html#basic-installation):

        mkvirtualenv -p /usr/bin/python3 sapl
* Instalar as dependências python com:

        pip install -r requirements/dev-requirements.txt

* Configurar o [PostgreSQL](https://help.ubuntu.com/community/PostgreSQL)
* Crie um role "sapl" com:
  - senha "sapl",
  - o privilégio "can create databases",
  - uma data de expiração distante (ou infinita, usando p.ex. `ALTER ROLE sapl VALID UNTIL 'infinity';`
* Crie um banco "sapl" com owner "sapl".
* Restaure o dump do banco de desenvolvimento.

* Na primeira vez que rodar os testes use `py.test --create-db`. Depois disso pode usar simplesmente `py.test`.

### Boas práticas

* Mensagens de commit no padrão 50/72 colunas começando com um verbo no infinitivo. Vide:
  - http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
  - http://stackoverflow.com/questions/2290016/git-commit-messages-50-72-formatting
* Todo código no padrão PEP8
  * Apenas relaxamos E501 (linhas sem limite de tamanho) nos arquivos models.py, por enquanto.
* Antes de `git push`:
  * Rodar principalmente `git pull --rebase`. Em alguns casos apenas usar merge (lembre que `git pull` => merge).
* (...Usar um ramo novo para cada feature significativo? ...Talvez)
* Antes de `git commit`, sempre:
  - Rodar `./manage.py check`
  - Rodar testes com `py.test` (**Importante**: É necessário que o usuário `sapl` tenha a permissão `create database` no postgres)

### Testes
* Escreva testes para toda a funcionalidade que implementar.
* Mantenha a cobertura de testes próxima de 100%.
* Para executar todos os testes, raiz do repositório, com o virtualenv ativado, usar o comando `py.test`.
* Para executar os testes com cobertura usar o comando:

  `py.test --cov . --cov-report term --cov-report html && firefox htmlcov/index.html`

### Componentes

* Bootstrap para templates (ter sempre dispositivos móveis e acessibilidade em mente)
* [Django Vanilla Views](http://django-vanilla-views.org) para views (e function based views para os casos mais simples)
* Urls semânticas
* [django-crispy-forms](http://django-crispy-forms.readthedocs.org/en/latest/) para forms com diagramação com Bootstrap

### A definir

* O que usar para API Rest. Provavelmente usaremnos o [django-rest-framework](http://www.django-rest-framework.org/). O Colab usou [django-tastypie](https://django-tastypie.readthedocs.org/en/latest/)
* O que usar para fazer forms de busca mais facilmente. Testar [django-filter](http://django-filter.readthedocs.org/en/latest/index.html)

### Idioma
* Inglês (Avaliar se isso funcionará bem para a comunidade)
   - Commits, comentários, identificadores (nomes de variáveis, classes, funções, etc) em inglês