# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Finanpy is a personal finance management system built with Django, focused on simplicity, usability, and efficiency. It's a standalone web application for tracking income, expenses, and bank accounts with a modern dark theme UI using TailwindCSS.

**Key Principles:**
- KISS (Keep It Simple, Stupid) - Avoid over-engineering
- DRY (Don't Repeat Yourself) - Reusable components
- PEP 8 strict compliance
- Use single quotes consistently for strings
- No external banking integrations (standalone system)

## Commands

### Development Server
```bash
# Start development server
python manage.py runserver

# Start on specific port
python manage.py runserver 8080
```

### Database Operations
```bash
# Create migrations after model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# View SQL for a migration
python manage.py sqlmigrate <app_name> <migration_number>

# Reset database
python manage.py flush

# Create superuser for admin access
python manage.py createsuperuser
```

### Testing
```bash
# Run all tests
python manage.py test

# Run tests for specific app
python manage.py test <app_name>

# Run specific test class
python manage.py test <app_name>.tests.<TestClassName>
```

### Django Shell
```bash
# Open Django shell for debugging/testing queries
python manage.py shell
```

### Data Management
```bash
# Export all data (backup)
python manage.py dumpdata > backup.json

# Export specific app data
python manage.py dumpdata <app_name> > <app_name>.json

# Import data
python manage.py loaddata backup.json
```

### System Checks
```bash
# Check for issues
python manage.py check

# List all migrations and their status
python manage.py showmigrations
```

## Architecture

### App Structure

The project follows Django's app-based architecture with single responsibility principle:

```
core/          - Global settings, URLs, WSGI/ASGI config
users/         - User authentication (login, logout, registration, password recovery)
profiles/      - User profiles (extended user data, preferences, avatar)
accounts/      - Bank accounts (checking, savings, cash, credit cards)
categories/    - Transaction categories (income/expense classification)
transactions/  - Financial transactions (income/expense records)
```

### Data Flow & Relationships

**Critical Business Logic:**
- `Transaction` creation/update/delete MUST update `Account.current_balance`
  - Income: adds to balance
  - Expense: subtracts from balance
- `Profile` is auto-created via Django signal when `User` is created
- `Category` cannot be deleted if it has associated transactions (PROTECT constraint)
- Default categories are created for new users automatically

**Key Relationships:**
- `User` 1:1 `Profile` (CASCADE delete)
- `User` 1:N `Account` (CASCADE delete)
- `User` 1:N `Category` (CASCADE delete)
- `Account` 1:N `Transaction` (CASCADE delete)
- `Category` 1:N `Transaction` (PROTECT delete)

### Request Flow
```
User Request → URLs (core/urls.py) → View → Model → Database
                                        ↓
                                    Template → Response
```

## Coding Standards

### Critical Rules

**Strings:** Always use single quotes (`'text'`), double quotes only when string contains single quotes (`"He said 'hi'"`)

**Line Length:** Maximum 79 characters per line

**Indentation:** 4 spaces (never tabs)

**Imports Order:**
1. Standard library
2. Third-party (Django, etc)
3. Local imports

**Docstrings:** Required for all functions, classes, and modules using Google Style format

### Model Conventions

**Field Order in Models:**
1. Required fields
2. Optional fields
3. Relationships (ForeignKey, etc)
4. Timestamps (created_at, updated_at)

**Required Model Elements:**
```python
class MyModel(models.Model):
    # fields...

    class Meta:
        verbose_name = 'Display Name'
        verbose_name_plural = 'Display Names'
        ordering = ['-created_at']

    def __str__(self):
        return self.name
```

### Query Optimization

**Always use:**
- `select_related()` for ForeignKey/OneToOne (single query)
- `prefetch_related()` for reverse ForeignKey/ManyToMany
- `only()` to select specific fields
- `defer()` to exclude heavy fields

**Example:**
```python
# Good - prevents N+1 queries
accounts = Account.objects.select_related('user').all()

# Bad - causes N+1
accounts = Account.objects.all()
for account in accounts:
    print(account.user.name)  # Extra query per iteration
```

## Frontend (Django Templates + TailwindCSS)

### Design System Colors (Dark Theme)

**Backgrounds:**
- Primary: `bg-slate-900`
- Cards: `bg-slate-800`
- Hover: `bg-slate-700`

**Borders:** `border-slate-700`

**Text:**
- Primary: `text-slate-100`
- Secondary: `text-slate-300`
- Muted: `text-slate-400`

**Buttons:**
- Primary: `bg-gradient-to-r from-indigo-500 to-purple-600`
- Secondary: `bg-slate-700`
- Success: `bg-green-600`
- Danger: `bg-red-600`

### Form Pattern
```html
<form class="space-y-6 bg-slate-800 rounded-xl shadow-xl p-8 border border-slate-700">
    {% csrf_token %}
    <div>
        <label class="block text-sm font-medium text-slate-300 mb-2">
            Field Label
        </label>
        <input type="text" class="w-full px-4 py-3 bg-slate-900 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
    </div>
</form>
```

## Security

- CSRF tokens required on all forms: `{% csrf_token %}`
- Never commit `.env`, `db.sqlite3`, or sensitive data
- Passwords auto-hashed by Django auth system
- Use Django validators for user input
- Keep `DEBUG = False` in production
- Configure `ALLOWED_HOSTS` for production

## Documentation References

- **Full Documentation:** `docs/README.md` (comprehensive index)
- **Setup Guide:** `docs/SETUP.md` (environment setup, troubleshooting)
- **Architecture Details:** `docs/ARCHITECTURE.md` (detailed app descriptions)
- **Coding Standards:** `docs/CODING_STANDARDS.md` (complete PEP 8 guide, naming conventions)
- **Database Schema:** `docs/DATABASE_SCHEMA.md` (ER diagram, all tables, queries)
- **Design System:** `docs/DESIGN_SYSTEM.md` (complete UI components, colors, layouts)
- **Product Requirements:** `PRD.md` (all functional requirements, user stories)

## Key Account Types

When implementing `Account` model:
- `checking` - Conta Corrente
- `savings` - Conta Poupança
- `investment` - Investimentos
- `cash` - Dinheiro
- `credit` - Cartão de Crédito
- `other` - Outros

## Transaction Types

- `income` - Receita (adds to account balance)
- `expense` - Despesa (subtracts from account balance)

## Default Categories

**Income Categories:**
- Salário, Freelance, Investimentos, Outros

**Expense Categories:**
- Alimentação, Transporte, Moradia, Saúde, Educação, Lazer, Compras, Outros

These should be auto-created when a new user is registered.

## Admin Access

Django admin available at `/admin/` for data management and testing.
