# Objetivo 4

## Transações

Este objetivo é para utilizar chamadas **AJAX** para trocar dados entre o *frontend* e o *backend*. O frontend vai ser a tela **journal** e a tela de cadastro de transações vai ser manipulada vai **javascript**. O *backend* serão as **views** do Django, que vão retornar respostas em **JSON** e receber requisições em **JSON** também.

Uma lista de transações cadastradas será mostrado na tela **journal** e pode ser filtrada por alguns parâmetros, como descrição, data, entre outros.

- Como filtro inicial, mostrar todas as transações pendentes (não pagas), de todas as contas, até o final do mês atual.

- A tela de cadastro da transação vai ser um diálogo [modal](https://v5.getbootstrap.com/docs/5.0/components/modal/) do **Bootstrap**, sendo o seu **form** manipulado via javascript.

## Backend

Para as ações em **AJAX**, vamos fazer um *decorator refactor*:
```python
from django.http import JsonResponse

import functools

def require_login(_func=None, *, response_type=None):
    def real_decorator(f):
        @functools.wraps(f) # Keep original information about decorated function
        def f_wrapper(request, **kw):
            if 'user' in request.session:
                return f(request, **kw)
            else:
                if response_type == 'json':
                    return JsonResponse(
                        {
                            'error_message':'You must be logged in to access this resource',
                            'data': []
                        }
                    )
                messages.add_message(request, messages.WARNING, 'You must be logged in to access this resource!')
                return redirect('core:index')
        return f_wrapper
    if _func is None:
        return real_decorator
    else:
        return real_decorator(_func)
```
Uma aula sobre Python decorators pode ser vista neste post do [Real Python](https://realpython.com/primer-on-python-decorators/).

Todas as ações destinadas a chamadas **AJAX** devem testar se o usuário está logado (utilizar o *decorator* com o parâmetro *response_type='json'*) e retornar um **JSON** com o *schema*:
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
@require_login(response_type='json')
def get_transaction(request, pk):
    pass
```
Esta ação irá procurar no banco de dados por uma transação com código *pk*, desde que a mesma pertença ao usuário logado, e vai retornar o **JSON** com os dados recuperados. Em qualquer outro caso, retornar a mensagem de erro correspondente (ver teste).

**URL**: */save-transaction/{pk}*
```python
@require_login(response_type='json')
def save_transaction(request, pk=None):
    pass
```
Esta ação irá inserir ou editar uma transação. Se *pk* for igual a *None*, inserir uma transação com os dados passados via *post*. Se *pk* for diferente de *None*, existir no banco de dados e pertencer ao usuário logado, fazer o *update* do registro com os dados passados via *post*.

Se nenhum erro ocorrer, *data* vai conter os dados que foram gravados, inclusive o *id* gerado, caso seja uma inclusão.

## Testes

```python
from decimal import Decimal

class TransactionRequestTest(BaseRequestTestCase):

    def test_get_transaction_success(self):
        self.authenticated_session()
        test_transaction = Transaction.objects.create(
            username=self.test_user,
            date=datetime.today().date(),
            description='Transaction Test',
            amount=120.15,
            checked=0,
        )
        test_json_response = json.dumps(
            {
                'error_message': '',
                'data': utils.model_as_dict([test_transaction]),
            },
            ensure_ascii=False
        )
        response = self.client.get(reverse('core:transaction', args=(test_transaction.id,)))
        self.assertEqual(test_json_response, response.content.decode('utf-8'))

    def test_transaction_add_success(self):
        self.authenticated_session()
        data_test = {
            'date': datetime.today().date().strftime('%Y-%m-%d'),
            'description': 'Add transaction test',
            'amount': '121.16',
            'checked': '0',
        }
        response = self.client.post(reverse('core:save-transaction-add'), data_test)
        response_obj = json.loads(response.content.decode('utf-8'))
        data = response_obj['data'][0]
        saved_model = Transaction.objects.get(pk=int(data.get('id')))
        self.assertEqual(saved_model.username, self.test_user)
        self.assertEqual(saved_model.description, data_test['description'])
        self.assertEqual(saved_model.amount, Decimal(data_test['amount']))
        self.assertEqual(saved_model.date, datetime.strptime(data_test['date'], '%Y-%m-%d').date())
        self.assertEqual(saved_model.checked, int(data_test['checked']))

    def test_transaction_edit_success(self):
        self.authenticated_session()
        today = datetime.today().date()
        data_test = {
            'date': today.strftime('%Y-%m-%d'),
            'description': 'Description Updated',
            'amount': '1.16',
            'checked': '1',
        }
        test_transaction = Transaction.objects.create(
            username=self.test_user,
            date=today,
            description='Transaction Test',
            amount=120.15,
            checked=0,
        )
        response = self.client.post(reverse('core:save-transaction-edit', args=(test_transaction.id,)), data_test)
        response_obj = json.loads(response.content.decode('utf-8'))
        data = response_obj['data'][0]
        saved_model = Transaction.objects.get(pk=test_transaction.id)
        self.assertEqual(saved_model.username, self.test_user)
        self.assertEqual(saved_model.description, data_test['description'])
        self.assertEqual(saved_model.amount, Decimal(data_test['amount']))
        self.assertEqual(saved_model.date, datetime.strptime(data_test['date'], '%Y-%m-%d').date())
        self.assertEqual(saved_model.checked, int(data_test['checked']))
```

## Frontend

Na tela **Journal** deve ter um botão para adicionar uma transação. Ao clicar neste botão uma janela modal deve aparecer, com um formulário, em branco contendo os campos:

- **Account**: A conta ao qual essa transação vai pertencer. Pode ser nula (deixada em branco) ou possibilitar a seleção das contas cadastradas.

- **Date**: Data da transação. A data deve estar localizada (dependendo da língua suportada), mas ao enviar a data via **post AJAX**, esta deve estar no formato **yyyy-mm-dd**.

- **Description**: Descrição da transação.

- **Amount**: Valor da transação. Se for uma **saída** (débito), informar um valor negativo.

- **Tags**: Tags para essa transação. Palavras que podem identificar e/ou agrupar transações.

- **Notes**: Anotações extras para essa transação. Opcional.

- **Check Code**: Se a transação é um lançamento que foi/será pago com cheque, informar o número do cheque.

- **Checked**: Radio button - **Yes** (value = 1) ou **No** (value = 0). Indica se essa transação já foi "*paga*", se for um crédito, é porque *entrou* na conta, se for um débito é porque o valor *saiu* da conta.

Nesta janela modal, deve ter um botão **Save**, que ao ser clicado deve enviar os dados do formulário via uma chamada AJAX via **post** para a URL **/save-transaction** para inserir essa transação no banco de dados.

Na tabela que lista as transações, de acordo com um filtro especificado, deve ter um link para editar a transação. Ao clicar neste link, a mesma janela modal deve ser apresentada, mas com os dados preenchidos, e ao clicar no botão **Save**, uma chamada AJAX via **post** deverá enviar os dados para a URL **/save-transaction/pk** (onde **pk** é o **ID** da transação) para editar os dados desse registro.

Após salvar os dados, seja inserindo uma transação nova ou editando uma transação existente, a tela **Journal** deve ser atualizada para refletir as mudanças nas transações, atualizando os registros, contadores e somatórios que por ventura estejam sendo mostrados na tela.

### Chamadas AJAX

Para fazer as chamadas **AJAX**, pode ser utilizada uma biblioteca javascript própria para esta finalidade, como a [AXIOS](https://github.com/axios/axios).

**Utilizando a AXIOS**

```javascript
axios.post(
    '/url',
    {
        id: '1',
        description: 'Description',
        // ...
    }
).then(function (response) {
    if (response && response.data) {
        // Your JSON response will be in response.data
    }
}).catch(function (error) {
    // do something with error
});
```
Para mais opções e métodos ver a documentação da **Axios**.