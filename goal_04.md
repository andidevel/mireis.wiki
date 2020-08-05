# Objetivo 4

# Transações

Este objetivo é para utilizar chamadas **AJAX** para trocar dados entre o *frontend* e o *backend*. O frontend vai ser a tela **journal** e a tela de cadastro de transações vai ser manipulada vai **javascript**. O *backend* serão as **views** do Django, que vão retornar respostas em **JSON** e receber requisições em **JSON** também.

Uma lista de transações cadastradas será mostrado na tela **journal** e pode ser filtrada por alguns parâmetros, como descrição, data, entre outros.

- Como filtro inicial, mostrar todas as transações pendentes (não pagas), de todas as contas, até o final do mês atual.

- A tela de cadastro da transação vai ser um diálogo [modal](https://v5.getbootstrap.com/docs/5.0/components/modal/) do **Bootstrap**, sendo o seu **form** manipulado via javascript.

{# TODO: especificar a tela modal de cadastro de transações #}