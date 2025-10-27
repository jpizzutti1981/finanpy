# AI Agents - Finanpy

Este diretório contém agentes de IA especializados para o desenvolvimento do projeto Finanpy. Cada agente é um especialista em uma área específica do desenvolvimento de software e pode ser invocado para auxiliar em tarefas relacionadas.

## Visão Geral

Os agentes foram projetados para trabalhar em conjunto, cada um com sua especialização e ferramentas específicas. Eles seguem rigorosamente os padrões e guidelines do projeto definidos em `docs/`.

## Agentes Disponíveis

### 1. [Backend Developer](backend-developer.md)

**Especialização**: Python/Django backend development

**Quando usar**:
- Criar ou modificar models Django
- Implementar views e business logic
- Criar migrations de banco de dados
- Implementar autenticação e autorização
- Otimizar queries do banco
- Criar signals e hooks
- Implementar validações de dados
- Corrigir bugs no backend
- Implementar novos requisitos funcionais do PRD

**Ferramentas MCP**:
- `context7` - Documentação atualizada de Django e Python

**Habilidades**:
- Django ORM e query optimization
- Django Authentication System
- Python 3.10+ best practices
- PEP 8 strict compliance
- Business logic implementation
- RESTful principles
- Data validation

**Responsabilidades principais**:
- Models, views, signals
- Regras de negócio críticas (atualização de saldo, validações)
- Migrations e schema changes
- Backend security e performance

---

### 2. [Frontend Developer](frontend-developer.md)

**Especialização**: Django Templates e TailwindCSS

**Quando usar**:
- Criar ou modificar templates Django
- Implementar layouts e componentes UI
- Criar formulários
- Ajustar responsividade
- Aplicar design system
- Corrigir problemas de CSS/layout
- Implementar interações visuais
- Criar páginas novas seguindo o design
- Melhorar acessibilidade

**Ferramentas MCP**:
- `context7` - Documentação de TailwindCSS e Django Templates

**Habilidades**:
- Django Template Language (DTL)
- TailwindCSS 3.4+
- HTML5 semântico
- Responsive design (mobile-first)
- Dark theme UI
- Acessibilidade (ARIA, contraste)
- Vanilla JavaScript

**Responsabilidades principais**:
- Templates e template inheritance
- Design system dark theme
- Componentes reutilizáveis
- Responsividade e mobile-first
- Formulários com CSRF
- Acessibilidade básica

---

### 3. [QA/Tester](qa-tester.md)

**Especialização**: Quality Assurance e testes automatizados

**Quando usar**:
- Testar novas funcionalidades implementadas
- Validar correções de bugs
- Verificar design de novas telas
- Testar responsividade
- Validar acessibilidade
- Criar testes E2E automatizados
- Gerar relatórios de qualidade
- Fazer testes de regressão
- Validar antes de deploy

**Ferramentas MCP**:
- `playwright` - Testes E2E e screenshots
  - `playwright_navigate` - Navegar para URLs
  - `playwright_click` - Clicar em elementos
  - `playwright_fill` - Preencher formulários
  - `playwright_screenshot` - Capturar screenshots
  - `playwright_evaluate` - Executar JavaScript
- `context7` - Documentação de Playwright

**Habilidades**:
- Playwright para testes E2E
- Testes funcionais baseados no PRD
- Validação de UI/UX
- Testes de responsividade
- Testes de acessibilidade
- Validação de regras de negócio

**Responsabilidades principais**:
- Testes end-to-end
- Validação de design system
- Screenshots de bugs e evidências
- Relatórios de teste
- Verificação de regras de negócio
- Testes em múltiplos viewports

---

### 4. [Database Architect](database-architect.md)

**Especialização**: Design de banco de dados e Django ORM

**Quando usar**:
- Criar ou modificar models Django
- Projetar novos schemas
- Criar migrations complexas
- Resolver conflitos de migration
- Otimizar queries lentas
- Adicionar índices estratégicos
- Criar data migrations
- Revisar integridade referencial
- Planejar mudanças no banco
- Normalizar estruturas de dados

**Ferramentas MCP**:
- `context7` - Documentação de Django ORM e database design

**Habilidades**:
- Django ORM avançado
- Database design e normalização
- Relacionamentos e constraints
- Migrations Django
- Query optimization
- Indexação estratégica
- Data migrations

**Responsabilidades principais**:
- Schema design e relacionamentos
- Models com Meta classes e índices
- Migrations de schema e dados
- Query performance
- Integridade referencial
- Signals para auto-creation

---

### 5. [Code Reviewer](code-reviewer.md)

**Especialização**: Code review e garantia de qualidade

**Quando usar**:
- Revisar pull requests antes de merge
- Fazer code review de features novas
- Validar refatorações
- Revisar correções de bugs
- Avaliar qualidade de código
- Sugerir melhorias arquiteturais
- Verificar conformidade com padrões
- Validar antes de deploy

**Habilidades**:
- Code review profundo
- PEP 8 e Python best practices
- Django patterns e anti-patterns
- Security vulnerabilities
- Performance optimization
- Code maintainability
- Design patterns

**Responsabilidades principais**:
- Revisão de padrões de código
- Validação de segurança
- Identificação de problemas de performance
- Verificação de documentação
- Feedback construtivo
- Relatórios de review

---

## Fluxo de Trabalho Recomendado

### Para Novas Features

1. **Planejamento**
   - Revisar requisitos no `PRD.md`
   - Consultar arquitetura em `docs/ARCHITECTURE.md`

2. **Database**
   - **Database Architect**: Projetar schema se necessário
   - Criar/modificar models
   - Gerar migrations

3. **Backend**
   - **Backend Developer**: Implementar business logic
   - Criar views e validações
   - Implementar regras de negócio

4. **Frontend**
   - **Frontend Developer**: Criar templates
   - Aplicar design system
   - Garantir responsividade

5. **Review**
   - **Code Reviewer**: Revisar código implementado
   - Validar padrões e qualidade
   - Sugerir melhorias

6. **Testing**
   - **QA/Tester**: Testar funcionalidade
   - Validar design
   - Testar responsividade
   - Gerar relatório

### Para Correções de Bugs

1. **Backend Developer** ou **Frontend Developer**: Corrigir bug
2. **Code Reviewer**: Revisar correção
3. **QA/Tester**: Validar correção e fazer teste de regressão

### Para Otimizações

1. **Database Architect**: Otimizar queries e índices
2. **Backend Developer**: Refatorar código backend
3. **Frontend Developer**: Otimizar templates
4. **Code Reviewer**: Validar mudanças
5. **QA/Tester**: Verificar que nada quebrou

---

## MCP Servers Utilizados

### context7
Usado para buscar documentação atualizada das tecnologias da stack:
- Django 5.2+
- Python 3.10+
- TailwindCSS 3.4+
- Playwright

**Agentes que usam**: Backend Developer, Frontend Developer, Database Architect, QA/Tester

### playwright
Usado para testes E2E automatizados:
- Navegar em páginas
- Interagir com elementos
- Preencher formulários
- Capturar screenshots
- Executar JavaScript

**Agentes que usam**: QA/Tester

---

## Padrões do Projeto

Todos os agentes seguem rigorosamente:

### Documentação
- `docs/CODING_STANDARDS.md` - Padrões de código (PEP 8, aspas simples, etc)
- `docs/ARCHITECTURE.md` - Arquitetura e estrutura
- `docs/DATABASE_SCHEMA.md` - Schema e regras de negócio
- `docs/DESIGN_SYSTEM.md` - Design system dark theme
- `PRD.md` - Requisitos funcionais completos

### Regras Críticas
- **Aspas simples** sempre (exceto strings com aspas simples dentro)
- **PEP 8** rigorosamente
- **Linha máxima**: 79 caracteres
- **Indentação**: 4 espaços (nunca tabs)
- **Docstrings**: Obrigatórias em funções/classes (Google Style)
- **Design system**: Dark theme com TailwindCSS (slate-900, slate-800, etc)
- **CSRF tokens**: Obrigatórios em formulários
- **Query optimization**: select_related/prefetch_related

### Regras de Negócio
- Transaction DEVE atualizar Account.current_balance
- Profile é auto-criado ao criar User (signal)
- Category não pode ser excluída se tiver Transactions (PROTECT)
- Categorias padrão criadas para novos usuários

---

## Como Usar os Agentes

### Sintaxe de Invocação

Ao trabalhar com Claude Code, você pode invocar um agente específico mencionando seu arquivo:

```
@agents/backend-developer.md implementar modelo de transações
```

```
@agents/frontend-developer.md criar página de dashboard
```

```
@agents/qa-tester.md testar fluxo de criação de conta
```

### Invocação Múltipla

Você pode invocar múltiplos agentes para trabalhar em conjunto:

```
@agents/database-architect.md criar schema
@agents/backend-developer.md implementar models
@agents/frontend-developer.md criar templates
```

---

## Estrutura dos Agentes

Cada agente contém:

1. **Papel**: Descrição do papel do agente
2. **Especialização**: Tecnologias e áreas de expertise
3. **MCP Tools**: Ferramentas MCP que o agente usa
4. **Responsabilidades**: O que o agente faz
5. **Padrões**: Exemplos de código correto e incorreto
6. **Checklist**: Verificações antes de completar tarefa
7. **Referências**: Links para documentação relevante
8. **Quando Me Chamar**: Situações para invocar o agente

---

## Boas Práticas

### Para Desenvolvedores

1. **Use o agente certo para a tarefa certa**
   - Backend → Backend Developer
   - UI → Frontend Developer
   - Schema → Database Architect
   - Review → Code Reviewer
   - Testes → QA/Tester

2. **Combine agentes quando necessário**
   - Feature completa = Database + Backend + Frontend + Review + QA
   - Bug fix = Backend/Frontend + Review + QA

3. **Siga o fluxo de trabalho**
   - Planejamento → Implementação → Review → Testes

4. **Consulte a documentação**
   - Agentes conhecem a documentação em `docs/`
   - Sempre reference `PRD.md` para requisitos

### Para Agentes

1. **Use MCP tools quando disponível**
   - context7 para documentação atualizada
   - playwright para testes E2E

2. **Siga os padrões do projeto**
   - PEP 8, aspas simples, docstrings
   - Design system dark theme
   - Regras de negócio críticas

3. **Seja específico e construtivo**
   - Exemplos de código correto e incorreto
   - Explicações claras
   - Sugestões acionáveis

4. **Valide seu trabalho**
   - Use checklists
   - Teste antes de entregar
   - Documente decisões

---

## Contribuindo

Para adicionar um novo agente:

1. Crie arquivo `.md` na pasta `agents/`
2. Siga a estrutura dos agentes existentes
3. Defina especialização e responsabilidades claras
4. Adicione exemplos práticos
5. Inclua checklist de verificação
6. Atualize este README.md

---

## Referências

- **Documentação do Projeto**: `docs/README.md`
- **Guia do Projeto**: `CLAUDE.md`
- **Requisitos**: `PRD.md`
- **Padrões**: `docs/CODING_STANDARDS.md`
- **Arquitetura**: `docs/ARCHITECTURE.md`
- **Database**: `docs/DATABASE_SCHEMA.md`
- **Design**: `docs/DESIGN_SYSTEM.md`

---

## Suporte

Em caso de dúvidas sobre qual agente usar ou como invocar:

1. Consulte a seção "Quando usar" de cada agente
2. Revise o "Fluxo de Trabalho Recomendado"
3. Consulte a documentação do projeto em `docs/`
