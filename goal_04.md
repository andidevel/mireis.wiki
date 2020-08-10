# Objetivo 4

## Transações

Este objetivo é para utilizar chamadas **AJAX** para trocar dados entre o *frontend* e o *backend*. O frontend vai ser a tela **journal** e a tela de cadastro de transações vai ser manipulada vai **javascript**. O *backend* serão as **views** do Django, que vão retornar respostas em **JSON** e receber requisições em **JSON** também.

Uma lista de transações cadastradas será mostrado na tela **journal** e pode ser filtrada por alguns parâmetros, como descrição, data, entre outros.

- Como filtro inicial, mostrar todas as transações pendentes (não pagas), de todas as contas, até o final do mês atual.

- A tela de cadastro da transação vai ser um diálogo [modal](https://v5.getbootstrap.com/docs/5.0/components/modal/) do **Bootstrap**, sendo o seu **form** manipulado via javascript.

## Backend

Para as ações em **AJAX**, um outro *decorator* será utilizado:
```python
def ajax_require_login(f):
    def f_wrapper(request, **kw):
        if 'user' in request.session:
            return f(request, **kw)
        else:
            return HttpResponse(
                '{"error_message":"You must be logged in to access this resource"}'
            )
    return f_wrapper
```
Todas as ações destinadas a chamadas **AJAX** devem testar se o usuário está logado (utilizar o *decorator*) e retornar um **JSON** com o *schema*:
```
{
    "error_message": "",
    "data": []
}
```
Se houver algum erro durante o processamento da requisição, atribuir à propriedade *error_message* a descrição do erro, caso contrário, deixar *error_message* vazia.

Se não houve nenhum problema com a requisição, retornar os dados na propriedade *data*, que é uma lista. Mesmo que a requisição sempre retornar somente uma linha, *data* ainda sim deve ser uma lista, contendo apenas um item, neste caso.

        
**URL**: */transaction/{pk}*
```python
def get_transaction(request, pk):
    pass
```
Esta ação irá procurar no banco de dados por uma transação com código *pk*, desde que a mesma pertença ao usuário logado, e vai retornar o **JSON** com os dados recuperados. Em qualquer outro caso, retornar a mensagem de erro correspondente (ver teste).

**URL**: */save_transaction/{pk}*
```python
def save_transaction(request, pk=None):
    pass
```
Esta ação irá inserir ou editar uma transação. Se *pk* for igual a *None*, inserir uma transação com os dados passados via *post*. Se *pk* for diferente de *None*, existir no banco de dados e pertencer ao usuário logado, fazer o *update* do registro com os dados passados via *post*.

Se nenhum erro ocorrer, *data* vai conter os dados que foram gravados, inclusive o *id* gerado, caso seja uma inclusão.

## Testes

{# TODO: implementar os testes para essas ações #}

## Frontend

{# TODO: especificar a tela modal de cadastro de transações #}