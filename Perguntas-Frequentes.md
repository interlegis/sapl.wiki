## FAQ - Respostas a Perguntas Frequentes


#### 0. Como consigo o código fonte do SAPL?

Você está no site que disponibiliza o código fonte, isto é, basta pegar o código fonte daqui mesmo.

Basta clonar o repositório na página principal, https://github.com/interlegis/sapl clicando em 'Clone or download' e escolha a opção 'Download ZIP' ou [clique aqui para fazer Download](https://github.com/interlegis/sapl/archive/master.zip).

Faça um clone git utilizando o comando:
```
git clone https://github.com/interlegis/sapl.git --branch master
```

#### 1. Seria possível ter uma plataforma teste do SAPL 3.1 para que eu possa testá-lo antes de migrar para essa versão? Como devo proceder? 

O sistema está disponível para download (código fonte) aqui: https://www.github.com/interlegis/sapl

Siga as instruções deste [README](https://github.com/interlegis/sapl/blob/master/README.rst), disponível na pasta principal, para instalação e configuração.


#### 2. A plataforma teste do SAPL 3.1 pode ser alimentada para testes?

Sim. Encorajamos que os usuários testem com dados importados do SAPL 2.5, seguindo as instruções disponíveis em https://www.github.com/interlegis/sapl/blob/master/docs/importacao_25_31.rst 

#### 3. Como posso visualizar a versão de votação eletrônica no SAPL demo?

TBD

#### 4. Como faço pra logar no ambiente de desenvolvimento do SAPL 3.1?

Acesse a página https://www.github.com/interlegis/sapl/blob/master/docs/instalacao31.rst e as instruções, assim como as senhas, estão na seção entitulada _"Instruções para criação do super usuário e de usuários de testes"_.

#### 5. Mas como faço para criar um usuário para testes e contribuir com o BETA?

TBD

#### 6. Qual é a previsão para o SAPL 3.1 estar disponível com hospedagem no Interlegis?

O SAPL 3.1 já está disponível para novas hospedagens!

#### 7. A funcionalidade _____ do SAPL 3.0 não se encontra na versão 3.1...

O SAPL 3.1 é uma reescrita *completa* do SAPL 2.5 + painel eletrônico. Isso foi uma decisão de projeto desde o início, pois a intenção é migrar os SAPL 2.5 para 3.1. Esperamos migrar as funcionalidades do 3.0 para o 3.1, mas nossa prioridade é estabilizar o SAPL 3.1 antes.

#### 8. A funcionalidade ____ do SAPL 2.5 não se encontra na versão 3.1...

Nesse caso, acesse [ISSUES](https://github.com/interlegis/sapl/issues) e procure um ticket que descreva esse problema e nos informe da urgência de consertar/adicionar esse requisito.  Caso não haja um ticket referente ao problema, por favor, [abra um ticket](https://github.com/interlegis/sapl/issues/new) com título e descrição da forma mais completa e clara possível para que possamos trabalhar nisso ([Veja esse exemplo de ticket](https://github.com/interlegis/sapl/issues/1345)).

#### 9. Qual o procedimento para migrar o banco de dados do SAPL 2.5 para o SAPL 3.1?

Abra um pedido de migração em https://suporte.interlegis.leg.br e migraremos seu sapl 2.5 para a nova versão. 

#### 10. Identifiquei um erro e/ou gostaria que a funcionalidade ___ fosse implementada no SAPL 3.1. Como proceder?

Vc pode abrir uma issue em [ISSUES](https://github.com/interlegis/sapl/issues) para as sugestões de funcionalidades e/ou bugs identificados. **Verifique se já não existe uma issue aberta para evitar issues duplicadas**. Caso não tenhamos tempo de implementar para a versão 3.1 poderemos fazê-lo em versões futuras. Ou melhor ainda, você pode contribuir um Pull Request que implementa essa funcionalidade ou consertar esse bug, além de abrir a issue!

#### 11. Quando teremos oficina de SAPL 3.1?

Oficinas de SAPL 3.1 estão previstas para o mês de Setembro de 2017.

#### 12. Por que não é possível ao parlamentar votar interativamente na modalidade 'votação secreta'?

TDB

#### 13. O SAPL 3.1 implementa assinatura digital? Quando vocês pretendem implementar esse requisito?

**Infelizmente** não dispomos desta funcionalidade. A implementação de assinatura digital é um projeto de considerável complexidade, pois envolve não somente a parte de codificação, mas também a infraestrutura implantada. Desta forma, não iremos priorizar esta tarefa tão cedo, mas definitivamente faz parte de nosso planos futuros. Só não podemos prometer uma data, visto que estamos centrados em reescrever o SAPL 2.5 em outra plataforma/banco de dados/etc. Assim, se não existe no SAPL 2.5 não iremos trabalhar nessa funcionalidade por enquanto.

#### 14. Está disponível o manual do SAPL 3.1?

Iniciamos os trabalhos no manual do SAPL 3.1 em Abril de 2017. Como se trata de uma reescrita do sistema, isso irá demandar um esforço maior, mas temos um técnico alocado exclusivamente para isso. A disponibilização do manual do SAPL 3.1 está prevista para a mesma data das oficinas de SAPL 3.1.

#### 15. Quando será disponibilizado o sistema? 

As Casas Legislativas que solicitarem *novos* sistemas a partir de julho de 2017, poderão optar pelo uso do SAPL 3.1 BETA. Para as Casas Legislativas que já possuem o SAPL 2.5 precisam aguardar que a funcionalidade de migração esteja estável para migrar seus dados e utilizar o SAPL 3.1.

#### 16. Como faço para entrar na parte administrativa do SAPL 3.1?

Acesse o link <link_pagina_inicial_SAPL>/admin do seu SAPL e entre como administrador (você vai precisar criar um super usuário para acessar como administrador).

Para criar um super usuário, acesse a página https://www.github.com/interlegis/sapl/blob/master/docs/instalacao31.rst e siga as instruções em _"Instruções para criação do super usuário e de usuários de testes"_.

#### 17. Não gera o pdf do resumo da sessão plenária (ou qualquer outro relatório), aparece erro 404.

Esse erro ocorre porque a configuração da casa legislativa não foi realizada. Acesse Tabelas Auxiliares -> Configurações Gerais -> Casa Legislativa e configure os dados da casa legislativa.


**Se você ou alguém mais quiser propor uma solução de assinatura digital dentro do SAPL e submeter o código como Pull Request teremos enorme prazer em integrá-lo ao sistema o mais rápido possível. Ajudas são sempre bem vindas!**

Muito obrigado!

