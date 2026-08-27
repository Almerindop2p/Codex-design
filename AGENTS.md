# Codex - Regras de Design e Refatoracao Visual

## Escopo

Estas instrucoes valem para tarefas de UI/UX, refatoracao visual, modernizacao de telas, responsividade, padronizacao e reutilizacao de componentes.

A biblioteca visual de referencia fica em `design/`. As regras detalhadas ficam em `docs/DESIGN_RULES.md`.

**Para qualquer tarefa que envolva design, layout, componente visual ou refatoracao de frontend, leia `docs/DESIGN_RULES.md` antes de editar codigo.**

## Regra principal

**O sistema atual e a fonte da verdade funcional. `design/` e uma biblioteca de referencia visual e estrutural.**

- Preserve regras de negocio, rotas, payloads, permissoes, validacoes e comportamento.
- Nao troque a stack apenas para copiar um template.
- Nao substitua uma pagina inteira antes de mapear o fluxo atual.
- Nao remova campos, acoes ou estados porque nao existem na referencia.
- Quando aparencia e funcionamento entrarem em conflito, preserve o funcionamento e adapte o design.

## Biblioteca verificada

Existem quatro familias principais em `design/`:

1. `inapp-1.0.0` - Bootstrap 5 + HTML + Sass. Boa referencia para Blade/Bootstrap, inventario, formularios e layouts administrativos simples.
2. `spark-admin-1.0.0` - Bootstrap 5 + HTML/CSS/JS. Boa referencia para dashboard premium, sidebar escura, cards, tabelas, botoes e formularios.
3. `shadcn-admin-1.0.0` - React + TypeScript + Tailwind + Radix/shadcn. Boa referencia para comportamento, acessibilidade, tabelas avancadas, dialogs, drawers, formularios e estrutura de componentes.
4. `horizon-next-1.0.0` - Next/React + Tailwind. Boa referencia para dashboards, metricas, cards, graficos, grids, sidebar e navbar.

Nao misture as quatro identidades visuais sem criterio. Escolha a referencia mais compativel com a tela e com o sistema atual.

## Ordem de prioridade

Ao tomar uma decisao visual, respeite:

1. instrucao explicita do usuario;
2. regras de negocio e seguranca;
3. contrato funcional da tela atual;
4. padroes ja existentes no sistema;
5. componentes compartilhados existentes;
6. identidade/tokens atuais;
7. componente mais compativel de `design/`;
8. novo componente somente se as opcoes anteriores nao resolverem.

## Analise obrigatoria antes de editar

Antes de modificar a interface:

1. localize rota/URL, controller/action, middleware, view/componente raiz e layout;
2. localize CSS/SCSS/Tailwind e JavaScript relacionados;
3. identifique bibliotecas de UI ja instaladas;
4. registre o contrato funcional: forms, actions, methods, CSRF, nomes/IDs, `data-*`, AJAX, filtros, paginacao, modais, validacoes, permissoes e estados;
5. examine o design atual: hierarquia, espacamento, tipografia, cores, cards, tabelas, formularios, responsividade;
6. procure componentes equivalentes em `design/`;
7. compare candidatos por stack, comportamento, consistencia, responsividade, acessibilidade, risco e manutencao;
8. escolha a menor alteracao que entregue a melhoria solicitada.

Nao presuma arquivos, campos, rotas ou dependencias. Confirme no repositorio.

## Comparacao de componentes

Quando houver mais de uma referencia plausivel, compare:

- compatibilidade com a stack;
- compatibilidade funcional;
- consistencia com o produto;
- reutilizacao de componentes existentes;
- responsividade;
- acessibilidade;
- custo da mudanca;
- risco de regressao;
- manutencao futura.

Se necessario, use notas de 0 a 5. A escolha deve ser a de melhor equilibrio, nao simplesmente a mais bonita.

## Estrategias permitidas

Escolha uma estrategia proporcional ao problema:

- **Refino local:** melhorar espacos, tipografia, cores, estados e acabamento sem reestruturar a pagina.
- **Adaptacao de componente:** transportar o padrao visual/comportamental de `design/` para a stack atual.
- **Substituicao controlada:** trocar um componente preservando seu contrato funcional.
- **Extracao compartilhada:** extrair componente quando houver reutilizacao real.
- **Reestruturacao:** somente quando a composicao atual impedir a melhoria pedida.

## Compatibilidade por stack

Se o projeto for Laravel Blade + Bootstrap:

- prefira componentes locais;
- depois InApp/Spark;
- use Shadcn/Horizon como referencia conceitual;
- nao adicione React, Next, Radix ou Tailwind somente para copiar uma UI.

Se o projeto for React + Tailwind:

- prefira componentes locais;
- depois Shadcn/Horizon;
- use Spark/InApp como inspiracao quando util.

Se a stack for outra, descubra primeiro o que o projeto ja usa.

## Preservacao obrigatoria

Em mudancas visuais preserve, conforme aplicavel:

- rotas e URLs;
- `action` e `method` de formularios;
- CSRF/method spoofing;
- nomes, IDs e valores de campos;
- `old(...)`, erros e validacao backend;
- atributos `data-*`;
- seletores consumidos por JavaScript;
- AJAX/fetch;
- filtros, ordenacao e paginacao;
- permissoes e condicionais;
- modais/dropdowns;
- uploads;
- estados loading/vazio/sucesso/erro;
- comportamento mobile.

Em Blade, trate `route(...)`, `@csrf`, `@method`, `@error`, diretivas de autorizacao, includes, slots e variaveis do controller como contratos, nao como detalhes esteticos.

## Reutilizacao de `design/`

Ao usar uma referencia:

- leia o componente e seus estilos/dependencias reais;
- copie apenas o necessario;
- adapte para a tecnologia atual;
- remova dados ficticios, marcas e links de demo;
- preserve dados dinamicos e estados reais;
- nao transforme `design/` em dependencia runtime;
- nao modifique o template de referencia como substituto da implementacao real.

## Qualidade visual

- Reutilize tokens existentes antes de criar cores/radius/sombras/espacamentos novos.
- Preserve a fonte atual salvo instrucao explicita.
- Mantenha uma hierarquia clara: titulo, contexto, acao primaria, acoes secundarias e agrupamentos.
- Nao dependa somente de cor para status.
- Nao use decoracao que prejudique legibilidade ou operacao.
- Nao misture identidades Horizon/Spark/InApp/Shadcn aleatoriamente.

## Tabelas, formularios e acoes

Tabelas devem preservar filtros, paginacao, ordenacao, selecao, acoes, estados e permissoes. Em mobile, use reorganizacao ou overflow apropriado.

Formularios devem preservar nomes, IDs, binding, validacao, mensagens, required/disabled/readonly, mascaras, uploads, CSRF e rota de submit.

Botoes devem ter hierarquia clara: primary, secondary/outline, baixa enfase e destructive. Preserve loading/disabled e evite dupla submissao.

## Acessibilidade e responsividade

Toda alteracao deve preservar ou melhorar:

- HTML semantico;
- labels;
- foco visivel;
- teclado;
- nome acessivel de botoes;
- contraste;
- mensagens de erro;
- ordem de foco;
- estados que nao dependam apenas de cor.

Verifique celular, tablet e desktop, especialmente tabelas, filtros, grupos de botoes, modais, cards, sidebar e topbar.

## Dependencias

Nao instale biblioteca nova quando a stack atual consegue reproduzir o componente de forma confiavel.

Antes de adicionar dependencia, comprove que:

1. nao existe equivalente no projeto;
2. o ganho e relevante;
3. o custo de manutencao e aceitavel;
4. ha compatibilidade com a stack;
5. a tarefa realmente exige a dependencia.

## Seguranca

Design nao autoriza enfraquecer autenticacao, autorizacao, validacao backend, sanitizacao, CSRF, ownership, regras financeiras, jobs, filas, webhooks ou contratos de API.

Nunca mova para o frontend uma validacao obrigatoria do backend e nunca exponha segredos para resolver UI.

## Validacao obrigatoria

Depois da implementacao:

1. valide o fluxo funcional afetado;
2. execute testes/lint/build existentes e pertinentes;
3. faca smoke test da rota quando possivel;
4. verifique console/JS quando aplicavel;
5. valide desktop e mobile;
6. confira loading, vazio, sucesso, erro, disabled e estados de dominio relevantes;
7. se houver ferramenta visual, compare screenshots antes/depois.

Nao invente comandos: descubra os scripts existentes no repositorio.

## Resumo final esperado

Para mudancas relevantes, reporte de forma objetiva:

- tela/fluxo mapeado;
- contrato funcional preservado;
- referencia de `design/` escolhida;
- motivo da escolha;
- adaptacao realizada;
- validacoes executadas;
- riscos/limitacoes restantes.

Nao exponha cadeia de pensamento. Apresente somente evidencias, alternativas relevantes, decisao e resultados de validacao.

## Subagentes

Se o ambiente suportar subagentes, o Codex pode decidir autonomamente usa-los quando houver varias telas, stacks ou uma auditoria ampla. Para mudancas locais, prefira execucao direta.

## Regra final

**Antes de criar, procure no sistema atual e em `design/`. Antes de copiar, compare com o contrato funcional. Antes de concluir, valide que o comportamento foi preservado e que a interface ficou mais consistente.**
