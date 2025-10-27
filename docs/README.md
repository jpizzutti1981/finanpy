# Documentação do Finanpy

Bem-vindo à documentação do Finanpy - Sistema de Gestão de Finanças Pessoais.

## Sobre o Projeto

Finanpy é um sistema web de gestão de finanças pessoais desenvolvido em Django, focado em simplicidade, usabilidade e eficiência. O projeto visa fornecer aos usuários uma ferramenta intuitiva para controlar suas receitas, despesas e contas bancárias de forma centralizada.

### Características Principais

- **Simplicidade**: Interface limpa e intuitiva, sem over-engineering
- **Design Moderno**: UI responsiva com gradientes e paleta harmônica em tema escuro
- **Privacidade**: Sistema standalone que não depende de integrações bancárias externas
- **Leveza**: Aplicação enxuta focada em funcionalidades essenciais

---

## Índice da Documentação

### 1. [Guia de Configuração](SETUP.md)
Instruções completas para configurar o ambiente de desenvolvimento.

**Conteúdo:**
- Pré-requisitos e instalação
- Configuração do ambiente virtual
- Setup do banco de dados
- Comandos úteis do Django
- Troubleshooting
- Checklist de produção

**Quando consultar:**
- Primeira vez configurando o projeto
- Problemas com ambiente de desenvolvimento
- Deploy para produção

---

### 2. [Arquitetura do Projeto](ARCHITECTURE.md)
Visão geral da arquitetura técnica e estrutura do projeto.

**Conteúdo:**
- Stack tecnológico
- Estrutura de diretórios
- Descrição dos apps Django
- Princípios arquiteturais (DRY, KISS, etc)
- Fluxo de dados
- Autenticação e autorização

**Quando consultar:**
- Entendendo a organização do código
- Planejando novas funcionalidades
- Decisões de arquitetura

---

### 3. [Padrões de Código](CODING_STANDARDS.md)
Guidelines e convenções de código para manter consistência.

**Conteúdo:**
- PEP 8 e estilo Python
- Nomenclatura (variáveis, classes, funções)
- Docstrings e comentários
- Padrões Django (models, views, templates)
- Tratamento de erros
- Boas práticas de segurança
- Checklist de código

**Quando consultar:**
- Antes de escrever código novo
- Durante code review
- Dúvidas sobre nomenclatura ou estilo

---

### 4. [Schema do Banco de Dados](DATABASE_SCHEMA.md)
Estrutura completa do banco de dados e relacionamentos.

**Conteúdo:**
- Diagrama ER (Entity-Relationship)
- Descrição de todas as tabelas
- Campos e tipos de dados
- Relacionamentos e regras de negócio
- Queries comuns
- Migrations
- Otimizações e performance

**Quando consultar:**
- Criando ou modificando models
- Entendendo relacionamentos entre entidades
- Otimizando queries
- Planejando novas features

---

### 5. [Design System](DESIGN_SYSTEM.md)
Guia completo de componentes visuais e padrões de interface.

**Conteúdo:**
- Paleta de cores (dark theme)
- Tipografia e fontes
- Componentes UI (botões, forms, cards, etc)
- Layout e estrutura
- Grid responsivo
- Animações e transições
- Boas práticas de UI/UX

**Quando consultar:**
- Criando novas telas ou templates
- Implementando componentes visuais
- Garantindo consistência visual
- Dúvidas sobre cores ou espaçamento

---

## Fluxo de Trabalho Recomendado

### Para Novos Desenvolvedores

1. **Setup Inicial**
   - Leia [SETUP.md](SETUP.md) e configure o ambiente
   - Execute o projeto localmente
   - Explore o Django admin

2. **Entendimento do Projeto**
   - Leia [ARCHITECTURE.md](ARCHITECTURE.md) para entender a estrutura
   - Estude [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) para conhecer os dados
   - Revise o [PRD.md](../PRD.md) na raiz para entender requisitos

3. **Começando a Desenvolver**
   - Consulte [CODING_STANDARDS.md](CODING_STANDARDS.md) antes de codificar
   - Use [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) ao criar interfaces
   - Siga os padrões estabelecidos

### Para Novas Features

1. Revise os requisitos no [PRD.md](../PRD.md)
2. Consulte [ARCHITECTURE.md](ARCHITECTURE.md) para entender onde a feature se encaixa
3. Planeje mudanças no banco em [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)
4. Implemente seguindo [CODING_STANDARDS.md](CODING_STANDARDS.md)
5. Crie interface seguindo [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)

### Para Code Review

1. Verifique conformidade com [CODING_STANDARDS.md](CODING_STANDARDS.md)
2. Confirme que segue padrões de [ARCHITECTURE.md](ARCHITECTURE.md)
3. Valide consistency com [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)
4. Revise impacto no banco usando [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)

---

## Estrutura de Apps

O projeto está organizado em apps Django com responsabilidades únicas:

```
finanpy/
├── core/          # Configurações globais
├── users/         # Usuários e autenticação
├── profiles/      # Perfis de usuários
├── accounts/      # Contas bancárias
├── categories/    # Categorias de transações
└── transactions/  # Transações financeiras
```

Detalhes completos em [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Stack Resumido

- **Backend**: Python 3.10+ com Django 5.2+
- **Frontend**: Django Templates + TailwindCSS
- **Banco**: SQLite (desenvolvimento)
- **Tema**: Dark Mode com gradientes

Detalhes completos em [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Links Úteis

### Documentação Interna
- [Product Requirements Document (PRD)](../PRD.md) - Requisitos completos do produto
- [Setup Guide](SETUP.md) - Configuração do ambiente
- [Architecture](ARCHITECTURE.md) - Estrutura do projeto
- [Coding Standards](CODING_STANDARDS.md) - Padrões de código
- [Database Schema](DATABASE_SCHEMA.md) - Estrutura de dados
- [Design System](DESIGN_SYSTEM.md) - Componentes visuais

### Documentação Externa
- [Django Documentation](https://docs.djangoproject.com/) - Framework web
- [TailwindCSS Documentation](https://tailwindcss.com/docs) - CSS framework
- [Python PEP 8](https://pep8.org/) - Style guide Python
- [Django Best Practices](https://django-best-practices.readthedocs.io/) - Melhores práticas

### Ferramentas
- [DB Browser for SQLite](https://sqlitebrowser.org/) - Visualizar banco de dados
- [Heroicons](https://heroicons.com/) - Biblioteca de ícones
- [Coolors](https://coolors.co/) - Paletas de cores

---

## Contribuindo

### Antes de Começar
1. Leia toda a documentação relevante
2. Configure o ambiente seguindo [SETUP.md](SETUP.md)
3. Familiarize-se com os padrões em [CODING_STANDARDS.md](CODING_STANDARDS.md)

### Padrões de Commit
Use mensagens descritivas seguindo o formato:

```
<tipo>: <descrição>

Tipos: feat, fix, docs, style, refactor, test, chore
```

**Exemplos:**
```
feat: adiciona modelo de transações
fix: corrige cálculo de saldo negativo
docs: atualiza documentação de setup
refactor: melhora queries do dashboard
```

### Workflow de Desenvolvimento
1. Crie branch a partir de `main`
2. Implemente seguindo os padrões
3. Teste localmente
4. Faça commit seguindo convenções
5. Abra Pull Request com descrição clara

---

## Suporte

### Encontrou um Problema?

1. **Erro de Configuração**: Consulte [SETUP.md](SETUP.md) seção Troubleshooting
2. **Dúvida de Código**: Revise [CODING_STANDARDS.md](CODING_STANDARDS.md)
3. **Questão de Arquitetura**: Consulte [ARCHITECTURE.md](ARCHITECTURE.md)
4. **Problema com Banco**: Veja [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)
5. **Dúvida de UI**: Confira [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)

### Ainda com Dúvidas?

- Revise a documentação oficial do Django
- Consulte o time de desenvolvimento
- Abra uma issue descrevendo o problema

---

## Checklist Rápido

### Antes de Fazer Commit
- [ ] Código segue PEP 8
- [ ] Funções e classes têm docstrings
- [ ] Aspas simples usadas consistentemente
- [ ] Testes criados e passando
- [ ] Sem código comentado ou prints de debug
- [ ] Mensagem de commit descritiva
- [ ] UI segue design system (se aplicável)

### Antes de Abrir PR
- [ ] Branch atualizada com main
- [ ] Todos os testes passam
- [ ] Código revisado por você mesmo
- [ ] Documentação atualizada (se necessário)
- [ ] Screenshots incluídos (se mudança visual)

---

## Versão da Documentação

**Última Atualização**: 27 de Outubro de 2025
**Versão do Projeto**: 1.0
**Django Version**: 5.2+

---

## Próximos Passos

1. **Configure o Ambiente**: Siga [SETUP.md](SETUP.md)
2. **Entenda a Arquitetura**: Leia [ARCHITECTURE.md](ARCHITECTURE.md)
3. **Aprenda os Padrões**: Estude [CODING_STANDARDS.md](CODING_STANDARDS.md)
4. **Conheça o Banco**: Revise [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)
5. **Explore o Design**: Consulte [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)
6. **Leia os Requisitos**: Veja [PRD.md](../PRD.md) na raiz

Boa codificação! 🚀
