# Objetivo 3

## Cadastro de contas financeiras

Esse vai ser um cadastro do tipo *CRUD* (**C**reate, **R**ead, **U**pdate, **D**elete), com as opções de listar as contas existentes (se tiver alguma), permitir adicionar uma conta, permitir editar uma conta e permitir excluir uma conta. segundo o diagrama abaixo:

[[https://github.com/andidevel/mireis/blob/master/docs/opt-bank-account.png|alt=Bank Account]]

**URL**: */account-list*
```python
def account_list(request):
    pass
```
Mostra todas as contas financeiras do usuário logado, se tiver alguma, senão mostrar a mensagem **No accounts found**.

Deve ter um botão **Add** na tela para adicionar uma conta nova.

Se tem alguma conta cadastrada, mostrar a tabela:

ID     | Name       | Agency       | Number         | Actions
------ | ---------- | ------------ | -------------- | ------------
**id** da conta | Nome da conta | Agência | Número  | [**Delete**]

No **ID** e no **Name** de cada registro, deve ter um link para poder *editar* a respectiva conta.

O *ícone* de **Delete**, na coluna **Actions**, exclui a conta e todas as transações associadas a ela.

**URL**: */add-account*
```python
def add_account(request):
    pass
```
Essa ação deve renderizar uma página nova com um formulário em branco, para adicionar uma conta.

Deve ser criada uma variável de contexto chamada *form*, que será um dicionário contendo os campos do formulário:
```python
context = {
    'form': {
        'account_id': '',
        'account_name': '',
        'account_agency': '',
        'account_number': ''
     },
}
```
Deve ter um botão **Save** para gravar a nova conta no banco de dados.

Ao salvar, recarregar a página em modo de edição (redirect -> 'core:edit_account/{id}').


**URL**: */edit-account/{pk}*
```python
def edit_account(request, pk):
    pass
```

Essa ação deve ler uma conta com o código *{id}*, desde que essa conta pertença ao usuário logado, e renderizar a mesma página usada para adicionar uma conta, mas dessa vez com o formulário preenchido com os dados recuperados do banco de dados.

Deve aparecer o botão **Save** para atualizar os campos no banco de dados e o botão **Delete** para excluir a conta.

Ao salvar, recarregar a página no modo edição (redirect -> 'core:edit_account/{id}').

Ao excluir, redirecionar para a página de lista de contas (redirect -> 'core:account_list').

Se a conta com o *{id}* não existir ou não pertencer ao usuário logado, deve retornar **Erro 404**.

**URL**: */save-account* e */save-account/{pk}*
```python
def save_account(request, pk=None):
    pass
```
Essa ação é para ser utilizada em conjunto com **Add** e **Edit**.

Recebe os dados via **POST** e se um **id** for passado, e pertencer ao usuário logado, fazer a atualização da conta no banco de dados. Se o **id** existir mas não pertencer ao usuário logado, deve retornar **Erro 404**.

Se nenhum **id** for passado, inclui uma nova conta (atribuindo-a ao usuário logado) no banco de dados.

**URL**: */del-account/{pk}*
```python
def del_account(request, pk):
    pass
```

Essa ação deve excluir uma conta com o código *{id}*, desde que essa conta pertença ao usuário logado, e todas as transações associadas a conta.

Se o *{id}* não existir ou não pertencer ao usuário logado, retornar **Erro 404**.

**Obs.:** Todas essas ações só podem ser *"chamadas"* se o usuário estiver devidamente **logado**.

### Testes

```python
class AccountRequestTest(BaseRequestTestCase):
    
    def test_account_list_success(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test Success',
            agency='0001',
            number='1'
        )
        response = self.client.get(reverse('core:account-list'))
        self.assertIs('account_list' in response.context, True)
        self.assertEqual(response.context['account_list'][0].name, test_account.name)

    def test_account_list_only_logged(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test Success',
            agency='0001',
            number='1'
        )
        another_user = self.create_user(username='other_user_test@test.com', password='secret-321')
        another_user_account = self.create_account(
            user=another_user,
            name='Another Account Test - Fail',
            agency='0002',
            number='2'
        )
        response = self.client.get(reverse('core:account-list'))
        self.assertIn('account_list', response.context)
        for acc in response.context['account_list']:
            print(f'Checking account "{another_user_account.name}" against: "{acc.name}"')
            self.assertNotEqual(acc.name, another_user_account.name)

    def test_account_save_new(self):
        self.authenticated_session()
        response = self.client.post(reverse('core:save-account-add'), {
            'account_name': 'New Account',
            'account_agency': 'AG',
            'account_number': '1'
        })
        self.assertRedirects(response, reverse('core:edit-account', args=(1,)))

    def test_account_save_edit(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test',
            agency='0001',
            number='1'
        )
        response = self.client.post(reverse('core:save-account-edit', args=(1,)), {
            'account_name': 'Account [edited]',
            'account_agency': 'AG [edited]',
            'account_number': '1'
        })
        self.assertRedirects(response, reverse('core:edit-account', args=(1,)))
        edited_account = Account.objects.get(pk=1)
        print(f'Edited? {test_account.name} != {edited_account.name}')
        self.assertNotEqual(test_account.name, edited_account.name)

    def test_account_delete(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test to Delete',
            agency='0001',
            number='1'
        )
        response = self.client.get(reverse('core:del-account', args=(1,)))
        self.assertRedirects(response, reverse('core:account-list'))
        with self.assertRaisesMessage(Account.DoesNotExist, 'Account matching query does not exist.'):
            Account.objects.get(pk=1)
```