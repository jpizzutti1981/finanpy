# PRD - Finanpy
## Product Requirement Document

**Versão:** 1.0  
**Data:** 27 de Outubro de 2025  
**Projeto:** Sistema de Gestão de Finanças Pessoais

---

## 1. Visão Geral

Finanpy é um sistema web de gestão de finanças pessoais desenvolvido em Python/Django, focado em simplicidade, usabilidade e eficiência. O projeto visa fornecer aos usuários uma ferramenta intuitiva para controlar suas receitas, despesas e contas bancárias de forma centralizada.

O sistema será desenvolvido como uma aplicação full-stack Django, utilizando Django Template Language para o frontend integrado com TailwindCSS, proporcionando uma experiência moderna e responsiva com design em tema escuro.

---

## 2. Sobre o Produto

### 2.1 Descrição

Finanpy é uma plataforma web para controle financeiro pessoal que permite aos usuários:

- Gerenciar múltiplas contas bancárias
- Registrar e categorizar transações financeiras (receitas e despesas)
- Visualizar relatórios e dashboards com informações consolidadas
- Manter um perfil personalizado com preferências do usuário

### 2.2 Diferenciais

- **Simplicidade**: Interface limpa e intuitiva, sem over-engineering
- **Design Moderno**: UI responsiva com gradientes e paleta harmônica em tema escuro
- **Privacidade**: Sistema standalone que não depende de integrações bancárias externas
- **Leveza**: Aplicação enxuta focada em funcionalidades essenciais

---

## 3. Propósito

O propósito do Finanpy é democratizar o controle financeiro pessoal, oferecendo uma ferramenta acessível, simples e eficiente para que qualquer pessoa possa:

- Ter visibilidade total sobre suas finanças
- Tomar decisões informadas baseadas em dados reais
- Desenvolver hábitos financeiros saudáveis
- Alcançar objetivos financeiros pessoais

---

## 4. Público Alvo

### 4.1 Perfil Primário

- **Idade**: 20-45 anos
- **Perfil**: Pessoas que buscam organizar suas finanças pessoais
- **Comportamento**: Usuários com conhecimento básico de tecnologia
- **Necessidade**: Controle simples e efetivo de receitas e despesas

### 4.2 Perfil Secundário

- Freelancers e autônomos
- Estudantes universitários
- Jovens profissionais iniciando vida financeira independente
- Pessoas em processo de educação financeira

---

## 5. Objetivos

### 5.1 Objetivos de Negócio

1. Desenvolver um MVP funcional em até 8 sprints
2. Criar uma base de usuários inicial de pelo menos 100 usuários nos primeiros 3 meses
3. Estabelecer uma plataforma escalável para futuras funcionalidades

### 5.2 Objetivos do Usuário

1. Cadastrar e acompanhar todas as transações financeiras em um único lugar
2. Visualizar o saldo consolidado de todas as contas
3. Categorizar gastos para análise de padrões de consumo
4. Acessar relatórios visuais simples sobre finanças pessoais

### 5.3 Objetivos Técnicos

1. Implementar arquitetura limpa e manutenível seguindo padrões Django
2. Garantir responsividade em dispositivos móveis e desktop
3. Manter código simples e seguindo PEP 8
4. Estabelecer design system consistente em todas as telas

---

## 6. Requisitos Funcionais

### 6.1 Módulo de Autenticação (Users)

**RF001**: O sistema deve permitir cadastro de novos usuários  
**RF002**: O sistema deve permitir login através de email e senha  
**RF003**: O sistema deve permitir recuperação de senha via email  
**RF004**: O sistema deve fazer logout de usuários autenticados  
**RF005**: O sistema deve redirecionar usuários autenticados para o dashboard

### 6.2 Módulo de Perfil (Profiles)

**RF006**: O sistema deve criar automaticamente um perfil ao cadastrar usuário  
**RF007**: O sistema deve permitir visualizar dados do perfil  
**RF008**: O sistema deve permitir editar informações do perfil  
**RF009**: O sistema deve armazenar preferências do usuário

### 6.3 Módulo de Contas (Accounts)

**RF010**: O sistema deve permitir criar contas bancárias  
**RF011**: O sistema deve permitir editar contas bancárias  
**RF012**: O sistema deve permitir excluir contas bancárias  
**RF013**: O sistema deve listar todas as contas do usuário  
**RF014**: O sistema deve calcular e exibir saldo de cada conta  
**RF015**: O sistema deve calcular e exibir saldo total consolidado

### 6.4 Módulo de Categorias (Categories)

**RF016**: O sistema deve permitir criar categorias personalizadas  
**RF017**: O sistema deve permitir editar categorias  
**RF018**: O sistema deve permitir excluir categorias (se não estiverem em uso)  
**RF019**: O sistema deve listar todas as categorias do usuário  
**RF020**: O sistema deve diferenciar categorias de receita e despesa  
**RF021**: O sistema deve fornecer categorias padrão pré-cadastradas

### 6.5 Módulo de Transações (Transactions)

**RF022**: O sistema deve permitir criar transações de receita  
**RF023**: O sistema deve permitir criar transações de despesa  
**RF024**: O sistema deve permitir editar transações  
**RF025**: O sistema deve permitir excluir transações  
**RF026**: O sistema deve listar todas as transações do usuário  
**RF027**: O sistema deve permitir filtrar transações por período  
**RF028**: O sistema deve permitir filtrar transações por categoria  
**RF029**: O sistema deve permitir filtrar transações por conta  
**RF030**: O sistema deve associar cada transação a uma conta específica  
**RF031**: O sistema deve atualizar saldo da conta ao criar/editar/excluir transação

### 6.6 Módulo de Dashboard

**RF032**: O sistema deve exibir resumo financeiro no dashboard  
**RF033**: O sistema deve exibir total de receitas do período  
**RF034**: O sistema deve exibir total de despesas do período  
**RF035**: O sistema deve exibir saldo consolidado de todas as contas  
**RF036**: O sistema deve exibir lista das últimas transações  
**RF037**: O sistema deve exibir gráfico de despesas por categoria  
**RF038**: O sistema deve permitir selecionar período de visualização

### 6.7 Módulo de Landing Page

**RF039**: O sistema deve exibir página pública de apresentação  
**RF040**: O sistema deve exibir botões de "Cadastre-se" e "Login"  
**RF041**: O sistema deve exibir informações sobre funcionalidades  
**RF042**: O sistema deve ter design atrativo e profissional

### 6.8 Flowchart de Fluxos de UX

```mermaid
flowchart TD
    Start([Usuário acessa o sistema]) --> Landing[Landing Page]
    
    Landing --> Choice{Usuário tem conta?}
    Choice -->|Não| Register[Página de Cadastro]
    Choice -->|Sim| Login[Página de Login]
    
    Register --> FillRegister[Preenche formulário<br/>email, senha, nome]
    FillRegister --> SubmitRegister[Submete cadastro]
    SubmitRegister --> CreateProfile[Sistema cria perfil automaticamente]
    CreateProfile --> RedirectDash1[Redireciona para Dashboard]
    
    Login --> FillLogin[Preenche email e senha]
    FillLogin --> ValidateLogin{Credenciais<br/>válidas?}
    ValidateLogin -->|Não| LoginError[Exibe erro]
    LoginError --> Login
    ValidateLogin -->|Sim| RedirectDash2[Redireciona para Dashboard]
    
    RedirectDash1 --> Dashboard[Dashboard Principal]
    RedirectDash2 --> Dashboard
    
    Dashboard --> DashActions{Ação do usuário}
    
    DashActions -->|Ver transações| TransList[Lista de Transações]
    DashActions -->|Ver contas| AccList[Lista de Contas]
    DashActions -->|Ver categorias| CatList[Lista de Categorias]
    DashActions -->|Ver perfil| Profile[Perfil do Usuário]
    
    TransList --> TransActions{Ação}
    TransActions -->|Nova| CreateTrans[Criar Transação]
    TransActions -->|Editar| EditTrans[Editar Transação]
    TransActions -->|Excluir| DeleteTrans[Excluir Transação]
    TransActions -->|Filtrar| FilterTrans[Filtrar Transações]
    
    CreateTrans --> TransForm[Formulário de Transação<br/>tipo, valor, data, conta, categoria]
    TransForm --> SaveTrans[Salvar Transação]
    SaveTrans --> UpdateBalance[Atualizar Saldo da Conta]
    UpdateBalance --> TransList
    
    EditTrans --> TransForm
    DeleteTrans --> ConfirmDelete{Confirmar?}
    ConfirmDelete -->|Sim| UpdateBalance
    ConfirmDelete -->|Não| TransList
    
    FilterTrans --> ApplyFilters[Aplica filtros<br/>período, categoria, conta]
    ApplyFilters --> TransList
    
    AccList --> AccActions{Ação}
    AccActions -->|Nova| CreateAcc[Criar Conta]
    AccActions -->|Editar| EditAcc[Editar Conta]
    AccActions -->|Excluir| DeleteAcc[Excluir Conta]
    
    CreateAcc --> AccForm[Formulário de Conta<br/>nome, tipo, saldo inicial]
    AccForm --> SaveAcc[Salvar Conta]
    SaveAcc --> AccList
    
    EditAcc --> AccForm
    DeleteAcc --> ConfirmDeleteAcc{Confirmar?}
    ConfirmDeleteAcc -->|Sim| AccList
    ConfirmDeleteAcc -->|Não| AccList
    
    CatList --> CatActions{Ação}
    CatActions -->|Nova| CreateCat[Criar Categoria]
    CatActions -->|Editar| EditCat[Editar Categoria]
    CatActions -->|Excluir| DeleteCat[Excluir Categoria]
    
    CreateCat --> CatForm[Formulário de Categoria<br/>nome, tipo, cor]
    CatForm --> SaveCat[Salvar Categoria]
    SaveCat --> CatList
    
    EditCat --> CatForm
    DeleteCat --> CheckUsage{Categoria<br/>em uso?}
    CheckUsage -->|Sim| ErrorMsg[Exibe erro: não pode excluir]
    ErrorMsg --> CatList
    CheckUsage -->|Não| CatList
    
    Profile --> ProfileActions{Ação}
    ProfileActions -->|Editar| EditProfile[Editar Perfil]
    ProfileActions -->|Logout| Logout[Fazer Logout]
    
    EditProfile --> ProfileForm[Formulário de Perfil<br/>nome, foto, preferências]
    ProfileForm --> SaveProfile[Salvar Perfil]
    SaveProfile --> Profile
    
    Logout --> Landing
    
    Dashboard --> Logout
    TransList --> Dashboard
    AccList --> Dashboard
    CatList --> Dashboard
    Profile --> Dashboard
    
    style Start fill:#4f46e5
    style Dashboard fill:#10b981
    style Landing fill:#3b82f6
    style CreateTrans fill:#8b5cf6
    style CreateAcc fill:#8b5cf6
    style CreateCat fill:#8b5cf6
    style Logout fill:#ef4444
```

---

## 7. Requisitos Não-Funcionais

### 7.1 Usabilidade

**RNF001**: A interface deve ser intuitiva e não necessitar treinamento  
**RNF002**: As ações principais devem estar acessíveis em no máximo 3 cliques  
**RNF003**: O sistema deve fornecer feedback visual para todas as ações do usuário  
**RNF004**: Mensagens de erro devem ser claras e orientar o usuário

### 7.2 Performance

**RNF005**: O tempo de carregamento de páginas não deve exceder 2 segundos  
**RNF006**: O dashboard deve carregar em menos de 1 segundo  
**RNF007**: Listagens devem implementar paginação para mais de 50 registros

### 7.3 Responsividade

**RNF008**: O sistema deve ser 100% responsivo em dispositivos mobile (320px+)  
**RNF009**: O sistema deve ser otimizado para tablets (768px+)  
**RNF010**: O sistema deve funcionar perfeitamente em desktop (1024px+)

### 7.4 Segurança

**RNF011**: Senhas devem ser armazenadas com hash seguro (Django padrão)  
**RNF012**: Formulários devem implementar proteção CSRF  
**RNF013**: Sessões devem expirar após período de inatividade  
**RNF014**: Dados sensíveis não devem ser logados

### 7.5 Compatibilidade

**RNF015**: O sistema deve funcionar nos navegadores: Chrome, Firefox, Safari, Edge  
**RNF016**: O sistema deve funcionar em versões atuais dos navegadores (últimos 2 anos)

### 7.6 Manutenibilidade

**RNF017**: O código deve seguir rigorosamente PEP 8  
**RNF018**: Todas as funções e classes devem ter docstrings  
**RNF019**: O código deve usar aspas simples consistentemente  
**RNF020**: A arquitetura deve separar responsabilidades em apps Django distintos

### 7.7 Escalabilidade

**RNF021**: A arquitetura deve permitir fácil adição de novos módulos  
**RNF022**: O design system deve ser reutilizável em novas telas  
**RNF023**: O banco de dados deve suportar crescimento de usuários sem refatoração

---

## 8. Arquitetura Técnica

### 8.1 Stack Tecnológico

#### Backend
- **Linguagem**: Python 3.10+
- **Framework**: Django 5.0+
- **Autenticação**: Django Authentication System
- **Banco de Dados**: SQLite (padrão Django)

#### Frontend
- **Template Engine**: Django Template Language (DTL)
- **CSS Framework**: TailwindCSS 3.4+
- **JavaScript**: Vanilla JS (mínimo necessário)

#### Infraestrutura
- **Servidor de Desenvolvimento**: Django Development Server
- **Ambiente Virtual**: venv ou virtualenv

### 8.2 Estrutura de Aplicações Django

```
finanpy/
├── core/          # Configurações globais do projeto
├── users/         # Usuários e autenticação
├── profiles/      # Perfis de usuários
├── accounts/      # Contas bancárias
├── categories/    # Categorias de transações
└── transactions/  # Transações financeiras
```

### 8.3 Estrutura de Dados (Database Schema)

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

### 8.4 Relacionamentos e Regras de Negócio

#### User ↔ Profile (1:1)
- Cada usuário tem exatamente um perfil
- Perfil é criado automaticamente ao cadastrar usuário (via signal)

#### User ↔ Account (1:N)
- Um usuário pode ter múltiplas contas
- Uma conta pertence a apenas um usuário
- Ao excluir usuário, suas contas são excluídas (CASCADE)

#### User ↔ Category (1:N)
- Um usuário pode criar múltiplas categorias personalizadas
- Categorias padrão são associadas ao criar usuário
- Categorias não podem ser excluídas se tiverem transações associadas

#### Account ↔ Transaction (1:N)
- Uma conta pode ter múltiplas transações
- Uma transação pertence a apenas uma conta
- Ao criar/editar/excluir transação, o saldo da conta é atualizado

#### Category ↔ Transaction (1:N)
- Uma categoria pode ter múltiplas transações
- Uma transação pertence a apenas uma categoria
- Categoria é obrigatória para toda transação

---

## 9. Design System

### 9.1 Paleta de Cores

#### Cores Primárias
```css
/* Gradiente Principal */
--gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%)
--gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%)
--gradient-success: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)

/* Cores de Destaque */
--primary: #667eea       /* Indigo/Purple */
--primary-dark: #5568d3
--primary-light: #7e8ff0

--secondary: #764ba2     /* Purple */
--secondary-dark: #633d8a
--secondary-light: #8a5fb5

--accent: #f5576c        /* Coral/Pink */
--accent-dark: #e04455
--accent-light: #f77283
```

#### Cores de Fundo (Dark Theme)
```css
/* Backgrounds */
--bg-primary: #0f172a      /* Slate-900 */
--bg-secondary: #1e293b    /* Slate-800 */
--bg-tertiary: #334155     /* Slate-700 */
--bg-card: #1e293b         /* Slate-800 */
--bg-hover: #334155        /* Slate-700 */

/* Borders */
--border: #334155          /* Slate-700 */
--border-light: #475569    /* Slate-600 */
```

#### Cores de Texto
```css
--text-primary: #f1f5f9    /* Slate-100 */
--text-secondary: #cbd5e1  /* Slate-300 */
--text-muted: #94a3b8      /* Slate-400 */
--text-disabled: #64748b   /* Slate-500 */
```

#### Cores Semânticas
```css
--success: #10b981         /* Green-500 */
--success-bg: #064e3b      /* Green-900 */

--warning: #f59e0b         /* Amber-500 */
--warning-bg: #78350f      /* Amber-900 */

--error: #ef4444           /* Red-500 */
--error-bg: #7f1d1d        /* Red-900 */

--info: #3b82f6            /* Blue-500 */
--info-bg: #1e3a8a         /* Blue-900 */
```

### 9.2 Tipografia

```css
/* Fonte Principal */
font-family: 'Inter', system-ui, -apple-system, sans-serif

/* Tamanhos */
--text-xs: 0.75rem     /* 12px */
--text-sm: 0.875rem    /* 14px */
--text-base: 1rem      /* 16px */
--text-lg: 1.125rem    /* 18px */
--text-xl: 1.25rem     /* 20px */
--text-2xl: 1.5rem     /* 24px */
--text-3xl: 1.875rem   /* 30px */
--text-4xl: 2.25rem    /* 36px */

/* Pesos */
--font-light: 300
--font-normal: 400
--font-medium: 500
--font-semibold: 600
--font-bold: 700
```

### 9.3 Componentes TailwindCSS

#### Botão Primário
```html
<button class="px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 text-white font-medium rounded-lg shadow-lg hover:shadow-xl hover:from-indigo-600 hover:to-purple-700 transform hover:scale-105 transition duration-200">
    Botão Primário
</button>
```

#### Botão Secundário
```html
<button class="px-6 py-3 bg-slate-700 text-slate-100 font-medium rounded-lg border border-slate-600 hover:bg-slate-600 transition duration-200">
    Botão Secundário
</button>
```

#### Botão de Sucesso
```html
<button class="px-6 py-3 bg-green-600 text-white font-medium rounded-lg hover:bg-green-700 transition duration-200">
    Salvar
</button>
```

#### Botão de Perigo
```html
<button class="px-6 py-3 bg-red-600 text-white font-medium rounded-lg hover:bg-red-700 transition duration-200">
    Excluir
</button>
```

#### Input de Texto
```html
<input type="text" class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent placeholder-slate-500" placeholder="Digite aqui...">
```

#### Select/Dropdown
```html
<select class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent">
    <option>Selecione uma opção</option>
</select>
```

#### Textarea
```html
<textarea class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent placeholder-slate-500 resize-none" rows="4" placeholder="Digite aqui..."></textarea>
```

#### Card
```html
<div class="bg-slate-800 rounded-xl shadow-xl p-6 border border-slate-700">
    <h3 class="text-xl font-semibold text-slate-100 mb-4">Título do Card</h3>
    <p class="text-slate-300">Conteúdo do card</p>
</div>
```

#### Card com Gradiente
```html
<div class="bg-gradient-to-br from-indigo-500 to-purple-600 rounded-xl shadow-xl p-6">
    <h3 class="text-xl font-semibold text-white mb-2">Título</h3>
    <p class="text-white/90">Conteúdo</p>
</div>
```

#### Formulário Completo
```html
<form class="space-y-6 bg-slate-800 rounded-xl shadow-xl p-8 border border-slate-700">
    <div>
        <label class="block text-sm font-medium text-slate-300 mb-2">
            Label do Campo
        </label>
        <input type="text" class="w-full px-4 py-3 bg-slate-900 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
    </div>
    
    <div class="flex gap-4">
        <button type="submit" class="flex-1 px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 text-white font-medium rounded-lg hover:from-indigo-600 hover:to-purple-700 transition">
            Salvar
        </button>
        <button type="button" class="px-6 py-3 bg-slate-700 text-slate-100 rounded-lg hover:bg-slate-600 transition">
            Cancelar
        </button>
    </div>
</form>
```

#### Alert de Sucesso
```html
<div class="bg-green-900/50 border border-green-700 text-green-100 px-4 py-3 rounded-lg flex items-center gap-3">
    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
    </svg>
    <span>Operação realizada com sucesso!</span>
</div>
```

#### Alert de Erro
```html
<div class="bg-red-900/50 border border-red-700 text-red-100 px-4 py-3 rounded-lg flex items-center gap-3">
    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd"/>
    </svg>
    <span>Erro ao processar a operação</span>
</div>
```

#### Tabela
```html
<div class="overflow-x-auto">
    <table class="w-full">
        <thead class="bg-slate-700">
            <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Coluna 1
                </th>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Coluna 2
                </th>
            </tr>
        </thead>
        <tbody class="bg-slate-800 divide-y divide-slate-700">
            <tr class="hover:bg-slate-700 transition">
                <td class="px-6 py-4 text-sm text-slate-100">Dado 1</td>
                <td class="px-6 py-4 text-sm text-slate-100">Dado 2</td>
            </tr>
        </tbody>
    </table>
</div>
```

#### Badge
```html
<!-- Badge de Receita -->
<span class="px-3 py-1 bg-green-900/50 text-green-400 text-xs font-medium rounded-full">
    Receita
</span>

<!-- Badge de Despesa -->
<span class="px-3 py-1 bg-red-900/50 text-red-400 text-xs font-medium rounded-full">
    Despesa
</span>
```

### 9.4 Layout Base

#### Estrutura de Navbar
```html
<nav class="bg-slate-800 border-b border-slate-700 shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
            <div class="flex items-center">
                <h1 class="text-2xl font-bold bg-gradient-to-r from-indigo-400 to-purple-500 bg-clip-text text-transparent">
                    Finanpy
                </h1>
            </div>
            <div class="flex items-center gap-4">
                <a href="#" class="text-slate-300 hover:text-white transition">Dashboard</a>
                <a href="#" class="text-slate-300 hover:text-white transition">Transações</a>
                <a href="#" class="text-slate-300 hover:text-white transition">Contas</a>
                <a href="#" class="text-slate-300 hover:text-white transition">Perfil</a>
            </div>
        </div>
    </div>
</nav>
```

#### Container Principal
```html
<main class="min-h-screen bg-slate-900 py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- Conteúdo -->
    </div>
</main>
```

#### Grid Responsivo
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <!-- Cards -->
</div>
```

---

## 10. User Stories

### Épico 1: Autenticação e Gestão de Usuários

#### US001: Cadastro de Novo Usuário
**Como** visitante do site  
**Quero** criar uma conta no sistema  
**Para** começar a gerenciar minhas finanças

**Critérios de Aceite:**
- [ ] Deve haver um formulário de cadastro com campos: nome, email e senha
- [ ] Email deve ser único no sistema
- [ ] Senha deve ter no mínimo 8 caracteres
- [ ] Sistema deve validar formato de email
- [ ] Após cadastro bem-sucedido, usuário é redirecionado para dashboard
- [ ] Sistema cria automaticamente um perfil para o usuário
- [ ] Sistema exibe mensagem de sucesso após cadastro

#### US002: Login de Usuário
**Como** usuário cadastrado  
**Quero** fazer login com meu email e senha  
**Para** acessar minha conta

**Critérios de Aceite:**
- [ ] Deve haver um formulário de login com email e senha
- [ ] Sistema valida credenciais antes de permitir acesso
- [ ] Credenciais inválidas exibem mensagem de erro clara
- [ ] Login bem-sucedido redireciona para dashboard
- [ ] Sistema mantém sessão ativa do usuário

#### US003: Recuperação de Senha
**Como** usuário que esqueceu a senha  
**Quero** recuperar meu acesso  
**Para** voltar a usar o sistema

**Critérios de Aceite:**
- [ ] Deve haver link "Esqueci minha senha" na tela de login
- [ ] Sistema envia email com link de redefinição
- [ ] Link de redefinição expira em 24 horas
- [ ] Usuário pode definir nova senha através do link
- [ ] Após redefinir, usuário pode fazer login com nova senha

#### US004: Logout
**Como** usuário logado  
**Quero** sair da minha conta  
**Para** encerrar minha sessão

**Critérios de Aceite:**
- [ ] Deve haver botão de logout visível em todas as páginas
- [ ] Ao clicar em logout, sessão é encerrada
- [ ] Usuário é redirecionado para landing page
- [ ] Após logout, usuário não pode acessar páginas protegidas

### Épico 2: Gestão de Perfil

#### US005: Visualizar Perfil
**Como** usuário logado  
**Quero** visualizar meus dados de perfil  
**Para** conferir minhas informações

**Critérios de Aceite:**
- [ ] Deve haver página dedicada ao perfil
- [ ] Exibe nome, email, telefone e foto
- [ ] Exibe data de cadastro
- [ ] Interface organizada e fácil de ler

#### US006: Editar Perfil
**Como** usuário logado  
**Quero** editar meus dados de perfil  
**Para** manter informações atualizadas

**Critérios de Aceite:**
- [ ] Deve haver formulário de edição de perfil
- [ ] Posso editar: nome, telefone, foto e bio
- [ ] Alterações são salvas ao submeter formulário
- [ ] Sistema exibe mensagem de confirmação
- [ ] Email não pode ser editado (requer funcionalidade separada)

### Épico 3: Gestão de Contas Bancárias

#### US007: Criar Conta Bancária
**Como** usuário logado  
**Quero** cadastrar uma nova conta bancária  
**Para** começar a registrar transações nela

**Critérios de Aceite:**
- [ ] Deve haver formulário para criar conta
- [ ] Campos obrigatórios: nome, tipo, saldo inicial
- [ ] Tipos disponíveis: Conta Corrente, Poupança, Carteira, Investimentos
- [ ] Saldo inicial pode ser zero ou positivo
- [ ] Ao criar, conta aparece na lista de contas
- [ ] Sistema exibe mensagem de sucesso

#### US008: Listar Contas
**Como** usuário logado  
**Quero** ver todas as minhas contas cadastradas  
**Para** ter visão geral do patrimônio

**Critérios de Aceite:**
- [ ] Deve haver página com lista de todas as contas
- [ ] Cada conta exibe: nome, tipo, saldo atual
- [ ] Lista mostra saldo total consolidado no topo
- [ ] Cada item tem botões de editar e excluir
- [ ] Lista é ordenada por data de criação (mais recente primeiro)

#### US009: Editar Conta
**Como** usuário logado  
**Quero** editar dados de uma conta  
**Para** corrigir ou atualizar informações

**Critérios de Aceite:**
- [ ] Ao clicar em editar, abre formulário preenchido
- [ ] Posso editar: nome e tipo
- [ ] Saldo não pode ser editado diretamente
- [ ] Alterações são salvas ao submeter
- [ ] Sistema exibe mensagem de confirmação

#### US010: Excluir Conta
**Como** usuário logado  
**Quero** excluir uma conta  
**Para** remover contas que não uso mais

**Critérios de Aceite:**
- [ ] Ao clicar em excluir, sistema pede confirmação
- [ ] Se conta tem transações, exibe aviso
- [ ] Exclusão remove conta e todas suas transações
- [ ] Sistema exibe mensagem de confirmação
- [ ] Não é possível excluir se houver transações (implementar validação)

### Épico 4: Gestão de Categorias

#### US011: Visualizar Categorias Padrão
**Como** novo usuário  
**Quero** ter categorias pré-cadastradas  
**Para** começar a usar sem configuração inicial

**Critérios de Aceite:**
- [ ] Sistema cria categorias padrão ao criar usuário
- [ ] Categorias de receita: Salário, Freelance, Investimentos, Outros
- [ ] Categorias de despesa: Alimentação, Transporte, Moradia, Saúde, Lazer, Educação, Outros
- [ ] Cada categoria tem cor e ícone padrão
- [ ] Categorias padrão não podem ser excluídas

#### US012: Criar Categoria Personalizada
**Como** usuário logado  
**Quero** criar categorias personalizadas  
**Para** organizar transações conforme minha necessidade

**Critérios de Aceite:**
- [ ] Deve haver formulário para criar categoria
- [ ] Campos obrigatórios: nome, tipo (receita/despesa)
- [ ] Posso escolher cor da categoria
- [ ] Categoria criada aparece na lista
- [ ] Sistema exibe mensagem de sucesso

#### US013: Editar Categoria
**Como** usuário logado  
**Quero** editar uma categoria  
**Para** ajustar nome ou aparência

**Critérios de Aceite:**
- [ ] Posso editar nome e cor
- [ ] Não posso alterar tipo (receita/despesa)
- [ ] Alterações refletem em todas as transações
- [ ] Sistema exibe mensagem de confirmação

#### US014: Excluir Categoria
**Como** usuário logado  
**Quero** excluir categoria que não uso  
**Para** manter lista organizada

**Critérios de Aceite:**
- [ ] Só posso excluir se categoria não tiver transações
- [ ] Se tiver transações, sistema exibe erro explicativo
- [ ] Categorias padrão não podem ser excluídas
- [ ] Confirmação antes de excluir

### Épico 5: Gestão de Transações

#### US015: Criar Transação de Receita
**Como** usuário logado  
**Quero** registrar uma receita  
**Para** contabilizar entrada de dinheiro

**Critérios de Aceite:**
- [ ] Deve haver formulário para criar transação
- [ ] Campos obrigatórios: tipo (receita), valor, data, conta, categoria
- [ ] Campo opcional: descrição
- [ ] Valor deve ser positivo
- [ ] Ao salvar, saldo da conta aumenta
- [ ] Sistema exibe mensagem de sucesso

#### US016: Criar Transação de Despesa
**Como** usuário logado  
**Quero** registrar uma despesa  
**Para** contabilizar saída de dinheiro

**Critérios de Aceite:**
- [ ] Campos obrigatórios: tipo (despesa), valor, data, conta, categoria
- [ ] Campo opcional: descrição
- [ ] Valor deve ser positivo
- [ ] Ao salvar, saldo da conta diminui
- [ ] Sistema valida se há saldo suficiente
- [ ] Sistema exibe mensagem de sucesso

#### US017: Listar Transações
**Como** usuário logado  
**Quero** ver todas as minhas transações  
**Para** acompanhar movimentações financeiras

**Critérios de Aceite:**
- [ ] Deve haver página com lista de transações
- [ ] Cada item exibe: data, descrição, categoria, conta, valor
- [ ] Receitas e despesas têm cores diferentes
- [ ] Lista é paginada (20 por página)
- [ ] Ordenação por data (mais recente primeiro)
- [ ] Cada item tem botões de editar e excluir

#### US018: Filtrar Transações
**Como** usuário logado  
**Quero** filtrar transações  
**Para** encontrar movimentações específicas

**Critérios de Aceite:**
- [ ] Posso filtrar por período (data inicial e final)
- [ ] Posso filtrar por tipo (receita/despesa)
- [ ] Posso filtrar por categoria
- [ ] Posso filtrar por conta
- [ ] Posso combinar múltiplos filtros
- [ ] Filtros podem ser limpos

#### US019: Editar Transação
**Como** usuário logado  
**Quero** editar uma transação  
**Para** corrigir informações incorretas

**Critérios de Aceite:**
- [ ] Ao clicar em editar, abre formulário preenchido
- [ ] Posso alterar todos os campos
- [ ] Sistema recalcula saldo ao alterar valor
- [ ] Se mudar de conta, saldos são atualizados
- [ ] Sistema exibe mensagem de confirmação

#### US020: Excluir Transação
**Como** usuário logado  
**Quero** excluir uma transação  
**Para** remover registros incorretos

**Critérios de Aceite:**
- [ ] Ao clicar em excluir, sistema pede confirmação
- [ ] Exclusão ajusta saldo da conta
- [ ] Sistema exibe mensagem de confirmação

### Épico 6: Dashboard e Relatórios

#### US021: Visualizar Dashboard
**Como** usuário logado  
**Quero** ver resumo das minhas finanças  
**Para** ter visão geral rápida

**Critérios de Aceite:**
- [ ] Dashboard exibe total de receitas do mês
- [ ] Dashboard exibe total de despesas do mês
- [ ] Dashboard exibe saldo consolidado de todas as contas
- [ ] Dashboard exibe balanço do mês (receitas - despesas)
- [ ] Dashboard exibe últimas 5 transações
- [ ] Dashboard exibe gráfico de despesas por categoria
- [ ] Interface visualmente atrativa com cards coloridos

#### US022: Selecionar Período no Dashboard
**Como** usuário logado  
**Quero** escolher período de visualização  
**Para** ver dados de meses específicos

**Critérios de Aceite:**
- [ ] Deve haver seletor de período
- [ ] Opções: Mês atual, Último mês, Últimos 3 meses, Últimos 6 meses, Ano atual
- [ ] Ao mudar período, dados são atualizados
- [ ] Gráficos refletem período selecionado

### Épico 7: Landing Page

#### US023: Visualizar Landing Page
**Como** visitante  
**Quero** ver informações sobre o sistema  
**Para** decidir se quero me cadastrar

**Critérios de Aceite:**
- [ ] Landing page é acessível sem login
- [ ] Exibe nome e logo do sistema
- [ ] Exibe slogan/chamada atrativa
- [ ] Lista principais funcionalidades
- [ ] Tem botões visíveis de "Cadastre-se" e "Login"
- [ ] Design moderno e profissional
- [ ] Responsiva em todos os dispositivos

---

## 11. Métricas de Sucesso

### 11.1 KPIs de Produto

**KPI-P1**: Taxa de Conclusão de Cadastro
- **Métrica**: % de visitantes que completam cadastro
- **Meta**: ≥ 60%
- **Medição**: Google Analytics / Django metrics

**KPI-P2**: Taxa de Adoção de Funcionalidades
- **Métrica**: % de usuários que usam cada módulo
- **Meta**: ≥ 70% usam transações, ≥ 50% usam categorias personalizadas
- **Medição**: Database queries

**KPI-P3**: Frequência de Uso
- **Métrica**: Número médio de transações por usuário/mês
- **Meta**: ≥ 15 transações/mês
- **Medição**: Database aggregation

### 11.2 KPIs de Usuário

**KPI-U1**: Taxa de Retenção (7 dias)
- **Métrica**: % de usuários que voltam após 7 dias
- **Meta**: ≥ 40%
- **Medição**: Django session data

**KPI-U2**: Taxa de Retenção (30 dias)
- **Métrica**: % de usuários ativos após 30 dias
- **Meta**: ≥ 25%
- **Medição**: Django session data

**KPI-U3**: Tempo Médio de Sessão
- **Métrica**: Duração média de uso por sessão
- **Meta**: ≥ 5 minutos
- **Medição**: Google Analytics

**KPI-U4**: NPS (Net Promoter Score)
- **Métrica**: Satisfação e recomendação do usuário
- **Meta**: ≥ 50
- **Medição**: Pesquisa in-app (futura)

### 11.3 KPIs Técnicos

**KPI-T1**: Tempo de Carregamento
- **Métrica**: Tempo médio de carregamento de páginas
- **Meta**: ≤ 2 segundos
- **Medição**: Django Debug Toolbar / Lighthouse

**KPI-T2**: Taxa de Erro
- **Métrica**: % de requisições que resultam em erro
- **Meta**: ≤ 1%
- **Medição**: Django error logs

**KPI-T3**: Cobertura de Código (futuro)
- **Métrica**: % de código coberto por testes
- **Meta**: ≥ 80%
- **Medição**: Coverage.py

### 11.4 KPIs de Negócio

**KPI-B1**: Crescimento de Usuários
- **Métrica**: Número de novos cadastros por semana
- **Meta**: +10% semana sobre semana
- **Medição**: Database queries

**KPI-B2**: Custo por Usuário (CAC)
- **Métrica**: Custo de infraestrutura / número de usuários
- **Meta**: Próximo a zero (fase inicial)
- **Medição**: Planilha financeira

---

## 12. Riscos e Mitigações

### Risco 1: Complexidade Técnica Excessiva
**Probabilidade**: Média  
**Impacto**: Alto  
**Mitigação**: 
- Seguir princípio KISS (Keep It Simple, Stupid)
- Usar recursos nativos do Django sempre que possível
- Revisar código para identificar over-engineering
- Priorizar funcionalidades core antes de features secundárias

### Risco 2: Problemas de Performance com SQLite
**Probabilidade**: Baixa  
**Impacto**: Médio  
**Mitigação**:
- SQLite é adequado para milhares de usuários
- Implementar paginação em listagens
- Otimizar queries com select_related e prefetch_related
- Planejar migração para PostgreSQL se necessário

### Risco 3: Inconsistência no Design System
**Probabilidade**: Média  
**Impacto**: Médio  
**Mitigação**:
- Documentar todos os componentes no PRD
- Criar templates base reutilizáveis
- Revisar UI de cada tela antes de considerar pronta
- Manter biblioteca de componentes

### Risco 4: Segurança de Dados Financeiros
**Probabilidade**: Baixa  
**Impacto**: Alto  
**Mitigação**:
- Usar sistema de autenticação nativo do Django (robusto e testado)
- Implementar CSRF protection em todos os forms
- Validar e sanitizar todos os inputs
- Seguir OWASP Top 10
- Configurar HTTPS em produção

### Risco 5: Baixa Adoção por Usuários
**Probabilidade**: Média  
**Impacto**: Alto  
**Mitigação**:
- Focar em UX intuitiva
- Implementar onboarding claro
- Coletar feedback continuamente
- Iterar rapidamente baseado em uso real

### Risco 6: Scope Creep (Aumento de Escopo)
**Probabilidade**: Alta  
**Impacidade**: Médio  
**Mitigação**:
- Manter PRD como documento vivo e referência
- Avaliar cada nova feature contra objetivos do MVP
- Criar backlog para features futuras
- Revisar prioridades em cada sprint

### Risco 7: Problemas de Responsividade
**Probabilidade**: Baixa  
**Impacto**: Alto  
**Mitigação**:
- Usar TailwindCSS com abordagem mobile-first
- Testar em múltiplos dispositivos desde início
- Usar Chrome DevTools para testar responsividade
- Definir breakpoints claros

### Risco 8: Falta de Validação de Dados
**Probabilidade**: Média  
**Impacto**: Alto  
**Mitigação**:
- Implementar validação em models Django
- Usar forms do Django para validação automática
- Validar no frontend e backend
- Testar edge cases

---

## 13. Lista de Tarefas

### Sprint 1: Setup e Configuração Base (Duração: 1 semana)

#### Tarefa 1.1: Configuração do Ambiente
- [x] **1.1.1** Instalar Python 3.10+
- [x] **1.1.2** Criar ambiente virtual com venv
- [x] **1.1.3** Instalar Django 5.0+
- [x] **1.1.4** Criar projeto Django com nome 'core'
- [ ] **1.1.5** Configurar settings.py (DEBUG, ALLOWED_HOSTS, SECRET_KEY)
- [ ] **1.1.6** Configurar timezone para 'America/Sao_Paulo'
- [ ] **1.1.7** Configurar idioma para 'pt-br'

#### Tarefa 1.2: Criação das Apps Django
- [x] **1.2.1** Criar app 'users' com `python manage.py startapp users`
- [x] **1.2.2** Criar app 'profiles' com `python manage.py startapp profiles`
- [x] **1.2.3** Criar app 'accounts' com `python manage.py startapp accounts`
- [x] **1.2.4** Criar app 'categories' com `python manage.py startapp categories`
- [x] **1.2.5** Criar app 'transactions' com `python manage.py startapp transactions`
- [x] **1.2.6** Registrar todas as apps em INSTALLED_APPS no settings.py

#### Tarefa 1.3: Configuração de TailwindCSS
- [ ] **1.3.1** Criar diretório 'static' na raiz do projeto
- [ ] **1.3.2** Criar diretório 'templates' na raiz do projeto
- [ ] **1.3.3** Configurar STATIC_URL e STATICFILES_DIRS em settings.py
- [ ] **1.3.4** Configurar TEMPLATES em settings.py
- [ ] **1.3.5** Instalar Node.js e npm (se necessário)
- [ ] **1.3.6** Inicializar npm com `npm init -y`
- [ ] **1.3.7** Instalar TailwindCSS com `npm install -D tailwindcss`
- [ ] **1.3.8** Criar arquivo tailwind.config.js
- [ ] **1.3.9** Configurar paths de template no tailwind.config.js
- [ ] **1.3.10** Criar arquivo static/css/input.css com diretivas Tailwind
- [ ] **1.3.11** Configurar script de build no package.json
- [ ] **1.3.12** Executar build inicial do TailwindCSS
- [ ] **1.3.13** Adicionar output.css ao .gitignore

#### Tarefa 1.4: Configuração do Sistema de Templates
- [ ] **1.4.1** Criar template base: templates/base.html
- [ ] **1.4.2** Adicionar estrutura HTML5 básica no base.html
- [ ] **1.4.3** Adicionar meta tags de responsividade
- [ ] **1.4.4** Incluir TailwindCSS no base.html
- [ ] **1.4.5** Configurar blocos de conteúdo (title, extra_css, content, extra_js)
- [ ] **1.4.6** Adicionar fonte Inter do Google Fonts
- [ ] **1.4.7** Configurar background base com bg-slate-900

#### Tarefa 1.5: Controle de Versão
- [ ] **1.5.1** Inicializar repositório Git
- [ ] **1.5.2** Criar arquivo .gitignore
- [ ] **1.5.3** Adicionar arquivos Python ao .gitignore (__pycache__, *.pyc, venv/)
- [ ] **1.5.4** Adicionar node_modules/ ao .gitignore
- [ ] **1.5.5** Adicionar db.sqlite3 ao .gitignore
- [ ] **1.5.6** Adicionar static/css/output.css ao .gitignore
- [ ] **1.5.7** Fazer commit inicial

---

### Sprint 2: Autenticação e Usuários (Duração: 1 semana)

#### Tarefa 2.1: Model de Usuário Customizado
- [ ] **2.1.1** Criar model CustomUser em users/models.py herdando de AbstractUser
- [ ] **2.1.2** Configurar USERNAME_FIELD = 'email'
- [ ] **2.1.3** Configurar REQUIRED_FIELDS = ['first_name', 'last_name']
- [ ] **2.1.4** Adicionar campos created_at e updated_at
- [ ] **2.1.5** Implementar método __str__ retornando email
- [ ] **2.1.6** Configurar AUTH_USER_MODEL = 'users.CustomUser' em settings.py
- [ ] **2.1.7** Criar e executar migrations

#### Tarefa 2.2: Formulários de Autenticação
- [ ] **2.2.1** Criar arquivo users/forms.py
- [ ] **2.2.2** Criar CustomUserCreationForm herdando de UserCreationForm
- [ ] **2.2.3** Configurar campos: email, first_name, last_name, password1, password2
- [ ] **2.2.4** Adicionar validação de email único
- [ ] **2.2.5** Criar CustomAuthenticationForm herdando de AuthenticationForm
- [ ] **2.2.6** Configurar campo username para aceitar email

#### Tarefa 2.3: Views de Autenticação
- [ ] **2.3.1** Criar RegisterView em users/views.py usando CreateView
- [ ] **2.3.2** Configurar form_class = CustomUserCreationForm
- [ ] **2.3.3** Configurar success_url para dashboard
- [ ] **2.3.4** Implementar auto-login após registro
- [ ] **2.3.5** Criar CustomLoginView herdando de LoginView
- [ ] **2.3.6** Configurar authentication_form = CustomAuthenticationForm
- [ ] **2.3.7** Configurar redirect_authenticated_user = True
- [ ] **2.3.8** Criar CustomLogoutView herdando de LogoutView
- [ ] **2.3.9** Configurar next_page para landing page

#### Tarefa 2.4: URLs de Autenticação
- [ ] **2.4.1** Criar arquivo users/urls.py
- [ ] **2.4.2** Configurar path para register/
- [ ] **2.4.3** Configurar path para login/
- [ ] **2.4.4** Configurar path para logout/
- [ ] **2.4.5** Incluir users.urls no core/urls.py

#### Tarefa 2.5: Templates de Autenticação
- [ ] **2.5.1** Criar diretório templates/users/
- [ ] **2.5.2** Criar template register.html estendendo base.html
- [ ] **2.5.3** Implementar formulário de cadastro com TailwindCSS
- [ ] **2.5.4** Adicionar validação de erro nos campos
- [ ] **2.5.5** Adicionar link para página de login
- [ ] **2.5.6** Criar template login.html estendendo base.html
- [ ] **2.5.7** Implementar formulário de login com TailwindCSS
- [ ] **2.5.8** Adicionar link para página de registro
- [ ] **2.5.9** Adicionar link para recuperação de senha (futuro)
- [ ] **2.5.10** Estilizar com gradientes e tema dark

#### Tarefa 2.6: Configurações de Autenticação
- [ ] **2.6.1** Configurar LOGIN_URL em settings.py
- [ ] **2.6.2** Configurar LOGIN_REDIRECT_URL para dashboard
- [ ] **2.6.3** Configurar LOGOUT_REDIRECT_URL para landing page
- [ ] **2.6.4** Configurar SESSION_COOKIE_AGE (2 semanas)

#### Tarefa 2.7: Admin de Usuários
- [ ] **2.7.1** Criar arquivo users/admin.py
- [ ] **2.7.2** Criar CustomUserAdmin herdando de UserAdmin
- [ ] **2.7.3** Configurar list_display
- [ ] **2.7.4** Configurar fieldsets
- [ ] **2.7.5** Registrar CustomUser no admin

---

### Sprint 3: Perfis de Usuário (Duração: 1 semana)

#### Tarefa 3.1: Model de Perfil
- [ ] **3.1.1** Criar model Profile em profiles/models.py
- [ ] **3.1.2** Adicionar OneToOneField para User com CASCADE
- [ ] **3.1.3** Adicionar campo phone (CharField, blank=True)
- [ ] **3.1.4** Adicionar campo avatar (ImageField, blank=True)
- [ ] **3.1.5** Adicionar campo bio (TextField, blank=True)
- [ ] **3.1.6** Adicionar campo preferences (JSONField, default=dict)
- [ ] **3.1.7** Adicionar campos created_at e updated_at
- [ ] **3.1.8** Implementar método __str__ retornando username
- [ ] **3.1.9** Criar e executar migrations

#### Tarefa 3.2: Signal de Criação Automática
- [ ] **3.2.1** Criar arquivo profiles/signals.py
- [ ] **3.2.2** Importar post_save signal
- [ ] **3.2.3** Criar função create_user_profile
- [ ] **3.2.4** Decorar com @receiver(post_save, sender=User)
- [ ] **3.2.5** Implementar lógica: se created, criar Profile
- [ ] **3.2.6** Criar função save_user_profile para garantir save
- [ ] **3.2.7** Importar signals em profiles/apps.py no método ready()

#### Tarefa 3.3: Formulário de Perfil
- [ ] **3.3.1** Criar arquivo profiles/forms.py
- [ ] **3.3.2** Criar ProfileForm herdando de ModelForm
- [ ] **3.3.3** Configurar Meta.model = Profile
- [ ] **3.3.4** Configurar fields = ['phone', 'avatar', 'bio']
- [ ] **3.3.5** Adicionar widgets com classes TailwindCSS

#### Tarefa 3.4: Views de Perfil
- [ ] **3.4.1** Criar ProfileDetailView em profiles/views.py
- [ ] **3.4.2** Herdar de LoginRequiredMixin e DetailView
- [ ] **3.4.3** Configurar model = Profile
- [ ] **3.4.4** Sobrescrever get_object para retornar perfil do usuário logado
- [ ] **3.4.5** Criar ProfileUpdateView
- [ ] **3.4.6** Herdar de LoginRequiredMixin e UpdateView
- [ ] **3.4.7** Configurar form_class = ProfileForm
- [ ] **3.4.8** Configurar success_url para profile_detail
- [ ] **3.4.9** Sobrescrever get_object para retornar perfil do usuário logado

#### Tarefa 3.5: URLs de Perfil
- [ ] **3.5.1** Criar arquivo profiles/urls.py
- [ ] **3.5.2** Configurar path para 'profile/' (detail)
- [ ] **3.5.3** Configurar path para 'profile/edit/' (update)
- [ ] **3.5.4** Incluir profiles.urls no core/urls.py

#### Tarefa 3.6: Templates de Perfil
- [ ] **3.6.1** Criar diretório templates/profiles/
- [ ] **3.6.2** Criar template profile_detail.html
- [ ] **3.6.3** Exibir foto do usuário (ou placeholder)
- [ ] **3.6.4** Exibir nome, email, telefone
- [ ] **3.6.5** Exibir bio
- [ ] **3.6.6** Exibir data de cadastro
- [ ] **3.6.7** Adicionar botão "Editar Perfil"
- [ ] **3.6.8** Criar template profile_form.html
- [ ] **3.6.9** Implementar formulário de edição com TailwindCSS
- [ ] **3.6.10** Adicionar preview de imagem para avatar

#### Tarefa 3.7: Admin de Perfil
- [ ] **3.7.1** Configurar ProfileAdmin em profiles/admin.py
- [ ] **3.7.2** Configurar list_display
- [ ] **3.7.3** Configurar list_filter
- [ ] **3.7.4** Registrar Profile no admin

---

### Sprint 4: Contas Bancárias (Duração: 1 semana)

#### Tarefa 4.1: Model de Conta
- [ ] **4.1.1** Criar model Account em accounts/models.py
- [ ] **4.1.2** Adicionar ForeignKey para User com CASCADE
- [ ] **4.1.3** Adicionar campo name (CharField, max_length=100)
- [ ] **4.1.4** Adicionar campo account_type com choices
- [ ] **4.1.5** Definir choices: CHECKING, SAVINGS, WALLET, INVESTMENT
- [ ] **4.1.6** Adicionar campo initial_balance (DecimalField)
- [ ] **4.1.7** Adicionar campo current_balance (DecimalField)
- [ ] **4.1.8** Adicionar campo currency (default='BRL')
- [ ] **4.1.9** Adicionar campo is_active (BooleanField, default=True)
- [ ] **4.1.10** Adicionar campos created_at e updated_at
- [ ] **4.1.11** Implementar método __str__ retornando name
- [ ] **4.1.12** Implementar método save para copiar initial_balance em current_balance na criação
- [ ] **4.1.13** Criar e executar migrations

#### Tarefa 4.2: Formulário de Conta
- [ ] **4.2.1** Criar arquivo accounts/forms.py
- [ ] **4.2.2** Criar AccountForm herdando de ModelForm
- [ ] **4.2.3** Configurar Meta.fields = ['name', 'account_type', 'initial_balance']
- [ ] **4.2.4** Adicionar widgets com classes TailwindCSS
- [ ] **4.2.5** Adicionar validação para initial_balance >= 0

#### Tarefa 4.3: Views de Conta
- [ ] **4.3.1** Criar AccountListView em accounts/views.py
- [ ] **4.3.2** Herdar de LoginRequiredMixin e ListView
- [ ] **4.3.3** Filtrar queryset por user = request.user
- [ ] **4.3.4** Adicionar context com total_balance
- [ ] **4.3.5** Criar AccountCreateView
- [ ] **4.3.6** Herdar de LoginRequiredMixin e CreateView
- [ ] **4.3.7** Configurar form_class = AccountForm
- [ ] **4.3.8** Sobrescrever form_valid para associar user
- [ ] **4.3.9** Configurar success_url para account_list
- [ ] **4.3.10** Criar AccountUpdateView
- [ ] **4.3.11** Herdar de LoginRequiredMixin e UpdateView
- [ ] **4.3.12** Implementar get_queryset filtrando por user
- [ ] **4.3.13** Criar AccountDeleteView
- [ ] **4.3.14** Herdar de LoginRequiredMixin e DeleteView
- [ ] **4.3.15** Implementar get_queryset filtrando por user
- [ ] **4.3.16** Configurar success_url para account_list

#### Tarefa 4.4: URLs de Conta
- [ ] **4.4.1** Criar arquivo accounts/urls.py
- [ ] **4.4.2** Configurar path para '' (list)
- [ ] **4.4.3** Configurar path para 'create/' (create)
- [ ] **4.4.4** Configurar path para '<int:pk>/edit/' (update)
- [ ] **4.4.5** Configurar path para '<int:pk>/delete/' (delete)
- [ ] **4.4.6** Incluir accounts.urls em core/urls.py com prefix 'accounts/'

#### Tarefa 4.5: Templates de Conta
- [ ] **4.5.1** Criar diretório templates/accounts/
- [ ] **4.5.2** Criar template account_list.html
- [ ] **4.5.3** Implementar grid de cards para cada conta
- [ ] **4.5.4** Exibir nome, tipo e saldo de cada conta
- [ ] **4.5.5** Adicionar indicador visual do tipo de conta
- [ ] **4.5.6** Exibir saldo total consolidado no topo
- [ ] **4.5.7** Adicionar botões de editar e excluir em cada card
- [ ] **4.5.8** Adicionar botão "Nova Conta"
- [ ] **4.5.9** Criar template account_form.html
- [ ] **4.5.10** Implementar formulário com TailwindCSS
- [ ] **4.5.11** Criar template account_confirm_delete.html
- [ ] **4.5.12** Implementar confirmação de exclusão com avisos

#### Tarefa 4.6: Admin de Conta
- [ ] **4.6.1** Configurar AccountAdmin em accounts/admin.py
- [ ] **4.6.2** Configurar list_display
- [ ] **4.6.3** Configurar list_filter por account_type e is_active
- [ ] **4.6.4** Adicionar search_fields
- [ ] **4.6.5** Registrar Account no admin

---

### Sprint 5: Categorias (Duração: 1 semana)

#### Tarefa 5.1: Model de Categoria
- [ ] **5.1.1** Criar model Category em categories/models.py
- [ ] **5.1.2** Adicionar ForeignKey para User com CASCADE
- [ ] **5.1.3** Adicionar campo name (CharField, max_length=50)
- [ ] **5.1.4** Adicionar campo category_type com choices (INCOME, EXPENSE)
- [ ] **5.1.5** Adicionar campo color (CharField, max_length=7, default='#667eea')
- [ ] **5.1.6** Adicionar campo icon (CharField, max_length=50, blank=True)
- [ ] **5.1.7** Adicionar campo is_default (BooleanField, default=False)
- [ ] **5.1.8** Adicionar campos created_at e updated_at
- [ ] **5.1.9** Implementar método __str__ retornando name
- [ ] **5.1.10** Adicionar Meta.unique_together = ['user', 'name', 'category_type']
- [ ] **5.1.11** Criar e executar migrations

#### Tarefa 5.2: Categorias Padrão via Signal
- [ ] **5.2.1** Criar arquivo categories/signals.py
- [ ] **5.2.2** Importar post_save signal
- [ ] **5.2.3** Criar função create_default_categories
- [ ] **5.2.4** Decorar com @receiver(post_save, sender=User)
- [ ] **5.2.5** Criar lista de categorias de receita padrão
- [ ] **5.2.6** Criar lista de categorias de despesa padrão
- [ ] **5.2.7** Implementar lógica para criar categorias se created=True
- [ ] **5.2.8** Definir cores para cada categoria
- [ ] **5.2.9** Marcar is_default=True nas categorias padrão
- [ ] **5.2.10** Importar signals em categories/apps.py

#### Tarefa 5.3: Formulário de Categoria
- [ ] **5.3.1** Criar arquivo categories/forms.py
- [ ] **5.3.2** Criar CategoryForm herdando de ModelForm
- [ ] **5.3.3** Configurar Meta.fields = ['name', 'category_type', 'color']
- [ ] **5.3.4** Adicionar widget ColorInput para campo color
- [ ] **5.3.5** Adicionar validação de cor hexadecimal

#### Tarefa 5.4: Views de Categoria
- [ ] **5.4.1** Criar CategoryListView em categories/views.py
- [ ] **5.4.2** Filtrar queryset por user
- [ ] **5.4.3** Ordenar por category_type e name
- [ ] **5.4.4** Criar CategoryCreateView
- [ ] **5.4.5** Configurar form_class = CategoryForm
- [ ] **5.4.6** Sobrescrever form_valid para associar user
- [ ] **5.4.7** Configurar success_url para category_list
- [ ] **5.4.8** Criar CategoryUpdateView
- [ ] **5.4.9** Implementar get_queryset filtrando por user
- [ ] **5.4.10** Criar CategoryDeleteView
- [ ] **5.4.11** Implementar validação: não permitir exclusão se is_default=True
- [ ] **5.4.12** Implementar validação: não permitir exclusão se tiver transações
- [ ] **5.4.13** Configurar success_url para category_list

#### Tarefa 5.5: URLs de Categoria
- [ ] **5.5.1** Criar arquivo categories/urls.py
- [ ] **5.5.2** Configurar path para '' (list)
- [ ] **5.5.3** Configurar path para 'create/' (create)
- [ ] **5.5.4** Configurar path para '<int:pk>/edit/' (update)
- [ ] **5.5.5** Configurar path para '<int:pk>/delete/' (delete)
- [ ] **5.5.6** Incluir categories.urls em core/urls.py com prefix 'categories/'

#### Tarefa 5.6: Templates de Categoria
- [ ] **5.6.1** Criar diretório templates/categories/
- [ ] **5.6.2** Criar template category_list.html
- [ ] **5.6.3** Separar categorias de receita e despesa em seções
- [ ] **5.6.4** Exibir cada categoria com sua cor
- [ ] **5.6.5** Adicionar badges para categorias padrão
- [ ] **5.6.6** Implementar botões de editar/excluir (desabilitados para padrão)
- [ ] **5.6.7** Adicionar botão "Nova Categoria"
- [ ] **5.6.8** Criar template category_form.html
- [ ] **5.6.9** Implementar formulário com TailwindCSS
- [ ] **5.6.10** Adicionar color picker para campo de cor
- [ ] **5.6.11** Criar template category_confirm_delete.html

#### Tarefa 5.7: Admin de Categoria
- [ ] **5.7.1** Configurar CategoryAdmin em categories/admin.py
- [ ] **5.7.2** Configurar list_display com colored display
- [ ] **5.7.3** Configurar list_filter por category_type e is_default
- [ ] **5.7.4** Registrar Category no admin

---

### Sprint 6: Transações (Duração: 2 semanas)

#### Tarefa 6.1: Model de Transação
- [ ] **6.1.1** Criar model Transaction em transactions/models.py
- [ ] **6.1.2** Adicionar ForeignKey para User com CASCADE
- [ ] **6.1.3** Adicionar ForeignKey para Account com CASCADE
- [ ] **6.1.4** Adicionar ForeignKey para Category com PROTECT
- [ ] **6.1.5** Adicionar campo transaction_type com choices (INCOME, EXPENSE)
- [ ] **6.1.6** Adicionar campo amount (DecimalField, max_digits=12, decimal_places=2)
- [ ] **6.1.7** Adicionar campo description (CharField, max_length=200, blank=True)
- [ ] **6.1.8** Adicionar campo transaction_date (DateField)
- [ ] **6.1.9** Adicionar campos created_at e updated_at
- [ ] **6.1.10** Implementar método __str__
- [ ] **6.1.11** Adicionar Meta.ordering = ['-transaction_date', '-created_at']
- [ ] **6.1.12** Criar e executar migrations

#### Tarefa 6.2: Signals de Atualização de Saldo
- [ ] **6.2.1** Criar arquivo transactions/signals.py
- [ ] **6.2.2** Criar função update_account_balance_on_create
- [ ] **6.2.3** Decorar com @receiver(post_save, sender=Transaction)
- [ ] **6.2.4** Se created=True, atualizar saldo da conta
- [ ] **6.2.5** Se INCOME, incrementar saldo
- [ ] **6.2.6** Se EXPENSE, decrementar saldo
- [ ] **6.2.7** Criar função update_account_balance_on_update
- [ ] **6.2.8** Ao editar, reverter operação antiga e aplicar nova
- [ ] **6.2.9** Criar função update_account_balance_on_delete
- [ ] **6.2.10** Decorar com @receiver(pre_delete, sender=Transaction)
- [ ] **6.2.11** Reverter impacto da transação no saldo
- [ ] **6.2.12** Importar signals em transactions/apps.py

#### Tarefa 6.3: Formulário de Transação
- [ ] **6.3.1** Criar arquivo transactions/forms.py
- [ ] **6.3.2** Criar TransactionForm herdando de ModelForm
- [ ] **6.3.3** Configurar Meta.fields
- [ ] **6.3.4** Adicionar widgets com classes TailwindCSS
- [ ] **6.3.5** Customizar queryset de account para filtrar por usuário
- [ ] **6.3.6** Customizar queryset de category para filtrar por usuário
- [ ] **6.3.7** Adicionar validação: amount > 0
- [ ] **6.3.8** Adicionar validação: category.type == transaction_type

#### Tarefa 6.4: Views de Transação - CRUD
- [ ] **6.4.1** Criar TransactionListView em transactions/views.py
- [ ] **6.4.2** Filtrar queryset por user
- [ ] **6.4.3** Implementar paginação (20 por página)
- [ ] **6.4.4** Criar TransactionCreateView
- [ ] **6.4.5** Configurar form_class = TransactionForm
- [ ] **6.4.6** Sobrescrever get_form para filtrar accounts e categories
- [ ] **6.4.7** Sobrescrever form_valid para associar user
- [ ] **6.4.8** Configurar success_url para transaction_list
- [ ] **6.4.9** Criar TransactionUpdateView
- [ ] **6.4.10** Implementar get_queryset filtrando por user
- [ ] **6.4.11** Implementar lógica de atualização de saldo
- [ ] **6.4.12** Criar TransactionDeleteView
- [ ] **6.4.13** Implementar get_queryset filtrando por user

#### Tarefa 6.5: Views de Transação - Filtros
- [ ] **6.5.1** Adicionar FilterMixin à TransactionListView
- [ ] **6.5.2** Implementar filtro por período (date_from, date_to)
- [ ] **6.5.3** Implementar filtro por transaction_type
- [ ] **6.5.4** Implementar filtro por category
- [ ] **6.5.5** Implementar filtro por account
- [ ] **6.5.6** Adicionar filtros ao context
- [ ] **6.5.7** Criar método get_queryset que aplica filtros
- [ ] **6.5.8** Adicionar valores atuais dos filtros ao context

#### Tarefa 6.6: URLs de Transação
- [ ] **6.6.1** Criar arquivo transactions/urls.py
- [ ] **6.6.2** Configurar path para '' (list)
- [ ] **6.6.3** Configurar path para 'create/' (create)
- [ ] **6.6.4** Configurar path para '<int:pk>/edit/' (update)
- [ ] **6.6.5** Configurar path para '<int:pk>/delete/' (delete)
- [ ] **6.6.6** Incluir transactions.urls em core/urls.py com prefix 'transactions/'

#### Tarefa 6.7: Templates de Transação - Listagem
- [ ] **6.7.1** Criar diretório templates/transactions/
- [ ] **6.7.2** Criar template transaction_list.html
- [ ] **6.7.3** Implementar seção de filtros no topo
- [ ] **6.7.4** Criar formulário de filtros com campos de período
- [ ] **6.7.5** Adicionar select de categoria e conta
- [ ] **6.7.6** Adicionar select de tipo de transação
- [ ] **6.7.7** Implementar botão "Limpar Filtros"
- [ ] **6.7.8** Criar tabela responsiva de transações
- [ ] **6.7.9** Exibir data, descrição, categoria, conta e valor
- [ ] **6.7.10** Usar cores diferentes para receita (verde) e despesa (vermelho)
- [ ] **6.7.11** Adicionar botões de ação (editar/excluir) em cada linha
- [ ] **6.7.12** Implementar paginação no rodapé
- [ ] **6.7.13** Adicionar botão "Nova Transação"
- [ ] **6.7.14** Exibir mensagem quando não há transações

#### Tarefa 6.8: Templates de Transação - Formulário
- [ ] **6.8.1** Criar template transaction_form.html
- [ ] **6.8.2** Implementar formulário com TailwindCSS
- [ ] **6.8.3** Organizar campos em grid responsivo
- [ ] **6.8.4** Campo de tipo (receita/despesa) como radio buttons
- [ ] **6.8.5** Campo de valor com máscara monetária (JavaScript)
- [ ] **6.8.6** Campo de data com date picker
- [ ] **6.8.7** Campo de categoria filtrado por tipo
- [ ] **6.8.8** Campo de conta como select
- [ ] **6.8.9** Campo de descrição como textarea
- [ ] **6.8.10** Botões de salvar e cancelar
- [ ] **6.8.11** Validações visuais de erro

#### Tarefa 6.9: Templates de Transação - Exclusão
- [ ] **6.9.1** Criar template transaction_confirm_delete.html
- [ ] **6.9.2** Exibir detalhes da transação a ser excluída
- [ ] **6.9.3** Avisar sobre impacto no saldo
- [ ] **6.9.4** Botões de confirmar e cancelar

#### Tarefa 6.10: Admin de Transação
- [ ] **6.10.1** Configurar TransactionAdmin em transactions/admin.py
- [ ] **6.10.2** Configurar list_display
- [ ] **6.10.3** Configurar list_filter por tipo, categoria e data
- [ ] **6.10.4** Adicionar search_fields
- [ ] **6.10.5** Configurar date_hierarchy
- [ ] **6.10.6** Registrar Transaction no admin

---

### Sprint 7: Dashboard e Landing Page (Duração: 2 semanas)

#### Tarefa 7.1: View do Dashboard
- [ ] **7.1.1** Criar DashboardView em core/views.py (ou app separado)
- [ ] **7.1.2** Herdar de LoginRequiredMixin e TemplateView
- [ ] **7.1.3** Calcular total de contas do usuário
- [ ] **7.1.4** Calcular saldo total consolidado
- [ ] **7.1.5** Implementar filtro de período (padrão: mês atual)
- [ ] **7.1.6** Calcular total de receitas do período
- [ ] **7.1.7** Calcular total de despesas do período
- [ ] **7.1.8** Calcular balanço (receitas - despesas)
- [ ] **7.1.9** Buscar últimas 5 transações
- [ ] **7.1.10** Calcular despesas por categoria do período
- [ ] **7.1.11** Adicionar tudo ao context

#### Tarefa 7.2: Template do Dashboard - Estrutura
- [ ] **7.2.1** Criar template dashboard.html
- [ ] **7.2.2** Criar header com saudação personalizada
- [ ] **7.2.3** Adicionar seletor de período (dropdown)
- [ ] **7.2.4** Criar grid responsivo para cards de resumo

#### Tarefa 7.3: Template do Dashboard - Cards de Resumo
- [ ] **7.3.1** Criar card de saldo total com gradiente
- [ ] **7.3.2** Exibir valor em destaque
- [ ] **7.3.3** Criar card de receitas do mês
- [ ] **7.3.4** Usar cor verde e ícone de seta para cima
- [ ] **7.3.5** Criar card de despesas do mês
- [ ] **7.3.6** Usar cor vermelha e ícone de seta para baixo
- [ ] **7.3.7** Criar card de balanço do mês
- [ ] **7.3.8** Usar cor dinâmica (verde se positivo, vermelho se negativo)

#### Tarefa 7.4: Template do Dashboard - Últimas Transações
- [ ] **7.4.1** Criar seção "Últimas Transações"
- [ ] **7.4.2** Listar 5 transações mais recentes
- [ ] **7.4.3** Exibir data, descrição, categoria e valor
- [ ] **7.4.4** Usar cores diferentes para receita e despesa
- [ ] **7.4.5** Adicionar link "Ver todas"

#### Tarefa 7.5: Template do Dashboard - Gráfico de Categorias
- [ ] **7.5.1** Criar seção "Despesas por Categoria"
- [ ] **7.5.2** Implementar gráfico de pizza com Chart.js
- [ ] **7.5.3** Incluir biblioteca Chart.js via CDN
- [ ] **7.5.4** Passar dados do backend via JSON
- [ ] **7.5.5** Configurar cores do gráfico usando cores das categorias
- [ ] **7.5.6** Adicionar legenda
- [ ] **7.5.7** Tornar gráfico responsivo

#### Tarefa 7.6: Template do Dashboard - Quick Actions
- [ ] **7.6.1** Criar seção de ações rápidas
- [ ] **7.6.2** Botão "Nova Transação"
- [ ] **7.6.3** Botão "Nova Conta"
- [ ] **7.6.4** Botão "Ver Relatórios"
- [ ] **7.6.5** Estilizar com gradientes

#### Tarefa 7.7: Landing Page - Estrutura
- [ ] **7.7.1** Criar LandingPageView (TemplateView)
- [ ] **7.7.2** Redirecionar usuários autenticados para dashboard
- [ ] **7.7.3** Criar template landing.html
- [ ] **7.7.4** Implementar hero section com gradiente

#### Tarefa 7.8: Landing Page - Hero Section
- [ ] **7.8.1** Adicionar logo/nome Finanpy
- [ ] **7.8.2** Criar título principal chamativo
- [ ] **7.8.3** Adicionar subtítulo descritivo
- [ ] **7.8.4** Criar botões CTA: "Começar Agora" e "Login"
- [ ] **7.8.5** Estilizar com gradientes e animações sutis

#### Tarefa 7.9: Landing Page - Features Section
- [ ] **7.9.1** Criar seção de funcionalidades
- [ ] **7.9.2** Card: "Controle Total de Finanças"
- [ ] **7.9.3** Card: "Múltiplas Contas"
- [ ] **7.9.4** Card: "Categorias Personalizadas"
- [ ] **7.9.5** Card: "Relatórios Visuais"
- [ ] **7.9.6** Adicionar ícones a cada feature
- [ ] **7.9.7** Implementar grid responsivo

#### Tarefa 7.10: Landing Page - Footer
- [ ] **7.10.1** Criar footer com informações do projeto
- [ ] **7.10.2** Adicionar copyright
- [ ] **7.10.3** Links para redes sociais (se aplicável)
- [ ] **7.10.4** Link para termos de uso e privacidade (futuro)

#### Tarefa 7.11: URLs da Landing e Dashboard
- [ ] **7.11.1** Configurar path '' para LandingPageView em core/urls.py
- [ ] **7.11.2** Configurar path 'dashboard/' para DashboardView
- [ ] **7.11.3** Testar redirecionamentos

---

### Sprint 8: Navbar, Melhorias e Ajustes Finais (Duração: 1 semana)

#### Tarefa 8.1: Componente de Navbar
- [ ] **8.1.1** Criar partial templates/partials/navbar.html
- [ ] **8.1.2** Adicionar logo/nome Finanpy
- [ ] **8.1.3** Implementar menu de navegação principal
- [ ] **8.1.4** Links: Dashboard, Transações, Contas, Categorias
- [ ] **8.1.5** Adicionar dropdown de usuário com foto
- [ ] **8.1.6** Opções do dropdown: Perfil, Configurações, Logout
- [ ] **8.1.7** Implementar menu hamburger para mobile
- [ ] **8.1.8** Adicionar indicador de página ativa
- [ ] **8.1.9** Incluir navbar em base.html

#### Tarefa 8.2: Componente de Mensagens (Alerts)
- [ ] **8.2.1** Criar partial templates/partials/messages.html
- [ ] **8.2.2** Implementar exibição de messages do Django
- [ ] **8.2.3** Estilizar success, error, warning e info
- [ ] **8.2.4** Adicionar ícones para cada tipo
- [ ] **8.2.5** Implementar auto-dismiss com JavaScript
- [ ] **8.2.6** Adicionar animação de entrada/saída
- [ ] **8.2.7** Incluir messages em base.html

#### Tarefa 8.3: Melhorias de UX - Validações
- [ ] **8.3.1** Revisar todos os formulários
- [ ] **8.3.2** Adicionar mensagens de erro claras
- [ ] **8.3.3** Implementar validação client-side com JavaScript
- [ ] **8.3.4** Adicionar feedback visual em campos inválidos
- [ ] **8.3.5** Implementar confirmação antes de exclusões
- [ ] **8.3.6** Adicionar loading states em botões

#### Tarefa 8.4: Melhorias de UX - Responsividade
- [ ] **8.4.1** Testar todas as páginas em mobile (320px)
- [ ] **8.4.2** Ajustar grids e layouts para tablet (768px)
- [ ] **8.4.3** Verificar desktop (1024px+)
- [ ] **8.4.4** Ajustar tamanhos de fonte para mobile
- [ ] **8.4.5** Otimizar tabelas para mobile (scroll horizontal ou cards)
- [ ] **8.4.6** Testar formulários em telas pequenas

#### Tarefa 8.5: Formatação de Valores Monetários
- [ ] **8.5.1** Criar template filter custom para formatar moeda
- [ ] **8.5.2** Formato: R$ 1.234,56
- [ ] **8.5.3** Aplicar em todas as exibições de valores
- [ ] **8.5.4** Adicionar cores: verde para positivo, vermelho para negativo

#### Tarefa 8.6: Formatação de Datas
- [ ] **8.6.1** Padronizar formato de datas: dd/mm/yyyy
- [ ] **8.6.2** Usar template filter date do Django
- [ ] **8.6.3** Aplicar em todas as exibições de datas
- [ ] **8.6.4** Adicionar datas relativas onde apropriado (hoje, ontem, etc.)

#### Tarefa 8.7: Estados Vazios
- [ ] **8.7.1** Criar empty states para listas vazias
- [ ] **8.7.2** Adicionar ilustração ou ícone
- [ ] **8.7.3** Texto explicativo amigável
- [ ] **8.7.4** CTA para criar primeiro item
- [ ] **8.7.5** Implementar em: contas, categorias, transações

#### Tarefa 8.8: Documentação do Código
- [ ] **8.8.1** Adicionar docstrings em todas as classes
- [ ] **8.8.2** Adicionar docstrings em todas as funções
- [ ] **8.8.3** Documentar signals
- [ ] **8.8.4** Documentar views customizadas
- [ ] **8.8.5** Adicionar comentários em lógicas complexas

#### Tarefa 8.9: Arquivo README
- [ ] **8.9.1** Criar README.md na raiz do projeto
- [ ] **8.9.2** Adicionar descrição do projeto
- [ ] **8.9.3** Adicionar instruções de instalação
- [ ] **8.9.4** Listar dependências
- [ ] **8.9.5** Adicionar instruções para executar projeto
- [ ] **8.9.6** Documentar estrutura de diretórios
- [ ] **8.9.7** Adicionar screenshots (futuro)

#### Tarefa 8.10: Arquivo requirements.txt
- [ ] **8.10.1** Gerar requirements.txt com pip freeze
- [ ] **8.10.2** Revisar e remover dependências desnecessárias
- [ ] **8.10.3** Fixar versões das dependências críticas

#### Tarefa 8.11: Review Final e Testes Manuais
- [ ] **8.11.1** Testar fluxo completo de cadastro
- [ ] **8.11.2** Testar fluxo completo de login/logout
- [ ] **8.11.3** Testar CRUD de contas
- [ ] **8.11.4** Testar CRUD de categorias
- [ ] **8.11.5** Testar CRUD de transações
- [ ] **8.11.6** Testar filtros de transações
- [ ] **8.11.7** Testar cálculos de saldo
- [ ] **8.11.8** Testar dashboard e gráficos
- [ ] **8.11.9** Testar edição de perfil
- [ ] **8.11.10** Verificar responsividade em diferentes dispositivos
- [ ] **8.11.11** Verificar consistência visual em todas as páginas
- [ ] **8.11.12** Testar navegação completa

#### Tarefa 8.12: Ajustes de Performance
- [ ] **8.12.1** Adicionar select_related em queries de ForeignKey
- [ ] **8.12.2** Adicionar prefetch_related quando necessário
- [ ] **8.12.3** Revisar queries N+1
- [ ] **8.12.4** Adicionar índices em campos filtrados frequentemente
- [ ] **8.12.5** Otimizar carregamento de assets estáticos

#### Tarefa 8.13: Segurança
- [ ] **8.13.1** Verificar CSRF protection em todos os forms
- [ ] **8.13.2** Revisar permissões de acesso (LoginRequiredMixin)
- [ ] **8.13.3** Garantir que usuários só veem seus próprios dados
- [ ] **8.13.4** Configurar SECRET_KEY como variável de ambiente
- [ ] **8.13.5** Revisar settings para produção (DEBUG=False, etc.)

---

### Sprints Futuros (Backlog)

#### Sprint 9: Testes Automatizados
- [ ] Configurar pytest-django
- [ ] Criar testes unitários para models
- [ ] Criar testes para views
- [ ] Criar testes para forms
- [ ] Criar testes de integração
- [ ] Configurar coverage
- [ ] Meta: atingir 80% de cobertura

#### Sprint 10: Docker e Deploy
- [ ] Criar Dockerfile
- [ ] Criar docker-compose.yml
- [ ] Configurar variáveis de ambiente
- [ ] Configurar Gunicorn
- [ ] Configurar Nginx
- [ ] Preparar para deploy (Heroku/AWS/Digital Ocean)
- [ ] Documentar processo de deploy

#### Sprint 11: Features Avançadas
- [ ] Implementar recuperação de senha por email
- [ ] Implementar exportação de relatórios (PDF/Excel)
- [ ] Implementar metas financeiras
- [ ] Implementar transações recorrentes
- [ ] Implementar multi-moeda
- [ ] Implementar notificações

---

## 14. Glossário

**CBV (Class Based Views)**: Views do Django baseadas em classes, que fornecem funcionalidades reutilizáveis.

**CRUD**: Create, Read, Update, Delete - operações básicas de banco de dados.

**DTL (Django Template Language)**: Linguagem de templates nativa do Django.

**MVP (Minimum Viable Product)**: Versão mínima viável de um produto.

**ORM (Object-Relational Mapping)**: Sistema do Django para interagir com banco de dados usando Python.

**PEP 8**: Guia de estilo para código Python.

**Signal**: Sistema do Django para permitir que aplicações desacopladas sejam notificadas quando ações ocorrem.

**TailwindCSS**: Framework CSS utilitário para construção de interfaces.

---

## Considerações Finais

Este PRD é um documento vivo e deve ser atualizado conforme o projeto evolui. Todas as decisões de produto devem ser documentadas e comunicadas ao time. O foco principal é manter a simplicidade e entregar valor ao usuário final.

**Princípios do Projeto:**
- Simplicidade acima de complexidade
- Código limpo e manutenível
- User experience em primeiro lugar
- Iteração rápida baseada em feedback
- Documentação clara e atualizada

**Próximos Passos:**
1. Revisar e aprovar este PRD
2. Iniciar Sprint 1
3. Estabelecer rituais de acompanhamento
4. Definir canais de comunicação
5. Começar a desenvolver!

---

**Documento criado em:** 27 de Outubro de 2025  
**Última atualização:** 27 de Outubro de 2025  
**Versão:** 1.0
