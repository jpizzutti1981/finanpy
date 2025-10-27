# Guia de Configuração

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Python 3.10+**: [Download Python](https://www.python.org/downloads/)
- **pip**: Gerenciador de pacotes Python (incluído com Python)
- **Git**: [Download Git](https://git-scm.com/downloads)

### Verificando Instalação

```bash
python --version  # Deve retornar 3.10 ou superior
pip --version
git --version
```

---

## Instalação

### 1. Clone o Repositório

```bash
git clone <url-do-repositorio>
cd finanpy
```

### 2. Crie o Ambiente Virtual

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Verificação:**
Após ativar, você verá `(venv)` no início do prompt.

### 3. Instale as Dependências

```bash
pip install -r requirements.txt
```

**Dependências principais:**
- Django 5.2+
- asgiref
- sqlparse
- tzdata

### 4. Configure o Banco de Dados

```bash
python manage.py migrate
```

Este comando cria as tabelas necessárias no banco SQLite.

### 5. Crie um Superusuário

```bash
python manage.py createsuperuser
```

Você será solicitado a fornecer:
- Email
- Senha
- Confirmação de senha

### 6. Execute o Servidor de Desenvolvimento

```bash
python manage.py runserver
```

O servidor estará disponível em: http://127.0.0.1:8000/

---

## Estrutura Inicial

Após a configuração, sua estrutura será:

```
finanpy/
├── venv/              # Ambiente virtual (não versionar)
├── core/              # Configurações do projeto
├── users/             # App de usuários
├── profiles/          # App de perfis
├── accounts/          # App de contas
├── categories/        # App de categorias
├── transactions/      # App de transações
├── docs/              # Documentação
├── db.sqlite3         # Banco de dados (não versionar)
├── requirements.txt   # Dependências
├── manage.py          # CLI Django
└── PRD.md             # Product Requirements
```

---

## Acessando o Sistema

### Admin Django
- URL: http://127.0.0.1:8000/admin/
- Acesse com o superusuário criado anteriormente
- Interface para gerenciar dados do sistema

### Aplicação Principal
- URL: http://127.0.0.1:8000/
- Landing page e fluxos de autenticação
- Dashboard após login

---

## Comandos Úteis

### Gerenciamento do Servidor

```bash
# Iniciar servidor
python manage.py runserver

# Iniciar em porta específica
python manage.py runserver 8080

# Iniciar em IP específico
python manage.py runserver 0.0.0.0:8000
```

### Banco de Dados

```bash
# Criar migrations (após alterar models)
python manage.py makemigrations

# Aplicar migrations
python manage.py migrate

# Visualizar SQL de uma migration
python manage.py sqlmigrate accounts 0001

# Abrir shell do Django
python manage.py shell

# Resetar banco de dados
python manage.py flush
```

### Usuários

```bash
# Criar superusuário
python manage.py createsuperuser

# Alterar senha de usuário
python manage.py changepassword <email>
```

### Apps

```bash
# Criar novo app
python manage.py startapp nome_do_app
```

### Testes

```bash
# Rodar todos os testes
python manage.py test

# Rodar testes de um app específico
python manage.py test accounts

# Rodar teste específico
python manage.py test accounts.tests.AccountModelTest
```

### Dados

```bash
# Exportar dados (backup)
python manage.py dumpdata > backup.json

# Exportar dados de um app
python manage.py dumpdata accounts > accounts.json

# Importar dados
python manage.py loaddata backup.json
```

### Informações do Sistema

```bash
# Verificar problemas
python manage.py check

# Listar migrations
python manage.py showmigrations

# Ver configurações
python manage.py diffsettings
```

---

## Configurações de Desenvolvimento

### settings.py

As principais configurações estão em `core/settings.py`:

```python
# Debug mode (mudar para False em produção)
DEBUG = True

# Hosts permitidos
ALLOWED_HOSTS = []

# Banco de dados
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Timezone
TIME_ZONE = 'UTC'

# Idioma
LANGUAGE_CODE = 'en-us'
```

### Apps Instalados

Verifique que todos os apps estão em `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'accounts',
    'categories',
    'transactions',
    'profiles',
    'users',
]
```

---

## Troubleshooting

### Erro: "No module named django"

**Solução:** Certifique-se de que o ambiente virtual está ativado e as dependências foram instaladas.

```bash
pip install -r requirements.txt
```

### Erro: "Port already in use"

**Solução:** Use outra porta ou mate o processo na porta 8000.

```bash
python manage.py runserver 8080
```

### Erro: "CSRF verification failed"

**Solução:** Certifique-se de incluir `{% csrf_token %}` em todos os formulários.

### Erro: Migration conflicts

**Solução:** Resolva conflitos manualmente ou delete migrations e recrie.

```bash
python manage.py migrate --fake
```

### Banco de dados corrompido

**Solução:** Delete db.sqlite3 e recrie.

```bash
rm db.sqlite3  # Linux/Mac
del db.sqlite3  # Windows

python manage.py migrate
python manage.py createsuperuser
```

---

## Ambiente de Produção

### Checklist de Produção

Antes de fazer deploy:

- [ ] `DEBUG = False` em settings.py
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Use banco de dados robusto (PostgreSQL, MySQL)
- [ ] Configure `SECRET_KEY` segura
- [ ] Configure arquivos estáticos (collectstatic)
- [ ] Configure servidor WSGI (Gunicorn, uWSGI)
- [ ] Configure proxy reverso (Nginx, Apache)
- [ ] Configure HTTPS
- [ ] Configure backups automáticos
- [ ] Configure logs
- [ ] Configure monitoramento

### Variáveis de Ambiente

Crie arquivo `.env` para configurações sensíveis:

```bash
SECRET_KEY=sua-secret-key-segura
DEBUG=False
DATABASE_URL=postgresql://user:pass@localhost/dbname
ALLOWED_HOSTS=seudominio.com,www.seudominio.com
```

**IMPORTANTE:** Adicione `.env` ao `.gitignore`

---

## Git Ignore

Certifique-se de ter um `.gitignore` adequado:

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python

# Virtual Environment
venv/
env/
ENV/

# Django
*.log
db.sqlite3
media/

# IDE
.vscode/
.idea/
*.swp
*.swo

# Environment
.env
.env.local

# OS
.DS_Store
Thumbs.db
```

---

## Recursos Adicionais

### Documentação
- [Django Documentation](https://docs.djangoproject.com/)
- [Python Documentation](https://docs.python.org/3/)
- [PEP 8 Style Guide](https://pep8.org/)

### Ferramentas Recomendadas
- **VS Code**: Editor de código
- **DB Browser for SQLite**: Visualizar banco de dados
- **Postman**: Testar APIs (futuramente)
- **Git**: Controle de versão

### Extensões VS Code Recomendadas
- Python
- Django
- Pylance
- GitLens
- Better Comments

---

## Próximos Passos

Após configurar o ambiente:

1. Leia a documentação em `docs/`
2. Entenda a arquitetura em `docs/ARCHITECTURE.md`
3. Revise os padrões de código em `docs/CODING_STANDARDS.md`
4. Estude o schema do banco em `docs/DATABASE_SCHEMA.md`
5. Consulte o design system em `docs/DESIGN_SYSTEM.md`
6. Revise os requisitos no `PRD.md`

---

## Suporte

Em caso de dúvidas:
1. Consulte a documentação do projeto
2. Consulte a documentação oficial do Django
3. Entre em contato com o time de desenvolvimento
