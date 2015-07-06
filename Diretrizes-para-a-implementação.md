## Diretrizes gerais para a implementação para a versão 3.1

Reproduzir exatamente (ou o mais próximo possível) a funcionalidade existente. As melhorias serão feitas nas versões a partir da 3.2

Usar:
* Bootstrap para templates (ter sempre dispositivos móveis e acessibilidade em mente)
* [Django Vanilla Views](http://django-vanilla-views.org) para views (e function based views para os casos mais simples)
* Urls semânticas
* [django-crispy-forms](http://django-crispy-forms.readthedocs.org/en/latest/) para forms com diagramação com bootstap

A defir:
* O que usar para API Rest. O colab usou [django-tastypie](https://django-tastypie.readthedocs.org/en/latest/)
* O que usar para fazer forms de busca mais facilmente. Testar [django-filter](http://django-filter.readthedocs.org/en/latest/index.html)