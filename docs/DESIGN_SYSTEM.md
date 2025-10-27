# Design System

## Visão Geral

O Finanpy utiliza um design system moderno com tema escuro, gradientes sutis e uma paleta de cores harmônica. Este documento define todos os componentes visuais, estilos e padrões de interface do sistema.

## Stack Frontend

- **Template Engine**: Django Template Language (DTL)
- **CSS Framework**: TailwindCSS 3.4+
- **JavaScript**: Vanilla JS (mínimo necessário)
- **Tema**: Dark Mode

---

## Paleta de Cores

### Cores Primárias

#### Gradientes Principais
```css
/* Gradiente Principal */
--gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
--gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
--gradient-success: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
```

#### Cores de Destaque
```css
/* Indigo/Purple */
--primary: #667eea
--primary-dark: #5568d3
--primary-light: #7e8ff0

/* Purple */
--secondary: #764ba2
--secondary-dark: #633d8a
--secondary-light: #8a5fb5

/* Coral/Pink */
--accent: #f5576c
--accent-dark: #e04455
--accent-light: #f77283
```

### Cores de Fundo (Dark Theme)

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

**TailwindCSS equivalente:**
- `bg-slate-900` - Fundo principal
- `bg-slate-800` - Cards e elementos secundários
- `bg-slate-700` - Hover states
- `border-slate-700` - Bordas
- `border-slate-600` - Bordas mais claras

### Cores de Texto

```css
--text-primary: #f1f5f9    /* Slate-100 */
--text-secondary: #cbd5e1  /* Slate-300 */
--text-muted: #94a3b8      /* Slate-400 */
--text-disabled: #64748b   /* Slate-500 */
```

**TailwindCSS equivalente:**
- `text-slate-100` - Texto principal
- `text-slate-300` - Texto secundário
- `text-slate-400` - Texto muted
- `text-slate-500` - Texto disabled

### Cores Semânticas

```css
/* Success */
--success: #10b981         /* Green-500 */
--success-bg: #064e3b      /* Green-900 */

/* Warning */
--warning: #f59e0b         /* Amber-500 */
--warning-bg: #78350f      /* Amber-900 */

/* Error */
--error: #ef4444           /* Red-500 */
--error-bg: #7f1d1d        /* Red-900 */

/* Info */
--info: #3b82f6            /* Blue-500 */
--info-bg: #1e3a8a         /* Blue-900 */
```

**TailwindCSS equivalente:**
- `bg-green-600` / `text-green-400` - Success
- `bg-amber-600` / `text-amber-400` - Warning
- `bg-red-600` / `text-red-400` - Error
- `bg-blue-600` / `text-blue-400` - Info

---

## Tipografia

### Fonte

```css
font-family: 'Inter', system-ui, -apple-system, sans-serif
```

**TailwindCSS:**
```html
<body class="font-sans">
```

### Tamanhos

| Variável | Tamanho | Pixels | TailwindCSS |
|----------|---------|--------|-------------|
| --text-xs | 0.75rem | 12px | text-xs |
| --text-sm | 0.875rem | 14px | text-sm |
| --text-base | 1rem | 16px | text-base |
| --text-lg | 1.125rem | 18px | text-lg |
| --text-xl | 1.25rem | 20px | text-xl |
| --text-2xl | 1.5rem | 24px | text-2xl |
| --text-3xl | 1.875rem | 30px | text-3xl |
| --text-4xl | 2.25rem | 36px | text-4xl |

### Pesos

| Variável | Peso | TailwindCSS |
|----------|------|-------------|
| --font-light | 300 | font-light |
| --font-normal | 400 | font-normal |
| --font-medium | 500 | font-medium |
| --font-semibold | 600 | font-semibold |
| --font-bold | 700 | font-bold |

---

## Componentes

### Botões

#### Botão Primário
```html
<button class="px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 text-white font-medium rounded-lg shadow-lg hover:shadow-xl hover:from-indigo-600 hover:to-purple-700 transform hover:scale-105 transition duration-200">
    Botão Primário
</button>
```

**Uso:** Ações principais (Salvar, Criar, Cadastrar)

#### Botão Secundário
```html
<button class="px-6 py-3 bg-slate-700 text-slate-100 font-medium rounded-lg border border-slate-600 hover:bg-slate-600 transition duration-200">
    Botão Secundário
</button>
```

**Uso:** Ações secundárias (Cancelar, Voltar)

#### Botão de Sucesso
```html
<button class="px-6 py-3 bg-green-600 text-white font-medium rounded-lg hover:bg-green-700 transition duration-200">
    Salvar
</button>
```

**Uso:** Confirmações positivas

#### Botão de Perigo
```html
<button class="px-6 py-3 bg-red-600 text-white font-medium rounded-lg hover:bg-red-700 transition duration-200">
    Excluir
</button>
```

**Uso:** Ações destrutivas (Excluir, Remover)

#### Botão Desabilitado
```html
<button disabled class="px-6 py-3 bg-slate-700 text-slate-400 font-medium rounded-lg cursor-not-allowed opacity-50">
    Desabilitado
</button>
```

---

### Formulários

#### Input de Texto
```html
<input
    type="text"
    class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent placeholder-slate-500"
    placeholder="Digite aqui..."
>
```

#### Select/Dropdown
```html
<select class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent">
    <option>Selecione uma opção</option>
    <option>Opção 1</option>
    <option>Opção 2</option>
</select>
```

#### Textarea
```html
<textarea
    class="w-full px-4 py-3 bg-slate-800 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-transparent placeholder-slate-500 resize-none"
    rows="4"
    placeholder="Digite aqui..."
></textarea>
```

#### Label
```html
<label class="block text-sm font-medium text-slate-300 mb-2">
    Nome do Campo
</label>
```

#### Formulário Completo
```html
<form class="space-y-6 bg-slate-800 rounded-xl shadow-xl p-8 border border-slate-700">
    <div>
        <label class="block text-sm font-medium text-slate-300 mb-2">
            Nome
        </label>
        <input
            type="text"
            class="w-full px-4 py-3 bg-slate-900 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
    </div>

    <div>
        <label class="block text-sm font-medium text-slate-300 mb-2">
            Email
        </label>
        <input
            type="email"
            class="w-full px-4 py-3 bg-slate-900 text-slate-100 border border-slate-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
    </div>

    <div class="flex gap-4">
        <button
            type="submit"
            class="flex-1 px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 text-white font-medium rounded-lg hover:from-indigo-600 hover:to-purple-700 transition"
        >
            Salvar
        </button>
        <button
            type="button"
            class="px-6 py-3 bg-slate-700 text-slate-100 rounded-lg hover:bg-slate-600 transition"
        >
            Cancelar
        </button>
    </div>
</form>
```

---

### Cards

#### Card Básico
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

**Uso:** Cards de destaque, resumos financeiros

#### Card de Estatística
```html
<div class="bg-slate-800 rounded-xl shadow-xl p-6 border border-slate-700">
    <div class="flex items-center justify-between mb-4">
        <span class="text-sm text-slate-400">Saldo Total</span>
        <svg class="w-6 h-6 text-indigo-400"><!-- ícone --></svg>
    </div>
    <p class="text-3xl font-bold text-slate-100">R$ 5.432,00</p>
    <p class="text-sm text-green-400 mt-2">+12% este mês</p>
</div>
```

---

### Alertas e Notificações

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

#### Alert de Warning
```html
<div class="bg-amber-900/50 border border-amber-700 text-amber-100 px-4 py-3 rounded-lg flex items-center gap-3">
    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
        <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"/>
    </svg>
    <span>Atenção: verifique os dados</span>
</div>
```

#### Alert de Info
```html
<div class="bg-blue-900/50 border border-blue-700 text-blue-100 px-4 py-3 rounded-lg flex items-center gap-3">
    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
        <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd"/>
    </svg>
    <span>Informação importante</span>
</div>
```

---

### Badges

#### Badge de Receita
```html
<span class="px-3 py-1 bg-green-900/50 text-green-400 text-xs font-medium rounded-full">
    Receita
</span>
```

#### Badge de Despesa
```html
<span class="px-3 py-1 bg-red-900/50 text-red-400 text-xs font-medium rounded-full">
    Despesa
</span>
```

#### Badge Genérico
```html
<span class="px-3 py-1 bg-slate-700 text-slate-300 text-xs font-medium rounded-full">
    Tag
</span>
```

---

### Tabelas

```html
<div class="overflow-x-auto">
    <table class="w-full">
        <thead class="bg-slate-700">
            <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Data
                </th>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Descrição
                </th>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Valor
                </th>
                <th class="px-6 py-3 text-left text-xs font-medium text-slate-300 uppercase tracking-wider">
                    Ações
                </th>
            </tr>
        </thead>
        <tbody class="bg-slate-800 divide-y divide-slate-700">
            <tr class="hover:bg-slate-700 transition">
                <td class="px-6 py-4 text-sm text-slate-100">27/10/2025</td>
                <td class="px-6 py-4 text-sm text-slate-100">Salário</td>
                <td class="px-6 py-4 text-sm text-green-400">R$ 5.000,00</td>
                <td class="px-6 py-4 text-sm">
                    <button class="text-indigo-400 hover:text-indigo-300">Editar</button>
                </td>
            </tr>
        </tbody>
    </table>
</div>
```

---

## Layout

### Estrutura Base

#### Navbar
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
        <!-- Conteúdo da página -->
    </div>
</main>
```

#### Grid Responsivo
```html
<!-- 1 coluna mobile, 2 tablet, 3 desktop -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <!-- Cards ou conteúdo -->
</div>

<!-- 1 coluna mobile, 2 desktop -->
<div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
    <!-- Cards ou conteúdo -->
</div>
```

---

## Espaçamento

### Padding e Margin

Use escala TailwindCSS:

| Classe | Valor | Pixels |
|--------|-------|--------|
| p-1 | 0.25rem | 4px |
| p-2 | 0.5rem | 8px |
| p-3 | 0.75rem | 12px |
| p-4 | 1rem | 16px |
| p-6 | 1.5rem | 24px |
| p-8 | 2rem | 32px |

### Gap entre Elementos

```html
<!-- Gap pequeno (12px) -->
<div class="flex gap-3">

<!-- Gap médio (16px) -->
<div class="flex gap-4">

<!-- Gap grande (24px) -->
<div class="flex gap-6">
```

---

## Responsividade

### Breakpoints

| Breakpoint | Tamanho | Dispositivo |
|------------|---------|-------------|
| sm | 640px | Mobile grande |
| md | 768px | Tablet |
| lg | 1024px | Desktop |
| xl | 1280px | Desktop grande |

### Exemplo de Uso

```html
<div class="text-sm md:text-base lg:text-lg">
    Texto responsivo
</div>

<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    <!-- Grid responsivo -->
</div>

<div class="hidden md:block">
    <!-- Visível apenas em tablet/desktop -->
</div>
```

---

## Animações e Transições

### Transições

```html
<!-- Transição padrão (200ms) -->
<button class="transition duration-200">

<!-- Transição suave (300ms) -->
<button class="transition duration-300">

<!-- Transição com múltiplas propriedades -->
<button class="transition-all duration-200">
```

### Hover Effects

```html
<!-- Hover de cor -->
<button class="hover:bg-slate-700">

<!-- Hover com escala -->
<button class="transform hover:scale-105">

<!-- Hover com sombra -->
<button class="hover:shadow-xl">
```

### Loading States

```html
<!-- Spinner de loading -->
<svg class="animate-spin h-5 w-5 text-white" viewBox="0 0 24 24">
    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
</svg>
```

---

## Ícones

### Bibliotecas Recomendadas

- **Heroicons**: https://heroicons.com/
- **Font Awesome**: https://fontawesome.com/
- **Feather Icons**: https://feathericons.com/

### Exemplo com Heroicons (SVG inline)

```html
<!-- Check icon -->
<svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
</svg>
```

---

## Boas Práticas

### Consistência
- Use sempre as mesmas classes para elementos similares
- Mantenha espaçamento consistente
- Use a paleta de cores definida

### Acessibilidade
- Mantenha contraste adequado (mínimo 4.5:1)
- Use labels em formulários
- Adicione `alt` text em imagens
- Use `aria-label` quando necessário

### Performance
- Evite classes inline desnecessárias
- Reutilize componentes
- Minimize JavaScript quando possível

### Responsividade
- Teste em múltiplos dispositivos
- Use mobile-first approach
- Implemente breakpoints adequados

---

## Checklist de UI

Ao criar uma nova tela, verifique:

- [ ] Usa fundo `bg-slate-900`
- [ ] Cards usam `bg-slate-800`
- [ ] Bordas usam `border-slate-700`
- [ ] Texto principal usa `text-slate-100`
- [ ] Botões primários usam gradiente
- [ ] Formulários têm focus ring indigo
- [ ] Alertas de feedback estão implementados
- [ ] Layout é responsivo
- [ ] Navbar está presente
- [ ] Espaçamento consistente
