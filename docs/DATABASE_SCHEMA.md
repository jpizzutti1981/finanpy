# Schema do Banco de Dados

## Visão Geral

Este documento descreve a estrutura do banco de dados do Finanpy, incluindo todas as tabelas, relacionamentos e regras de negócio.

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    User ||--o| Profile : has
    User ||--o{ Account : owns
    User ||--o{ Category : creates
    Account ||--o{ Transaction : contains
    Category ||--o{ Transaction : categorizes

    User {
        int id PK
        string email UK
        string password
        string first_name
        string last_name
        boolean is_active
        datetime date_joined
        datetime last_login
    }

    Profile {
        int id PK
        int user_id FK
        string phone
        string avatar
        string bio
        json preferences
        datetime created_at
        datetime updated_at
    }

    Account {
        int id PK
        int user_id FK
        string name
        string account_type
        decimal initial_balance
        decimal current_balance
        string currency
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    Category {
        int id PK
        int user_id FK
        string name
        string category_type
        string color
        string icon
        boolean is_default
        datetime created_at
        datetime updated_at
    }

    Transaction {
        int id PK
        int user_id FK
        int account_id FK
        int category_id FK
        string transaction_type
        decimal amount
        string description
        date transaction_date
        datetime created_at
        datetime updated_at
    }
```

## Tabelas

### User (auth_user)

Tabela padrão do Django Authentication System.

**Campos:**

| Campo | Tipo | Descrição | Restrições |
|-------|------|-----------|------------|
| id | Integer | Chave primária | PK, Auto-increment |
| email | String(254) | Email do usuário | Unique, Not Null |
| password | String(128) | Senha hasheada | Not Null |
| first_name | String(150) | Primeiro nome | Optional |
| last_name | String(150) | Sobrenome | Optional |
| is_active | Boolean | Usuário ativo | Default: True |
| is_staff | Boolean | Acesso ao admin | Default: False |
| is_superuser | Boolean | Superusuário | Default: False |
| date_joined | DateTime | Data de cadastro | Auto |
| last_login | DateTime | Último login | Auto |

**Índices:**
- PRIMARY KEY (id)
- UNIQUE (email)

**Observações:**
- Utiliza sistema de autenticação padrão do Django
- Senhas são hasheadas automaticamente
- Email é usado como username

---

### Profile

Perfil estendido do usuário com informações adicionais.

**Campos:**

| Campo | Tipo | Descrição | Restrições |
|-------|------|-----------|------------|
| id | Integer | Chave primária | PK, Auto-increment |
| user_id | Integer | Referência ao User | FK, Unique, Not Null |
| phone | String(20) | Telefone | Optional |
| avatar | String(255) | URL do avatar | Optional |
| bio | Text | Biografia | Optional |
| preferences | JSON | Preferências do usuário | Optional |
| created_at | DateTime | Data de criação | Auto |
| updated_at | DateTime | Data de atualização | Auto |

**Relacionamentos:**
- `user_id` → `User.id` (One-to-One)
  - ON DELETE: CASCADE

**Índices:**
- PRIMARY KEY (id)
- UNIQUE (user_id)

**Observações:**
- Criado automaticamente via signal ao criar usuário
- Relacionamento 1:1 com User

---

### Account

Contas bancárias do usuário.

**Campos:**

| Campo | Tipo | Descrição | Restrições |
|-------|------|-----------|------------|
| id | Integer | Chave primária | PK, Auto-increment |
| user_id | Integer | Dono da conta | FK, Not Null |
| name | String(100) | Nome da conta | Not Null |
| account_type | String(20) | Tipo da conta | Not Null |
| initial_balance | Decimal(10,2) | Saldo inicial | Not Null, Default: 0 |
| current_balance | Decimal(10,2) | Saldo atual | Not Null, Default: 0 |
| currency | String(3) | Moeda (ISO 4217) | Default: 'BRL' |
| is_active | Boolean | Conta ativa | Default: True |
| created_at | DateTime | Data de criação | Auto |
| updated_at | DateTime | Data de atualização | Auto |

**Tipos de Conta (account_type):**
- `checking` - Conta Corrente
- `savings` - Conta Poupança
- `investment` - Investimentos
- `cash` - Dinheiro
- `credit` - Cartão de Crédito
- `other` - Outros

**Relacionamentos:**
- `user_id` → `User.id` (Many-to-One)
  - ON DELETE: CASCADE

**Índices:**
- PRIMARY KEY (id)
- INDEX (user_id)
- INDEX (is_active)

**Regras de Negócio:**
- `current_balance` é atualizado automaticamente ao criar/editar/excluir transações
- Conta pode ter saldo negativo (para cartões de crédito)
- `is_active = False` desabilita conta sem excluir

---

### Category

Categorias para classificação de transações.

**Campos:**

| Campo | Tipo | Descrição | Restrições |
|-------|------|-----------|------------|
| id | Integer | Chave primária | PK, Auto-increment |
| user_id | Integer | Dono da categoria | FK, Not Null |
| name | String(50) | Nome da categoria | Not Null |
| category_type | String(10) | Tipo da categoria | Not Null |
| color | String(7) | Cor em hex | Default: '#667eea' |
| icon | String(50) | Nome do ícone | Optional |
| is_default | Boolean | Categoria padrão | Default: False |
| created_at | DateTime | Data de criação | Auto |
| updated_at | DateTime | Data de atualização | Auto |

**Tipos de Categoria (category_type):**
- `income` - Receita
- `expense` - Despesa

**Relacionamentos:**
- `user_id` → `User.id` (Many-to-One)
  - ON DELETE: CASCADE

**Índices:**
- PRIMARY KEY (id)
- INDEX (user_id)
- INDEX (category_type)
- INDEX (is_default)

**Regras de Negócio:**
- Categorias padrão são criadas automaticamente para novos usuários
- Categoria não pode ser excluída se tiver transações associadas
- Cada usuário tem seu próprio conjunto de categorias

**Categorias Padrão:**

*Receitas:*
- Salário
- Freelance
- Investimentos
- Outros

*Despesas:*
- Alimentação
- Transporte
- Moradia
- Saúde
- Educação
- Lazer
- Compras
- Outros

---

### Transaction

Transações financeiras (receitas e despesas).

**Campos:**

| Campo | Tipo | Descrição | Restrições |
|-------|------|-----------|------------|
| id | Integer | Chave primária | PK, Auto-increment |
| user_id | Integer | Dono da transação | FK, Not Null |
| account_id | Integer | Conta associada | FK, Not Null |
| category_id | Integer | Categoria | FK, Not Null |
| transaction_type | String(10) | Tipo da transação | Not Null |
| amount | Decimal(10,2) | Valor | Not Null |
| description | Text | Descrição | Optional |
| transaction_date | Date | Data da transação | Not Null |
| created_at | DateTime | Data de criação | Auto |
| updated_at | DateTime | Data de atualização | Auto |

**Tipos de Transação (transaction_type):**
- `income` - Receita
- `expense` - Despesa

**Relacionamentos:**
- `user_id` → `User.id` (Many-to-One)
  - ON DELETE: CASCADE
- `account_id` → `Account.id` (Many-to-One)
  - ON DELETE: CASCADE
- `category_id` → `Category.id` (Many-to-One)
  - ON DELETE: PROTECT

**Índices:**
- PRIMARY KEY (id)
- INDEX (user_id)
- INDEX (account_id)
- INDEX (category_id)
- INDEX (transaction_type)
- INDEX (transaction_date)

**Regras de Negócio:**
- `amount` deve ser sempre positivo
- `transaction_type` determina se é crédito ou débito
- Ao criar transação:
  - Se `income`: `account.current_balance` += `amount`
  - Se `expense`: `account.current_balance` -= `amount`
- Ao editar transação:
  - Reverte valor antigo
  - Aplica novo valor
- Ao excluir transação:
  - Reverte valor do saldo

---

## Relacionamentos

### User → Profile (1:1)
- Cada usuário tem exatamente um perfil
- Perfil é criado automaticamente ao cadastrar usuário
- Exclusão do usuário exclui o perfil (CASCADE)

### User → Account (1:N)
- Um usuário pode ter múltiplas contas
- Uma conta pertence a apenas um usuário
- Exclusão do usuário exclui suas contas (CASCADE)

### User → Category (1:N)
- Um usuário pode criar múltiplas categorias
- Uma categoria pertence a apenas um usuário
- Categorias padrão são criadas automaticamente
- Exclusão do usuário exclui suas categorias (CASCADE)

### Account → Transaction (1:N)
- Uma conta pode ter múltiplas transações
- Uma transação pertence a apenas uma conta
- Exclusão da conta exclui suas transações (CASCADE)

### Category → Transaction (1:N)
- Uma categoria pode ter múltiplas transações
- Uma transação pertence a apenas uma categoria
- Categoria não pode ser excluída se tiver transações (PROTECT)

---

## Queries Comuns

### Listar contas com saldo total
```python
accounts = Account.objects.filter(
    user=request.user,
    is_active=True
).order_by('name')

total_balance = accounts.aggregate(
    total=Sum('current_balance')
)['total']
```

### Transações do mês atual
```python
from django.utils import timezone

now = timezone.now()
transactions = Transaction.objects.filter(
    user=request.user,
    transaction_date__year=now.year,
    transaction_date__month=now.month
).select_related('account', 'category')
```

### Total de receitas e despesas
```python
from django.db.models import Sum, Q

summary = Transaction.objects.filter(
    user=request.user,
    transaction_date__range=[start_date, end_date]
).aggregate(
    income=Sum('amount', filter=Q(transaction_type='income')),
    expense=Sum('amount', filter=Q(transaction_type='expense'))
)
```

### Despesas por categoria
```python
category_summary = Transaction.objects.filter(
    user=request.user,
    transaction_type='expense',
    transaction_date__range=[start_date, end_date]
).values('category__name').annotate(
    total=Sum('amount')
).order_by('-total')
```

---

## Migrations

### Criando Migrations
```bash
python manage.py makemigrations
```

### Aplicando Migrations
```bash
python manage.py migrate
```

### Visualizando SQL
```bash
python manage.py sqlmigrate app_name migration_number
```

---

## Backup e Restore

### Backup
```bash
# Exportar dados
python manage.py dumpdata > backup.json

# Exportar dados de um app específico
python manage.py dumpdata accounts > accounts_backup.json
```

### Restore
```bash
# Importar dados
python manage.py loaddata backup.json
```

---

## Considerações de Performance

### Índices
- Índices já definidos nos campos mais consultados
- Foreign keys têm índices automáticos
- Considerar índices compostos para queries específicas

### Caching
- Cache de saldo total pode ser implementado
- Cache de dashboard summary
- Invalidar cache ao criar/editar/excluir transações

### Otimizações
- Use `select_related` para foreign keys (1:1, N:1)
- Use `prefetch_related` para reverse foreign keys (1:N)
- Use `only()` para selecionar campos específicos
- Use `defer()` para excluir campos desnecessários
- Implemente paginação para listas grandes
