# Arquitetura do Projeto

## Visão Geral

Finanpy é um sistema web de gestão de finanças pessoais desenvolvido em Django, seguindo a arquitetura de aplicações Django com separação de responsabilidades em apps distintos.

## Stack Tecnológico

### Backend
- **Linguagem**: Python 3.10+
- **Framework**: Django 5.2+
- **Autenticação**: Django Authentication System
- **Banco de Dados**: SQLite (padrão Django)

### Frontend
- **Template Engine**: Django Template Language (DTL)
- **CSS Framework**: TailwindCSS 3.4+
- **JavaScript**: Vanilla JS (mínimo necessário)

### Infraestrutura
- **Servidor de Desenvolvimento**: Django Development Server
- **Ambiente Virtual**: venv ou virtualenv

## Estrutura de Diretórios

```
finanpy/
├── core/              # Configurações globais do projeto
│   ├── settings.py    # Configurações Django
│   ├── urls.py        # URLs principais
│   ├── wsgi.py        # WSGI application
│   └── asgi.py        # ASGI application
├── users/             # App de usuários e autenticação
│   ├── models.py      # Modelo User customizado
│   ├── views.py       # Views de autenticação
│   ├── admin.py       # Admin customizado
│   └── migrations/    # Migrações do banco
├── profiles/          # App de perfis de usuários
│   ├── models.py      # Modelo Profile
│   ├── views.py       # Views de perfil
│   ├── admin.py       # Admin de perfis
│   └── migrations/    # Migrações do banco
├── accounts/          # App de contas bancárias
│   ├── models.py      # Modelo Account
│   ├── views.py       # CRUD de contas
│   ├── admin.py       # Admin de contas
│   └── migrations/    # Migrações do banco
├── categories/        # App de categorias
│   ├── models.py      # Modelo Category
│   ├── views.py       # CRUD de categorias
│   ├── admin.py       # Admin de categorias
│   └── migrations/    # Migrações do banco
├── transactions/      # App de transações
│   ├── models.py      # Modelo Transaction
│   ├── views.py       # CRUD de transações
│   ├── admin.py       # Admin de transações
│   └── migrations/    # Migrações do banco
├── docs/              # Documentação do projeto
├── requirements.txt   # Dependências Python
├── manage.py          # CLI Django
├── db.sqlite3         # Banco de dados SQLite
└── PRD.md             # Product Requirement Document
```

## Apps Django

O projeto segue o padrão Django de separação em apps, cada um com responsabilidade única:

### 1. core
App principal com configurações globais:
- Settings do Django
- URLs principais
- Configurações WSGI/ASGI

### 2. users
Responsável por usuários e autenticação:
- Modelo de usuário customizado
- Views de login, logout, cadastro
- Recuperação de senha

### 3. profiles
Gerenciamento de perfis de usuários:
- Dados complementares do usuário
- Preferências
- Avatar e biografia

### 4. accounts
Gerenciamento de contas bancárias:
- CRUD de contas
- Cálculo de saldos
- Tipos de conta (corrente, poupança, etc)

### 5. categories
Gerenciamento de categorias de transações:
- CRUD de categorias
- Categorias padrão e customizadas
- Tipos (receita/despesa)

### 6. transactions
Gerenciamento de transações financeiras:
- CRUD de transações
- Filtros por período, categoria, conta
- Atualização de saldos

## Princípios Arquiteturais

### Separação de Responsabilidades
Cada app tem uma responsabilidade única e bem definida, facilitando manutenção e escalabilidade.

### DRY (Don't Repeat Yourself)
Código reutilizável através de:
- Base models com campos comuns
- Mixins para funcionalidades compartilhadas
- Template inheritance

### KISS (Keep It Simple, Stupid)
Código simples e direto, evitando over-engineering:
- SQLite para desenvolvimento
- Django templates ao invés de frameworks JS complexos
- Vanilla JS quando necessário

### Escalabilidade
Arquitetura preparada para crescimento:
- Apps independentes podem ser migrados para microsserviços
- Design system reutilizável
- Estrutura de banco de dados normalizada

## Fluxo de Dados

```
User Request → URLs → Views → Models → Database
                        ↓
                   Templates → Response
```

### 1. Request
Usuário faz requisição HTTP

### 2. URL Routing
`urls.py` mapeia URL para view correspondente

### 3. View Processing
View processa requisição:
- Valida dados
- Interage com models
- Prepara contexto para template

### 4. Model Layer
Models interagem com banco de dados:
- Queries ORM
- Validações de dados
- Regras de negócio

### 5. Template Rendering
Template recebe contexto e renderiza HTML

### 6. Response
Response HTTP é enviada ao usuário

## Autenticação e Autorização

- Utiliza Django Authentication System
- Sessões gerenciadas por cookies
- CSRF protection em todos os formulários
- Passwords hasheados com algoritmo padrão Django

## Integrações

O projeto é standalone e não possui integrações externas no MVP:
- Sem APIs de terceiros
- Sem integrações bancárias
- Foco em controle manual de finanças
