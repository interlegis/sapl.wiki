## FAQ - Respostas a Perguntas Frequentes


#### 0. Como consigo o código fonte do SAPL?

Você está no site que disponibiliza o código fonte, isto é, basta pegar o código fonte daqui mesmo.

Se vc souber como utilizar o Git basta clonar o repositório. Senão, na página principal, https://github.com/interlegis/sapl clique em clone or download, e escolha a opção download.

Faça um clone git a partir de https://github.com/interlegis/sapl.git

#### 1. Seria possivel ter uma plataforma teste do SAPL 3.1, para que eu possa testa-lo antes de migrar para essa versão? Como devo proceder? 

O sistema está disponível para download (código fonte) aqui: https://www.github.com/interlegis/sapl

Siga as instruções deste README.rst, disponível na pasta principal, para instalação e configuração.


#### 2. Esta base pode ser alimentada para testes ?

Sim. Inclusive, encorajamos que os usuários testem com dados importados do SAPL 2.5, seguindo as instruções disponíveis em https://www.github.com/interlegis/sapl/blob/master/docs/importacao_25_31.rst 

#### 3. Como posso visualizar a versão de votação eletrônica, no SAPL demo?

TBD

#### 4. Como faço pra logar no ambiente de desenvolvimento do SAPL 3.1?

Acesse a página https://www.github.com/interlegis/sapl/blob/master/docs/instacao31.rst e as instruções, assim como as senhas estão na seção entitulada _"Instruções para criação do super usuário e de usuários de testes"_.

#### 5. Mas como faço para criar um usuario para testes, e contribuir com o BETA ?

TBD

#### 6. Qual é a previsão para o 3.1 estar disponivel com hospedagem no Interlegis?

Ainda primeiro semestre de 2017, mas não temos como precisar uma data ainda.

#### 7. A funcionalidade _____ do SAPL 3.0 não se encontra na versão 3.1

O SAPL 3.1 é uma reescrita *completa* do SAPL 2.5 + painel eletrônico. Isso foi uma decisão de projeto desde o início, pois a intenção é migrar os SAPL 2.5 para 3.1. Esperamos migrar as funcionalidades do 3.0 para o 3.1, mas nossa prioridade é estabilizar o SAPL 3.1 antes.

#### 8. A funcionalidade ____ do SAPL 2.5 não se encontra na versão 3.1

Nesse caso, acesse https://github.com/interlegis/sapl/issues e procure um ticket que descreva esse problema. E nos informe da urgência de consertar/adicionar esse requisito. Caso não exista, por favor, _*abra um ticket com título e descrição da forma mais completa e clara possível*_ para que possamos trabalhar nisso.

#### 9. Qual o procedimento para migrar o banco de dados do SAPL 2.5 para o SAPL 3.1?

Tutorial disponível em https://www.github.com/interlegis/sapl/blob/master/docs/importacao_25_31.rst

#### 10. Identifiquei um erro e/ou gostaria que a funcionalidade ___ fosse implementada no SAPL 3.1, como proceder?

Vc pode abrir uma issue em https://github.com/interlegis/sapl/issues para as sugestões de funcionalidades e/ou bugs identificados. **Verifique se já não existe uma issue aberta para evitar issues duplicadas**. Caso não tenhamos tempo de implementar para a versão 3.1 poderemos fazê-lo em versões futuras. Ou melhor ainda, você pode contribuir um Pull Request que implementa essa funcionalidade ou conserta esse bug, além de abrir a issue!

#### 11. Quando teremos oficina de SAPL 3.1?

TBD

#### 12. Por que não é possivel ao parlamentar votar interativamente na modalidade 'votação secreta'?

TDB

#### 13. O SAPL 3.1 implementa assinatura digital? Quando vocês pretendem implementar esse requisito?

**Infelizmente**, não dispomos desta funcionalidade. A implementação de assinatura digital é um projeto de considerável complexidade, pois envolve não somente a parte de codificação, mas também a infraestrutura implantada. Desta forma, não iremos priorizar esta tarefa tão cedo, mas definitivamente faz parte de nosso planos futuros. Só não podemos prometer uma data, visto que estamos centrados em reescrever o SAPL 2.5 em outra plataforma/banco/etc. Assim, se não existe no SAPL 2.5 não iremos trabalhar nessa issue por enquanto.

#### Está disponível o manual do SAPL 3.1?

Iniciamos os trabalhos no manual do SAPL 3.1 em Abril de 2017. Como se trata de uma reescrita do sistema, isso irá demandar um esforço maior, mas temos um técnico alocado exclusivamente para isso.

#### Quando será disponibilizado o sistema? 

Quando estiver pronto. A versão BETA já encontra-se disponível para testes e avaliação, basta clone este repo do Github. Estamos trabalhando dentro das limitações de pessoal para termos tudo pronto até o final de Abril de 2017.

**Se você ou alguém mais quiser propor uma solução de assinatura digital dentro do SAPL e submeter o código como Pull Request teremos enorme prazer em integrá-lo ao sistema o mais rápido possível. Ajudas são sempre bem vindas!**

Muito obrigado! 