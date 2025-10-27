# Padrões de Código

## Visão Geral

Este documento define os padrões e convenções de código para o projeto Finanpy. Todos os desenvolvedores devem seguir estas diretrizes para manter a consistência e qualidade do código.

## PEP 8

O projeto segue rigorosamente o [PEP 8](https://pep8.org/) - Style Guide for Python Code.

### Principais Regras

#### Indentação
- Use 4 espaços por nível de indentação
- Nunca use tabs

```python
# Correto
def minha_funcao():
    if condicao:
        return True
    return False

# Incorreto
def minha_funcao():
  if condicao:
      return True
  return False
```

#### Comprimento de Linha
- Máximo de 79 caracteres por linha
- Para docstrings e comentários, máximo de 72 caracteres

```python
# Correto
def funcao_com_nome_longo(
    parametro_um, parametro_dois,
    parametro_tres, parametro_quatro
):
    pass

# Incorreto
def funcao_com_nome_longo(parametro_um, parametro_dois, parametro_tres, parametro_quatro):
    pass
```

#### Espaços em Branco
- Sem espaços extras dentro de parênteses, colchetes ou chaves
- Use espaços ao redor de operadores

```python
# Correto
resultado = funcao(arg1, arg2)
lista = [1, 2, 3, 4]
x = a + b

# Incorreto
resultado = funcao( arg1, arg2 )
lista = [1,2,3,4]
x=a+b
```

#### Aspas
- **USE ASPAS SIMPLES CONSISTENTEMENTE**
- Aspas simples para strings
- Aspas duplas apenas para strings que contém aspas simples

```python
# Correto
nome = 'João'
mensagem = 'Olá, mundo!'
frase = "Ele disse 'olá'"

# Incorreto
nome = "João"
mensagem = "Olá, mundo!"
```

#### Imports
- Imports sempre no topo do arquivo
- Ordem: stdlib, third-party, local
- Um import por linha

```python
# Correto
import os
import sys
from pathlib import Path

from django.db import models
from django.contrib.auth.models import User

from .utils import helper_function

# Incorreto
import os, sys
from django.db import models, CharField
```

## Nomenclatura

### Variáveis e Funções
- Use `snake_case` para variáveis e funções

```python
# Correto
user_count = 10
def calculate_total():
    pass

# Incorreto
userCount = 10
def calculateTotal():
    pass
```

### Classes
- Use `PascalCase` para classes

```python
# Correto
class UserProfile:
    pass

class BankAccount:
    pass

# Incorreto
class user_profile:
    pass

class bankAccount:
    pass
```

### Constantes
- Use `UPPER_CASE` para constantes

```python
# Correto
MAX_UPLOAD_SIZE = 5242880
DEFAULT_TIMEOUT = 30

# Incorreto
max_upload_size = 5242880
defaultTimeout = 30
```

### Arquivos e Diretórios
- Use `snake_case` para nomes de arquivos
- Diretórios de apps Django em minúsculo

```
# Correto
user_profile.py
transaction_history.py
categories/

# Incorreto
UserProfile.py
transactionHistory.py
Categories/
```

## Docstrings

Todas as funções, classes e módulos devem ter docstrings.

### Formato
Use formato Google Style:

```python
def calcular_saldo(conta_id, data_inicial, data_final):
    '''
    Calcula o saldo de uma conta em um período específico.

    Args:
        conta_id (int): ID da conta bancária
        data_inicial (date): Data inicial do período
        data_final (date): Data final do período

    Returns:
        Decimal: Saldo calculado no período

    Raises:
        ValueError: Se data_final < data_inicial
    '''
    pass
```

### Classes
```python
class Transaction(models.Model):
    '''
    Modelo para representar transações financeiras.

    Attributes:
        amount (Decimal): Valor da transação
        transaction_type (str): Tipo (receita ou despesa)
        transaction_date (date): Data da transação
    '''
    pass
```

## Models Django

### Ordem dos Campos
1. Campos obrigatórios
2. Campos opcionais
3. Campos de relacionamento
4. Campos de timestamp

```python
class Account(models.Model):
    # Obrigatórios
    name = models.CharField(max_length=100)
    account_type = models.CharField(max_length=20)

    # Opcionais
    description = models.TextField(blank=True)

    # Relacionamentos
    user = models.ForeignKey(User, on_delete=models.CASCADE)

    # Timestamps
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

### Meta Class
- Sempre defina `verbose_name` e `verbose_name_plural`
- Defina `ordering` quando aplicável

```python
class Meta:
    verbose_name = 'Conta Bancária'
    verbose_name_plural = 'Contas Bancárias'
    ordering = ['-created_at']
```

### Métodos
- `__str__` sempre presente
- Métodos customizados após métodos especiais
- Ordem: `__str__`, `save`, `delete`, métodos customizados

```python
class Account(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name

    def save(self, *args, **kwargs):
        # Lógica customizada
        super().save(*args, **kwargs)

    def calculate_balance(self):
        # Método customizado
        pass
```

## Views Django

### Function-Based Views
```python
from django.shortcuts import render, redirect
from django.contrib.auth.decorators import login_required

@login_required
def account_list(request):
    '''Lista todas as contas do usuário.'''
    accounts = Account.objects.filter(user=request.user)
    context = {
        'accounts': accounts
    }
    return render(request, 'accounts/list.html', context)
```

### Class-Based Views
```python
from django.views.generic import ListView
from django.contrib.auth.mixins import LoginRequiredMixin

class AccountListView(LoginRequiredMixin, ListView):
    '''View para listar contas do usuário.'''
    model = Account
    template_name = 'accounts/list.html'
    context_object_name = 'accounts'

    def get_queryset(self):
        return Account.objects.filter(user=self.request.user)
```

## Comentários

### Quando Comentar
- Código complexo que precisa explicação
- Decisões de design não óbvias
- Workarounds temporários
- TODOs e FIXMEs

```python
# TODO: Implementar cache para esta query
# FIXME: Esta função tem bug com datas inválidas
# NOTE: Esta validação é necessária por causa do requisito X
```

### Quando NÃO Comentar
- Código auto-explicativo
- Comentários redundantes

```python
# Incorreto - comentário redundante
# Incrementa contador
counter += 1

# Correto - código auto-explicativo
counter += 1
```

## Tratamento de Erros

### Exceções Específicas
- Sempre capture exceções específicas
- Nunca use `except:` genérico

```python
# Correto
try:
    account = Account.objects.get(id=account_id)
except Account.DoesNotExist:
    return None

# Incorreto
try:
    account = Account.objects.get(id=account_id)
except:
    return None
```

### Logging
- Use logging ao invés de print
- Configure níveis apropriados

```python
import logging

logger = logging.getLogger(__name__)

def processar_transacao(transaction_id):
    try:
        # Processamento
        logger.info(f'Transação {transaction_id} processada')
    except Exception as e:
        logger.error(f'Erro ao processar transação: {e}')
```

## Testes

### Nomenclatura
- Nomes descritivos em inglês
- Formato: `test_<funcionalidade>_<cenário>_<resultado>`

```python
class AccountModelTest(TestCase):
    def test_create_account_with_valid_data_should_succeed(self):
        pass

    def test_create_account_with_negative_balance_should_fail(self):
        pass
```

### Estrutura
- Arrange, Act, Assert

```python
def test_calculate_balance_with_transactions(self):
    # Arrange
    account = Account.objects.create(name='Test', initial_balance=100)
    Transaction.objects.create(account=account, amount=50)

    # Act
    balance = account.calculate_balance()

    # Assert
    self.assertEqual(balance, 150)
```

## Git

### Commit Messages
- Use mensagens descritivas em português
- Formato: `<tipo>: <descrição>`
- Tipos: feat, fix, docs, style, refactor, test, chore

```bash
# Correto
feat: adiciona modelo de transações
fix: corrige cálculo de saldo negativo
docs: atualiza README com instruções de setup

# Incorreto
update
fix bug
changes
```

## Segurança

### Dados Sensíveis
- Nunca commite secrets, passwords, API keys
- Use variáveis de ambiente para configurações sensíveis

### Validação
- Sempre valide dados de entrada
- Use validadores Django quando possível
- Sanitize user input

### CSRF
- Sempre use `{% csrf_token %}` em forms
- Mantenha proteção CSRF ativada

## Performance

### Queries
- Use `select_related` e `prefetch_related` para evitar N+1
- Evite queries dentro de loops
- Use `only()` e `defer()` quando apropriado

```python
# Correto
accounts = Account.objects.select_related('user').all()

# Incorreto
accounts = Account.objects.all()
for account in accounts:
    print(account.user.name)  # N+1 query
```

### Templates
- Evite lógica complexa em templates
- Mova cálculos para views ou models
- Use template tags customizados quando necessário

## Checklist

Antes de fazer commit, verifique:

- [ ] Código segue PEP 8
- [ ] Todas as funções/classes têm docstrings
- [ ] Aspas simples usadas consistentemente
- [ ] Testes passando
- [ ] Sem código comentado
- [ ] Sem prints de debug
- [ ] Sem dados sensíveis
- [ ] Imports organizados
- [ ] Mensagem de commit descritiva
