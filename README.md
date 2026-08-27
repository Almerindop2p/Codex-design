# Codex Design Library

Biblioteca de referências visuais e estruturais para modernização de interfaces administrativas.

O repositório reúne quatro famílias de templates com stacks e estilos diferentes. Elas servem como fonte de componentes, padrões de UX, layouts, tokens e ideias de implementação para outros sistemas.

> [!IMPORTANT]
> A pasta `design/` é uma biblioteca de referência, não uma dependência de produção. Ao adaptar um componente, preserve as regras de negócio, rotas, permissões, validações e comportamentos do sistema de destino.

## Conteúdo da biblioteca

| Referência | Stack principal | Indicada para |
| --- | --- | --- |
| [`inapp-1.0.0`](design/inapp-1.0.0/) | Bootstrap 5, HTML, Sass e Vite | Inventário, formulários, autenticação e interfaces administrativas simples |
| [`spark-admin-1.0.0`](design/spark-admin-1.0.0/) | Bootstrap 5, HTML, CSS e JavaScript | Dashboards premium, sidebar escura, cards, tabelas e formulários |
| [`shadcn-admin-1.0.0`](design/shadcn-admin-1.0.0/) | React, TypeScript, Tailwind CSS, Radix e shadcn/ui | Tabelas avançadas, dialogs, drawers, formulários, acessibilidade e componentes reutilizáveis |
| [`horizon-next-1.0.0`](design/horizon-next-1.0.0/) | Next.js, React, TypeScript e Tailwind CSS | Dashboards, métricas, gráficos, grids, sidebar e navbar |

## Como escolher uma referência

- Para projetos Blade, HTML ou Bootstrap, comece pelo **InApp** ou **Spark Admin**.
- Para projetos React com Tailwind, comece pelo **Shadcn Admin** ou **Horizon Next**.
- Para tabelas complexas, filtros, seleção e dialogs, use o **Shadcn Admin** como referência de comportamento.
- Para dashboards com forte hierarquia visual, cards de indicadores e gráficos, use o **Horizon Next**.
- Evite misturar identidades visuais de famílias diferentes sem um critério claro.

A melhor escolha é a que equilibra compatibilidade com a stack atual, preservação funcional, acessibilidade, responsividade, custo de mudança e manutenção futura.

## Uso recomendado

1. Mapeie a tela existente: rota, controller ou handler, layout, componentes, estilos e JavaScript.
2. Registre o contrato funcional que precisa ser preservado, incluindo formulários, campos, IDs, atributos `data-*`, chamadas assíncronas, filtros, paginação, permissões e estados.
3. Procure um componente equivalente em `design/` e compare as alternativas compatíveis.
4. Adapte apenas o necessário para a tecnologia e a identidade visual do sistema de destino.
5. Remova marcas, links e dados fictícios do template.
6. Valide o fluxo funcional, a responsividade, a acessibilidade e os estados de loading, vazio, sucesso e erro.

As regras completas de comparação e refatoração estão em [`DESIGN_RULES.md`](DESIGN_RULES.md).

## Executando os templates localmente

Cada diretório em `design/` é um projeto independente. Entre apenas na referência que deseja explorar e instale suas dependências localmente.

### InApp

```bash
cd design/inapp-1.0.0
npm install
npm run dev
```

Comandos disponíveis: `npm run dev`, `npm run build` e `npm run preview`.

### Shadcn Admin

```bash
cd design/shadcn-admin-1.0.0
npm install
npm run dev
```

Também possui comandos de build, lint, formatação e testes. Consulte o [`package.json`](design/shadcn-admin-1.0.0/package.json) para a lista completa.

### Horizon Next

```bash
cd design/horizon-next-1.0.0
npm install
npm run dev
```

Comandos disponíveis: `npm run dev`, `npm run build`, `npm run start` e `npm run lint`.

### Spark Admin

O Spark Admin é composto por arquivos estáticos. Abra [`design/spark-admin-1.0.0/index.html`](design/spark-admin-1.0.0/index.html) no navegador ou sirva a pasta com um servidor HTTP local de sua preferência.

## Estrutura do repositório

```text
.
├── AGENTS.md
├── DESIGN_RULES.md
├── README.md
└── design/
    ├── horizon-next-1.0.0/
    ├── inapp-1.0.0/
    ├── shadcn-admin-1.0.0/
    └── spark-admin-1.0.0/
```

- `AGENTS.md`: orientações para agentes de código que trabalham com a biblioteca.
- `DESIGN_RULES.md`: processo detalhado para análise, comparação, adaptação e validação visual.
- `design/`: código-fonte e ativos das quatro referências.

## Princípios de adaptação

- O sistema de destino continua sendo a fonte da verdade funcional.
- Componentes existentes e tokens da marca têm prioridade sobre novos padrões.
- Uma melhoria visual não deve enfraquecer autenticação, autorização, CSRF, validação de backend ou contratos de API.
- Não adicione React, Next.js, Tailwind ou outra biblioteca apenas para reproduzir a aparência de um template.
- Prefira a menor alteração capaz de entregar a melhoria desejada.
- Preserve HTML semântico, foco visível, navegação por teclado, contraste e nomes acessíveis.

## Licenças e créditos

Os templates mantêm seus próprios autores, créditos e termos de licença. Antes de reutilizar ou redistribuir qualquer material, consulte os arquivos e documentos de cada diretório:

- [InApp — licença](design/inapp-1.0.0/LICENSE)
- [Shadcn Admin — licença](design/shadcn-admin-1.0.0/LICENSE)
- [Horizon Next — licença](design/horizon-next-1.0.0/LICENSE)
- [Spark Admin — créditos e licença](design/spark-admin-1.0.0/README.md#license)

Este repositório não altera a autoria nem substitui os termos originais desses projetos.
