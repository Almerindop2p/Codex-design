# Regras de Design, Refatoracao Visual e Comparacao de Componentes

## 1. Objetivo

Este arquivo define como o Codex deve analisar, comparar, refatorar e melhorar interfaces do sistema usando o diretorio `design/` como biblioteca de referencia visual e estrutural.

O objetivo nao e transformar o projeto atual em um dos templates de referencia. O objetivo e aproveitar componentes, composicoes, padroes de UX e ideias visuais compativeis com a arquitetura existente, preservando integralmente regras de negocio, rotas, contratos, seguranca e comportamento funcional.

Estas regras se aplicam especialmente quando a solicitacao mencionar termos como:

- refatoracao visual;
- melhoria de design;
- melhorar layout;
- modernizar tela;
- reorganizar interface;
- padronizar componentes;
- melhorar UX/UI;
- melhorar responsividade;
- substituir ou melhorar tabela, formulario, modal, card, dashboard, menu ou navegacao;
- usar, aproveitar, adaptar ou comparar componentes da pasta `design/`.

---

## 2. Principio principal

**O sistema atual e a fonte da verdade funcional. A pasta `design/` e uma fonte de referencia visual.**

Nunca altere uma regra de negocio apenas para encaixar um componente de referencia.

Nunca substitua a stack atual apenas porque um template usa outra tecnologia.

Nunca copie uma pagina inteira sem primeiro mapear o que a pagina atual faz.

Quando houver conflito entre aparencia e funcionamento, preserve o funcionamento e adapte o design.

---

## 3. Biblioteca de referencia disponivel

O diretorio `design/` contem quatro familias principais de interface. Antes de reutilizar qualquer elemento, identifique qual familia oferece a melhor referencia para a tarefa atual.

### 3.1. `design/inapp-1.0.0/`

Stack observada:

- Bootstrap 5.3;
- HTML;
- Sass;
- Vite;
- Tabler Icons / Bootstrap Icons;
- ApexCharts;
- fonte Poppins.

Caracteristicas uteis:

- sidebar clara e recolhivel;
- topbar compacta;
- cards de indicadores;
- inventario e tabelas;
- formularios;
- paginas de login/cadastro;
- estrutura simples e facilmente adaptavel para Blade + Bootstrap.

Arquivos de referencia importantes:

- `src/index.html`
- `src/inventory.html`
- `src/create-product.html`
- `src/reports.html`
- `src/signin.html`
- `src/signup.html`
- `src/assets/scss/_variables.scss`
- `src/assets/scss/_custom.scss`
- `src/assets/scss/_button.scss`
- `src/assets/scss/_utilities.scss`

Use preferencialmente esta familia quando o sistema atual for HTML/Blade/Bootstrap e a tarefa exigir baixo custo de adaptacao.

### 3.2. `design/spark-admin-1.0.0/`

Stack observada:

- Bootstrap 5;
- HTML;
- CSS;
- JavaScript;
- Bootstrap Icons;
- fonte Plus Jakarta Sans.

Caracteristicas uteis:

- dashboard administrativo premium;
- sidebar escura;
- cards de metricas;
- tabelas administrativas;
- formularios e estados de validacao;
- botoes e alertas;
- navbar e perfil;
- responsividade;
- tokens CSS centralizados.

Tokens visuais relevantes encontrados em `assets/css/main.css`:

- canvas claro em `--bs-body-bg`;
- sidebar em tons de verde escuro;
- destaque lime em `--brand-lime`;
- cards brancos;
- bordas suaves;
- raios entre aproximadamente 6px e 24px;
- sombras progressivas;
- sidebar de 280px;
- navbar de 80px.

Arquivos de referencia importantes:

- `index.html`
- `tables-basic.html`
- `ui-forms.html`
- `ui-buttons.html`
- `page-login.html`
- `page-blank.html`
- `page-404.html`
- `assets/css/main.css`
- `assets/js/dashboard.js`
- `assets/js/auth.js`

Use preferencialmente esta familia para projetos Bootstrap que precisem de uma aparencia administrativa mais forte, cards maiores, sidebar escura ou formularios/tabelas com acabamento visual mais sofisticado.

### 3.3. `design/shadcn-admin-1.0.0/`

Stack observada:

- React 19;
- TypeScript;
- Vite;
- Tailwind CSS 4;
- Radix UI;
- shadcn/ui;
- TanStack Table;
- TanStack Router;
- React Query;
- Zod;
- React Hook Form;
- Recharts;
- Lucide;
- suporte a tema claro/escuro.

Caracteristicas uteis:

- componentes com boa separacao de responsabilidades;
- tabelas com filtros, paginacao, selecao e acoes;
- dialogs, drawers/sheets, dropdowns e popovers;
- formularios com estados consistentes;
- sidebar responsiva;
- tokens semanticos de tema;
- foco, estados e composicao apropriados para acessibilidade;
- estrutura por features.

Arquivos de referencia importantes:

- `src/styles/theme.css`
- `src/components/ui/`
- `src/components/data-table/`
- `src/components/layout/`
- `src/features/dashboard/`
- `src/features/users/components/`
- `src/features/tasks/components/`
- `src/features/settings/`
- `src/features/auth/`

Use esta familia principalmente como referencia de comportamento, estados, composicao, acessibilidade e organizacao de componentes. Em projetos que nao usam React/Tailwind, nao importe os componentes literalmente; converta o padrao para a tecnologia existente.

### 3.4. `design/horizon-next-1.0.0/`

Stack observada:

- Next.js 15;
- React;
- TypeScript;
- Tailwind CSS 3;
- TanStack Table;
- ApexCharts;
- Chakra UI em partes auxiliares;
- React Icons;
- suporte a dark mode.

Caracteristicas uteis:

- dashboards ricos;
- cards de indicadores;
- graficos;
- tabelas;
- perfil;
- sidebar e navbar;
- layout em grids;
- cards arredondados;
- hierarquia visual forte.

Tokens e identidade observados:

- fundo claro `#F4F7FE`;
- familia navy para textos e dark mode;
- destaque principal roxo/azulado na familia `brand`;
- cards com raios elevados, frequentemente proximos de 20px;
- grids responsivos para indicadores, graficos e tabelas.

Arquivos de referencia importantes:

- `src/app/admin/default/page.tsx`
- `src/components/widget/Widget.tsx`
- `src/components/card/`
- `src/components/navbar/`
- `src/components/sidebar/`
- `src/components/admin/data-tables/`
- `src/components/admin/default/`
- `src/components/fields/`
- `tailwind.config.js`

Use esta familia principalmente quando forem necessarios dashboards, cards de metricas, graficos, grids e uma hierarquia visual mais expressiva.

---

## 4. Hierarquia de decisao

Ao decidir como alterar uma tela, respeite esta ordem:

1. requisitos explicitos da tarefa atual;
2. regras de negocio e seguranca existentes;
3. comportamento funcional da tela atual;
4. padroes ja consolidados no proprio sistema;
5. componentes compartilhados ja existentes no projeto;
6. identidade visual e tokens da marca atual;
7. referencia mais compativel da pasta `design/`;
8. criacao de um novo padrao somente se nenhuma opcao anterior resolver corretamente.

A pasta `design/` nunca deve ter precedencia sobre uma regra funcional do produto.

---

## 5. Processo analitico obrigatorio antes de alterar a interface

Antes de modificar codigo, execute um reconhecimento curto e objetivo do fluxo real.

### Etapa A - Mapear a entrada

Identifique:

- rota ou URL envolvida;
- controller/action/handler;
- middleware;
- view, template ou componente raiz;
- layout pai;
- partials/includes/components usados;
- arquivos CSS/SCSS/Tailwind relevantes;
- JavaScript associado;
- bibliotecas de UI ja instaladas.

Nao presuma nomes de arquivos, rotas ou componentes. Confirme no repositorio.

### Etapa B - Mapear o comportamento que nao pode ser perdido

Liste internamente os elementos funcionais da tela:

- formularios e seus `action`, `method`, CSRF e method spoofing;
- nomes de campos;
- IDs usados por JavaScript;
- classes usadas como hooks de JavaScript;
- atributos `data-*`;
- eventos;
- chamadas AJAX/fetch;
- filtros;
- paginacao;
- ordenacao;
- modais;
- dropdowns;
- tooltips;
- uploads;
- validacoes;
- mensagens de erro;
- estados disabled/readonly;
- permissoes;
- acoes condicionais;
- links e rotas;
- campos ocultos;
- estados de loading/sucesso/erro;
- comportamento mobile.

Esses itens formam o **contrato funcional da tela**.

### Etapa C - Mapear o design atual

Observe:

- largura e estrutura do layout;
- sidebar/topbar;
- espacamento;
- tipografia;
- cores;
- cards;
- bordas;
- sombras;
- tabelas;
- botoes;
- formularios;
- modais;
- badges/status;
- iconografia;
- hierarquia visual;
- responsividade;
- densidade de informacao.

### Etapa D - Procurar referencias equivalentes em `design/`

Pesquise primeiro pelo tipo de componente, nao apenas pela aparencia.

Exemplos:

- tabela administrativa -> Shadcn `components/data-table`, Shadcn `features/users`, Spark `tables-basic.html`, InApp `inventory.html`, Horizon `admin/data-tables`;
- formulario -> Spark `ui-forms.html`, InApp `create-product.html`, Shadcn `components/ui/form.tsx` e features de auth/settings;
- dashboard -> Horizon `admin/default`, Shadcn `features/dashboard`, Spark `index.html`, InApp `index.html`;
- modal/confirmacao -> Shadcn `dialog`, `alert-dialog`, dialogs de users/tasks;
- sidebar -> Shadcn `components/layout` + `components/ui/sidebar.tsx`, Horizon `components/sidebar`, Spark `index.html`, InApp `_custom.scss`;
- login -> Spark `page-login.html`, InApp `signin.html`, Shadcn `features/auth`, Horizon `components/auth`.

### Etapa E - Comparar candidatos

Quando houver mais de uma referencia plausivel, compare pelo menos estes criterios:

| Criterio | Pergunta |
| --- | --- |
| Compatibilidade de stack | Pode ser adaptado sem introduzir framework desnecessario? |
| Compatibilidade funcional | Suporta os mesmos estados e interacoes da tela atual? |
| Consistencia visual | Combina com o restante do sistema? |
| Reutilizacao | Ja existe algo semelhante no proprio projeto? |
| Responsividade | Funciona bem nos breakpoints necessarios? |
| Acessibilidade | Mantem labels, foco, teclado, contraste e semantica? |
| Custo de mudanca | Quanto codigo precisa ser alterado? |
| Risco | Pode quebrar JS, formularios, rotas ou regras de negocio? |
| Manutencao | A solucao sera simples de manter depois? |

Se necessario, atribua uma nota de 0 a 5 para cada criterio. Escolha a alternativa com melhor equilibrio geral, e nao simplesmente a mais bonita.

### Etapa F - Definir a estrategia

Escolha explicitamente uma das abordagens:

1. **Refino local** - manter estrutura e melhorar espacamento, tipografia, cores, estados e acabamento.
2. **Adaptacao de componente** - trazer o padrao visual/comportamental de um componente de `design/` para a stack atual.
3. **Substituicao controlada** - substituir um componente atual por outro equivalente, preservando o contrato funcional.
4. **Extracao para componente compartilhado** - quando o mesmo padrao aparece em varias telas e a extracao reduz duplicacao real.
5. **Reestruturacao de pagina** - somente quando o layout atual impedir a melhoria solicitada.

Use sempre a menor mudanca capaz de atingir o objetivo com qualidade.

---

## 6. Regra para tarefas de "refatoracao"

Quando a solicitacao for principalmente uma refatoracao:

- preserve a aparencia atual, exceto onde a tarefa pedir melhoria visual;
- preserve o comportamento existente;
- reduza duplicacao;
- extraia componentes somente quando houver beneficio real;
- elimine CSS repetido ou conflitante quando seguro;
- prefira classes/tokens compartilhados;
- nao altere rotas, payloads ou regras de negocio sem necessidade;
- nao transforme uma refatoracao em reescrita completa;
- mantenha compatibilidade retroativa sempre que possivel.

Uma refatoracao deve resultar em codigo mais claro, consistente e testavel sem introduzir mudancas funcionais acidentais.

---

## 7. Regra para tarefas de "melhoria de design"

Quando a solicitacao pedir melhoria visual sem especificar um template:

1. primeiro identifique o padrao visual predominante no sistema atual;
2. encontre em `design/` o componente equivalente mais compativel;
3. use a referencia para melhorar composicao, hierarquia, espacos, estados e responsividade;
4. preserve cores e identidade do produto atual, salvo se a tarefa pedir uma nova identidade;
5. evite misturar linguagens visuais de varias familias na mesma tela;
6. nao use elementos decorativos que prejudiquem clareza ou densidade operacional.

A melhoria deve parecer parte natural do sistema atual, e nao uma pagina colada de outro produto.

---

## 8. Regra para "usar um componente da pasta design"

Quando a tarefa permitir ou pedir o uso de componentes existentes na pasta `design/`:

- localize o componente real;
- leia seu HTML/TSX/CSS/SCSS e dependencias;
- entenda estados, responsividade e comportamento;
- compare com o componente atual;
- copie apenas o necessario;
- adapte para a stack atual;
- remova dados ficticios, textos de demo, marcas e links do template;
- preserve dados dinamicos do sistema;
- preserve acessibilidade;
- preserve a identidade visual do produto;
- nao crie dependencia runtime direta do diretorio `design/`;
- nao importe uma aplicacao de referencia inteira para dentro do produto.

O diretorio `design/` deve permanecer uma biblioteca de referencia, nao uma dependencia de producao.

---

## 9. Regra de compatibilidade por stack

### Se o sistema atual usa Laravel Blade + Bootstrap

Prioridade inicial:

1. componentes ja existentes no proprio Laravel;
2. InApp;
3. Spark Admin;
4. Shadcn Admin como referencia conceitual;
5. Horizon como referencia conceitual.

Nao adicione React, Next.js, Radix ou Tailwind apenas para copiar um componente.

Converta a estrutura desejada para Blade/HTML/Bootstrap/CSS/JS existentes.

### Se o sistema atual usa React + Tailwind

Prioridade inicial:

1. componentes ja existentes no projeto;
2. Shadcn Admin;
3. Horizon;
4. Spark/InApp apenas como inspiracao visual.

### Se o sistema atual usa HTML + Bootstrap sem framework JS

Prioridade inicial:

1. componentes locais;
2. Spark Admin;
3. InApp;
4. referencias conceituais dos projetos React.

### Se a stack for diferente

Nao presuma. Identifique as ferramentas ja instaladas e adapte a referencia a elas.

---

## 10. Regras de consistencia visual

### 10.1. Nao misturar familias sem criterio

Nao combine, na mesma tela, por exemplo:

- roxo Horizon;
- lime Spark;
- laranja InApp;
- neutral Shadcn;

apenas porque todos existem na biblioteca.

Escolha uma direcao predominante baseada no sistema atual ou na instrucao explicita do usuario.

### 10.2. Tokens antes de valores soltos

Quando o projeto possuir variaveis CSS, Sass, Tailwind config, theme provider ou tokens, reutilize-os.

Evite espalhar valores arbitrarios de:

- cores;
- radius;
- sombras;
- espacamentos;
- tamanhos de fonte;
- z-index.

Se um novo token for realmente necessario, defina-o no local central apropriado.

### 10.3. Hierarquia

Cada pagina deve ter claramente:

- titulo principal;
- contexto/subtitulo quando necessario;
- acao primaria evidente;
- acoes secundarias menos dominantes;
- agrupamentos logicos;
- estados e resultados facilmente identificaveis.

### 10.4. Espacamento

Use a escala ja existente no projeto. Se nao existir uma escala, prefira progressao consistente baseada em multiplos de 4px/8px em vez de valores aleatorios.

### 10.5. Tipografia

Nao introduza uma nova familia tipografica sem necessidade.

Preserve a fonte atual do produto. Use os templates para referencia de peso, tamanho, contraste e hierarquia, nao para substituir automaticamente a fonte.

---

## 11. Cards e dashboards

Para cards de metricas:

- destaque o valor principal;
- mantenha label secundaria claramente inferior;
- use iconografia somente quando ajudar leitura;
- variacao positiva/negativa deve ter texto ou icone alem da cor;
- mantenha alturas e paddings consistentes;
- evite sombras exageradas;
- nao exiba metricas ficticias;
- em mobile, permita empilhamento natural.

Boas referencias:

- Horizon: `src/components/widget/Widget.tsx` e `src/app/admin/default/page.tsx`;
- Shadcn: `src/features/dashboard/`;
- Spark: `index.html`;
- InApp: `src/index.html`.

Para graficos:

- preserve a biblioteca ja usada no projeto;
- nao adicione outra biblioteca so por aparencia;
- mantenha legenda, unidades e periodo compreensiveis;
- garanta comportamento responsivo;
- nao transforme dados tabulares simples em grafico sem beneficio de leitura.

---

## 12. Tabelas administrativas

Tabelas devem priorizar legibilidade e operacao.

Preserve:

- colunas necessarias;
- filtros;
- ordenacao;
- paginacao;
- selecao;
- acoes;
- permissoes;
- estados de carregamento;
- estado vazio;
- mensagens de erro.

Ao melhorar:

- alinhe cabecalhos e dados;
- use largura coerente;
- evite excesso de colunas em mobile;
- use overflow horizontal quando apropriado;
- agrupe acoes secundarias em menu quando melhorar a densidade;
- mantenha a acao primaria visivel;
- badges devem possuir texto legivel;
- nao dependa somente de cor para status;
- preserve confirmacao para acoes destrutivas.

Referencias:

- `design/shadcn-admin-1.0.0/src/components/data-table/`
- `design/shadcn-admin-1.0.0/src/features/users/components/`
- `design/shadcn-admin-1.0.0/src/features/tasks/components/`
- `design/spark-admin-1.0.0/tables-basic.html`
- `design/inapp-1.0.0/src/inventory.html`
- `design/horizon-next-1.0.0/src/components/admin/data-tables/`

---

## 13. Formularios

Nunca sacrifique validacao ou semantica em nome do visual.

Preserve:

- `name` dos campos;
- `id` quando usado por label/JS;
- `value` e binding;
- mensagens de validacao;
- erros do backend;
- old input;
- required/disabled/readonly;
- mascaras;
- uploads;
- CSRF;
- metodo HTTP;
- action da rota;
- campos ocultos;
- dependencias entre campos.

Melhorias esperadas:

- labels sempre claras;
- helper text quando necessario;
- estados normal, focus, invalid, valid, disabled e readonly;
- foco visivel;
- espacamento consistente;
- largura de campo coerente com o dado;
- botoes primario/secundario bem diferenciados;
- erros proximos ao campo correspondente;
- agrupamento por contexto.

Referencias:

- `design/spark-admin-1.0.0/ui-forms.html`
- `design/inapp-1.0.0/src/create-product.html`
- `design/shadcn-admin-1.0.0/src/components/ui/form.tsx`
- `design/shadcn-admin-1.0.0/src/components/ui/input.tsx`
- `design/shadcn-admin-1.0.0/src/features/settings/`
- `design/shadcn-admin-1.0.0/src/features/auth/`

---

## 14. Botoes e acoes

Mantenha uma hierarquia consistente:

- primaria: principal acao da tela;
- secundaria/outline: alternativa;
- ghost/link: baixa enfase;
- destructive/danger: exclusao, rejeicao ou acao irreversivel.

Regras:

- nao use dois botoes primarios concorrentes sem motivo;
- acoes destrutivas devem ser visualmente distintas;
- icone sem texto so deve ser usado quando o significado for inequívoco e houver `aria-label`/tooltip quando necessario;
- mantenha hit area adequada;
- respeite disabled/loading;
- evite dupla submissao.

Referencias:

- `design/shadcn-admin-1.0.0/src/components/ui/button.tsx`
- `design/spark-admin-1.0.0/ui-buttons.html`
- `design/inapp-1.0.0/src/assets/scss/_button.scss`

---

## 15. Modais, drawers, dropdowns e confirmacoes

Antes de trocar um modal, confira:

- como abre;
- como fecha;
- se existe callback;
- quais dados sao carregados;
- se ha submit;
- se o foco precisa retornar ao gatilho;
- se existe confirmacao destrutiva;
- se o componente atual depende de Bootstrap/jQuery/JS proprio.

Em projetos Bootstrap, prefira adaptar visualmente o modal Bootstrap existente em vez de adicionar Radix apenas para reproduzir Shadcn.

Use drawer/sheet quando houver vantagem real em telas menores ou fluxos laterais.

Referencias conceituais:

- Shadcn `dialog.tsx`;
- Shadcn `alert-dialog.tsx`;
- Shadcn `sheet.tsx`;
- dialogs de `features/users` e `features/tasks`.

---

## 16. Navegacao, sidebar e topbar

Preserve:

- permissoes de menu;
- item ativo;
- submenus;
- contadores;
- links;
- logout;
- perfil;
- notificacoes;
- comportamento mobile;
- estados expandido/recolhido quando existentes.

Ao refatorar:

- nao hardcode permissao no frontend;
- nao altere route names sem necessidade;
- mantenha navegacao por teclado;
- garanta que sidebar mobile tenha overlay/fechamento apropriado;
- nao esconda a unica forma de acessar uma funcao importante.

Referencias:

- `design/shadcn-admin-1.0.0/src/components/layout/`
- `design/shadcn-admin-1.0.0/src/components/ui/sidebar.tsx`
- `design/horizon-next-1.0.0/src/components/sidebar/`
- `design/horizon-next-1.0.0/src/components/navbar/`
- `design/spark-admin-1.0.0/index.html`
- `design/inapp-1.0.0/src/assets/scss/_custom.scss`

---

## 17. Estados obrigatorios da interface

Sempre verifique se o componente precisa representar:

- carregando;
- vazio;
- sucesso;
- aviso;
- erro;
- bloqueado/desabilitado;
- sem permissao;
- pendente;
- rejeitado;
- aprovado;
- processamento assincromo;
- dados parciais.

Nao implemente somente o estado ideal da demonstracao visual.

Templates de referencia normalmente usam dados ficticios e nao representam todos os estados reais do produto. O sistema atual deve determinar quais estados precisam existir.

---

## 18. Responsividade

Toda melhoria visual deve considerar no minimo:

- celular pequeno;
- celular comum;
- tablet;
- desktop;
- desktop largo quando a tela tiver tabelas/dashboards.

Verifique especialmente:

- overflow horizontal;
- tabelas;
- botoes em grupo;
- modais;
- filtros;
- cards;
- sidebar;
- topbar;
- textos longos;
- valores monetarios;
- emails/identificadores;
- selects;
- inputs de data.

Nao resolva mobile apenas reduzindo fonte.

Reorganize layout quando necessario.

---

## 19. Acessibilidade

Toda alteracao deve preservar ou melhorar:

- HTML semantico;
- `label` associado ao campo;
- foco visivel;
- navegacao por teclado;
- `aria-*` quando necessario;
- texto alternativo em imagens relevantes;
- contraste adequado;
- mensagens de erro compreensiveis;
- status nao dependente apenas de cor;
- botoes com nome acessivel;
- ordem logica de foco.

Use Shadcn/Radix como boa referencia de comportamento, mas adapte os principios a stack atual.

---

## 20. JavaScript e comportamento

Nao troque bibliotecas sem necessidade.

Antes de alterar markup, procure seletores usados em JS:

- IDs;
- classes;
- `data-*`;
- query selectors;
- delegated events;
- listeners;
- Bootstrap data API;
- jQuery selectors;
- Alpine/Vue/React bindings quando existirem.

Se precisar mudar um seletor, atualize todos os consumidores e teste o fluxo completo.

Evite JavaScript apenas para efeitos que CSS resolve de forma confiavel.

---

## 21. Dependencias

Nao instale uma biblioteca apenas para reproduzir uma aparencia disponivel em CSS/Bootstrap/Tailwind atual.

Antes de adicionar dependencia, confirme:

1. o projeto nao possui equivalente;
2. o ganho e relevante;
3. o custo de bundle/manutencao e aceitavel;
4. a dependencia e compativel com a stack;
5. a tarefa realmente exige isso.

Adicionar React/Next/Tailwind/Radix/Chakra a um projeto Blade/Bootstrap somente para copiar um componente e proibido, salvo instrucao explicita do usuario.

---

## 22. Assets e identidade

Nao reutilize automaticamente:

- logos dos templates;
- nomes de produtos dos templates;
- avatares de demonstracao;
- textos de demonstracao;
- links externos de demonstracao;
- imagens decorativas sem relacao com o produto.

Use assets do sistema atual sempre que existirem.

Se um asset da referencia for realmente necessario, verifique licenca e impacto antes de copiar.

---

## 23. Licencas

As referencias Horizon, InApp e Shadcn presentes no pacote incluem licenca MIT. O README do Spark tambem declara cobertura MIT.

Ao copiar partes substanciais de codigo de terceiros, preserve os avisos de copyright/licenca exigidos pela licenca aplicavel.

Nao remova arquivos de licenca da biblioteca de referencia.

---

## 24. Seguranca e regras de negocio

Refatoracao visual nao autoriza alterar:

- autenticacao;
- autorizacao;
- validacao backend;
- sanitizacao;
- middleware;
- CSRF;
- ownership;
- escopo de consultas;
- regras financeiras;
- status de dominio;
- jobs;
- filas;
- webhooks;
- contratos de API.

Nunca mova para o frontend uma validacao que precisa existir no backend.

Nunca exponha segredo, token, credencial ou dado sensivel para atender uma necessidade visual.

---

## 25. Preservacao de contratos em Laravel/Blade

Em alteracoes visuais de views Blade, trate como contrato:

- `route(...)` e URLs;
- `@csrf`;
- `@method(...)`;
- nomes dos inputs;
- `old(...)`;
- `$errors`;
- `@error`;
- directives de permissao/autorizacao;
- condicionais de status;
- IDs/classes usados por scripts;
- atributos `data-*`;
- componentes Blade;
- includes;
- slots;
- variaveis vindas do controller.

Nao renomeie esses elementos apenas por estetica.

---

## 26. Politica de alteracao minima

Antes de editar, determine o menor conjunto de arquivos necessario.

Evite:

- reformatar arquivos sem relacao com a tarefa;
- trocar bibliotecas globais;
- alterar layout global para resolver uma unica tela;
- criar CSS global quando um escopo local resolve;
- duplicar um componente ja existente;
- criar abstracao antes de existir repeticao real;
- alterar backend quando o problema e apenas visual.

---

## 27. Validacao depois da implementacao

Depois de alterar a interface, valide conforme a stack permitir.

### Validacao funcional

- rota continua abrindo;
- formularios continuam submetendo;
- validacoes continuam funcionando;
- botoes e links executam as mesmas acoes;
- AJAX/fetch continua funcionando;
- modais/dropdowns continuam abrindo e fechando;
- filtros/paginacao continuam funcionando;
- permissoes continuam respeitadas.

### Validacao tecnica

Execute os comandos existentes e adequados ao projeto, por exemplo:

- testes relevantes;
- lint;
- build frontend;
- formatter somente nos arquivos tocados quando apropriado;
- testes de componentes;
- smoke test da rota.

Nao invente comandos. Descubra os scripts existentes no repositorio.

### Validacao visual

Quando houver navegador ou ferramenta de screenshot disponivel:

- compare antes/depois;
- verifique desktop e mobile;
- procure overflow;
- procure desalinhamento;
- confira estados de foco, erro, vazio e loading;
- confira modais e menus abertos.

Se nao houver ferramenta visual, realize inspecao estrutural cuidadosa e declare essa limitacao no resumo final.

---

## 28. Criterios de aceite para uma boa melhoria de design

Uma alteracao visual so deve ser considerada concluida quando:

- a funcionalidade original foi preservada;
- a tela ficou visualmente mais coerente;
- nao existem componentes de estilos conflitantes sem motivo;
- responsividade foi considerada;
- acessibilidade nao piorou;
- estados reais do sistema continuam representados;
- nao foram adicionadas dependencias desnecessarias;
- o codigo ficou igual ou mais facil de manter;
- o componente parece pertencer ao produto atual;
- a implementacao utiliza a referencia de `design/` de forma adaptada, nao cega.

---

## 29. Comportamentos proibidos

Nao:

- copiar uma pagina de demo inteira e substituir a tela atual sem mapeamento;
- trocar a stack do projeto por causa de um template;
- misturar componentes visuais das quatro referencias sem criterio;
- remover campos ou acoes porque nao existem no template;
- usar dados ficticios em lugar dos dados reais;
- remover validacoes para simplificar markup;
- quebrar hooks JavaScript silenciosamente;
- alterar rotas ou payloads sem necessidade;
- ocultar erro do backend para deixar a tela "limpa";
- usar apenas cor para comunicar estado;
- adicionar animacoes excessivas;
- adicionar sombras, gradientes e radius arbitrarios em cada componente;
- introduzir inline styles repetidos quando o projeto possui sistema de estilos;
- criar um segundo design system paralelo sem necessidade;
- modificar arquivos dentro de `design/` como forma principal de implementar a feature no sistema real.

---

## 30. Formato de decisao para tarefas de design

Quando a tarefa for relevante o bastante para exigir comparacao, o Codex deve conseguir justificar a implementacao com um resumo objetivo contendo:

- **Tela/fluxo mapeado:** arquivos principais encontrados.
- **Contrato preservado:** comportamentos que nao poderiam mudar.
- **Referencia escolhida:** componente/pagina dentro de `design/`.
- **Motivo da escolha:** compatibilidade, consistencia e custo.
- **Adaptacao realizada:** o que foi reaproveitado visualmente/comportamentalmente.
- **Validacao:** testes/build/smoke/screenshot executados.
- **Riscos ou limites:** somente fatos relevantes.

Nao exponha raciocinio interno detalhado ou cadeia de pensamento. Registre apenas evidencias verificaveis, alternativas relevantes, decisao tomada e validacao.

---

## 31. Uso de subagentes

Se o ambiente suportar subagentes, o Codex pode decidir autonomamente utiliza-los quando a tarefa envolver varias telas, varias stacks ou uma comparacao ampla da biblioteca de design.

Use subagentes apenas quando trouxerem ganho real de paralelismo ou cobertura, por exemplo:

- um para mapear o fluxo atual;
- um para localizar referencias equivalentes em `design/`;
- um para revisar responsividade/acessibilidade.

Para mudancas locais e pequenas, prefira trabalhar diretamente para evitar complexidade desnecessaria.

---

## 32. Regra final

**Antes de criar um novo componente visual, procure primeiro no sistema atual e depois na pasta `design/`. Antes de copiar um componente de `design/`, compare-o com o contrato funcional da tela. Antes de finalizar, prove que a mudanca preservou comportamento e melhorou consistencia.**
