# Especificação de User Stories e Critérios de Aceite — OnyOfertas

**Projeto:** OnyOfertas — Agregador Inteligente de Promoções  
**Documento:** User Stories & Acceptance Criteria (US & CA)  
**Versão:** 1.0  
**Data:** 14 de Setembro de 2026  
**Status:** Aprovado  

---

## 1. Introdução e Visão Geral

Este documento especifica as **User Stories (Histórias de Usuário)** e os respectivos **Critérios de Aceite (CA)** para o ecossistema **OnyOfertas**. A documentação visa orientar o desenvolvimento do sistema distribuído constituído por:
- **Frontend Headless:** Next.js (App Router, SSG/SSR/CSR, Tailwind CSS, Dark Mode First em Slate 900)
- **Backend Core API:** NestJS (Node.js, JWT Guards, Zod Validation)
- **Worker de Ingestão:** Node.js (`got-scraping`, `gramJS` / MTProto)
- **Banco de Dados:** Supabase (PostgreSQL, `pg_trgm`, RLS)
- **Motor de IA:** Google Gemini 1.5 Flash (JSON Schema / Structured Outputs)

### Personas do Sistema
- **[Visitante]** Usuário não autenticado que busca produtos, compara preços e navega no catálogo.
- **[Usuário Logado]** Usuário autenticado via Google OAuth que gerencia listas de cotação personalizadas.
- **[Administrador]** Gestor do sistema responsável por moderação, cadastro de categorias BJSON, whitelist de plataformas e monitoramento de canais.
- **[Worker / Bot]** Sistema autônomo responsável por interceptação, scraping, chamada de LLM e atualização do banco de dados.

---

## ÉPICO 1: Ingestão de Dados e Pipeline de Scraping

### US01 — Interceptação e Filtragem Inicial de Mensagens do Telegram
**Como** Worker de Ingestão (`gramJS` / MTProto)  
**Eu quero** capturar mensagens em tempo real dos canais do Telegram monitorados e realizar um filtro inicial de ruído  
**Para que** mensagens irrelevantes (conversas, anúncios sem link, produtos fora de categoria) sejam descartadas antes de qualquer processamento custoso de IA.

#### Critérios de Aceite:
- **CA01.1:** O Worker deve manter uma sessão persistente (Session String) via MTProto operando em modo somente-leitura, sem reconectar ou solicitar autenticação a cada inicialização.
- **CA01.2:** Apenas mensagens que contenham pelo menos um hiperlink e indicação de valor monetário (ex: "R$", "R$ ", "por apenas") devem passar no filtro heurístico inicial.
- **CA01.3:** O texto da mensagem deve ser normalizado (remoção de acentos e conversão para caixa baixa) e comparado com o cache em memória (Map TypeScript) do dicionário de palavras-chave das categorias cadastradas.
- **CA01.4:** Caso nenhuma palavra-chave de categoria ativa coincida com o texto da mensagem, a mensagem deve ser sumariamente ignorada e registrada em log silencioso sem consumir requisições à API da LLM.

---

### US02 — Resolução Paralela de URLs de Afiliados e Bypass de WAF/TLS
**Como** Worker de Ingestão  
**Eu quero** resolver links de afiliados encurtados ou mascarados em paralelo, contornando proteções anti-bot (WAF, Cloudflare, CloudFront) e redirecionamentos client-side  
**Para que** o sistema obtenha a URL real e limpa da loja de e-commerce e valide o produto contra a Whitelist de plataformas.

#### Critérios de Aceite:
- **CA02.1:** A resolução de múltiplos links de uma mesma mensagem deve ocorrer de forma concorrente utilizando `Promise.all` para evitar gargalos sequenciais.
- **CA02.2:** As requisições HTTP devem ser executadas através da biblioteca `got-scraping`, forjando assinaturas criptográficas de TLS e cabeçalhos de navegação idênticos aos de um navegador Google Chrome comercial para suprimir erros HTTP 403 (Forbidden).
- **CA02.3:** O Worker deve ler o corpo HTML retornado e aplicar expressões regulares (Regex) para capturar redirecionamentos executados via JavaScript (ex: `window.location`) ou tags `<meta http-equiv="refresh">`.
- **CA02.4:** O roteador de limpeza (`cleanStoreUrl`) deve aplicar regras específicas por domínio:
  - **Mercado Livre:** Extrair o parâmetro `go=` dentro da URL de verificação de segurança (`/gz/account-verification`).
  - **AliExpress:** Preservar o parâmetro `productIds=` e reconstruir a URL canônica `/item/[productId].html`.
  - **Amazon / Shopee / Kabum / Terabyte / Pichau:** Remover todos os parâmetros de rastreamento (`utm_source`, `aff`, `tag`, `smid`, etc.).
- **CA02.5:** Se a URL resolvida pertencer a uma rota ignorada (ex: `/coin-index`, `/cupons`, `/campaign`) ou a um domínio fora da Whitelist de Plataformas, o link deve ser descartado.

---

### US03 — Extração Semântica e Estruturação de Dados via LLM (Gemini 1.5 Flash)
**Como** Worker de Ingestão  
**Eu quero** submeter a oferta pré-limpa para a API do Google Gemini 1.5 Flash com o esquema JSON da categoria candidata  
**Para que** os dados brutos (nome, preço, cupons, forma de pagamento e especificações técnicas) sejam extraídos com 100% de precisão estrutural.

#### Critérios de Aceite:
- **CA03.1:** Quando houver múltiplas categorias candidatas para uma mesma mensagem (ex: menção a "Notebook", "RTX 5060" e "16GB DDR5"), o payload deve enviar os esquemas BJSON de todas as candidatas para a LLM.
- **CA03.2:** O System Prompt deve forçar a IA a isolar o **produto principal** da oferta, descartando componentes internos ou brindes ao selecionar a categoria vencedora.
- **CA03.3:** O parâmetro `response_mime_type: "application/json"` deve ser configurado exigindo retorno estrito em JSON, contendo:
  - `categoria_id`: ID da categoria selecionada.
  - `produto_nome`: Nome padronizado do equipamento.
  - `preco_avista`: Valor financeiro para pagamento à vista/PIX.
  - `preco_parcelado`: Valor financeiro e número de parcelas (se houver).
  - `cupom`: Código do cupom promocional extraído livremente do texto (ou `null`).
  - `loja_nome`: Nome da loja identificada.
  - `specs`: Objeto BJSON preenchido **exclusivamente** com as chaves definidas em `specs_schema` da categoria selecionada.
- **CA03.4:** Para respeitar a cota de requisições por minuto (RPM) da camada gratuita, o Worker deve aplicar uma fila assíncrona com espaçamento mínimo de 4 segundos entre chamadas à LLM.

---

### US04 — Funil de Identidade (Matching c/ Blindagem de Specs) e Desduplicação
**Como** Sistema (Worker + PostgreSQL)  
**Eu quero** aplicar um funil rigoroso de correspondência de produtos antes de salvar a oferta  
**Para que** pequenas variações de nome (ex: RTX 5060 vs RTX 5060 Ti) não poluam o catálogo nem misturem históricos de preços.

#### Critérios de Aceite:
- **CA04.1:** O sistema deve executar uma busca na tabela de Produtos utilizando a extensão `pg_trgm` (trigramas) do PostgreSQL para localizar produtos com similaridade de nome **superior a 90%**.
- **CA04.2:** Para cada produto retornado com similaridade > 90%, o sistema deve comparar o objeto JSONB `specs` extraído da oferta com o `specs` do produto existente, exigindo **100% de match** em todas as chaves técnicas.
- **CA04.3:** Se a oferta satisfizer "Similaridade de Nome > 90%" **E** "Specs Match == 100%":
  - A oferta é vinculada ao produto pré-existente.
  - Se a URL e a loja já constarem na tabela de ofertas para aquele produto, o registro não é duplicado, atualizando apenas o campo `last_seen_at`.
- **CA04.4:** Se a oferta não atingir os dois critérios simultaneamente, o registro deve ser encaminhado para a tabela/fila de **Candidatos** para curadoria do Administrador.

---

### US05 — Captura Automática de Imagem de Alta Resolução via Open Graph
**Como** Worker de Ingestão  
**Eu quero** extrair a URL da imagem oficial do produto diretamente da meta tag Open Graph (`og:image`) da página da loja  
**Para que** a plataforma ofereça um catálogo visual de alta qualidade com custo zero de armazenamento de mídia.

#### Critérios de Aceite:
- **CA05.1:** Durante a etapa de scraping com `got-scraping`, o Worker deve analisar o cabeçalho HTML e capturar o atributo `content` da tag `<meta property="og:image">`.
- **CA05.2:** A URL de imagem capturada deve ser salva na coluna `image_url` do produto ou oferta.
- **CA05.3:** O sistema é estritamente proibido de realizar upload ou download da imagem para buckets do Supabase, servindo a imagem no frontend diretamente via CDN/servidor de origem da loja.
- **CA05.4:** Caso a imagem Open Graph não seja localizada ou retorne erro, a oferta na fila de candidatos deve permitir que o Administrador informe manualmente uma URL de imagem válida.

---

## ÉPICO 2: Catálogo Headless, Navegação e PDP (Frontend Next.js)

### US06 — Navegação por Categorias Aninhadas e Mega Menu
**Como** [Visitante] / [Usuário Logado]  
**Eu quero** navegar por categorias organizadas hierarquicamente através de um navbar/mega menu dinâmico  
**Para que** eu encontre produtos e promoções organizados por nichos de mercado (ex: Informática > Hardware > Placas de Vídeo).

#### Critérios de Aceite:
- **CA06.1:** As categorias devem ser armazenadas no PostgreSQL utilizando a estrutura de lista de adjacências (*Adjacency List*) via coluna `parent_id`.
- **CA06.2:** A API do NestJS deve retornar a árvore hierárquica resolvida via query recursiva CTE (`WITH RECURSIVE`).
- **CA06.3:** O Next.js deve renderizar a Home e o Navbar utilizando Static Site Generation (SSG) para alta performance de carregamento.
- **CA06.4:** Ao cadastrar ou alterar uma categoria no painel administrativo, o NestJS deve disparar uma requisição para a rota `/api/revalidate` do Next.js, atualizando silenciosamente o HTML do SSG via *On-Demand Revalidation*.

---

### US07 — Busca, Filtragem e Ficha Técnica Dinâmica (`specs_schema`)
**Como** [Visitante]  
**Eu quero** filtrar os produtos de uma categoria com base em suas especificações técnicas e visualizar fichas técnicas padronizadas  
**Para que** eu compare características específicas de hardware (ex: filtrar placas com 12GB de VRAM ou soquete AM5).

#### Critérios de Aceite:
- **CA07.1:** Os filtros da barra lateral da listagem de produtos devem ser montados dinamicamente no frontend com base no objeto `specs_schema` da categoria ativa.
- **CA07.2:** As chaves de busca na URL devem utilizar identificadores curtos em *snake_case* (ex: `/hardware/processadores?socket=am5&cores=8`).
- **CA07.3:** Na Página de Detalhe do Produto (PDP), o Next.js deve cruzar o objeto bruto `produto.specs` (`{"socket": "AM5", "cores": 8}`) com o `categoria.specs_schema` (`{"socket": {"label": "Tipo de Soquete"}}`) para renderizar a tabela humanizada.
- **CA07.4:** Caso uma especificação no produto não exista no `specs_schema`, o sistema deve omitir a linha sem quebrar o layout.

---

### US08 — Página de Detalhe do Produto (PDP) e Histórico de Preços
**Como** [Visitante]  
**Eu quero** acessar a PDP de um produto e visualizar os dados consolidados de preço, gráfico histórico de 30 dias e a lista de ofertas ativas  
**Para que** eu avalie se o preço atual é realmente justo e decida em qual loja comprar.

#### Critérios de Aceite:
- **CA08.1:** A PDP deve ser renderizada via Server-Side Rendering (SSR) no Next.js para garantir indexação instantânea nos motores de busca (SEO).
- **CA08.2:** O topo da PDP deve exibir destaque para:
  - Menor Preço Histórico (últimos 30 dias).
  - Preço Médio (últimos 30 dias).
  - Preço Mais Recente (última oferta capturada).
- **CA08.3:** A página deve exibir um gráfico interativo de linha/dispersão mapeando todas as ofertas capturadas nos últimos 30 dias.
- **CA08.4:** A seção de ofertas deve listar cada loja com o preço, badges de pagamento (PIX, Boleto, Parcelamento), cupons destacados (com botão de cópia rápida) e link externo direcionando para a loja.

---

### US09 — Roteamento Plano e Amigável para SEO (`/p/[slug]`)
**Como** Sistema / Especialista em SEO  
**Eu quero** utilizar uma estrutura de rotas planas para páginas de produtos (ex: `/p/amd-ryzen-5-5600-a1b2`)  
**Para que** os links dos produtos permaneçam imutáveis e protegidos contra quebras caso a árvore de categorias seja reestruturada.

#### Critérios de Aceite:
- **CA09.1:** A coluna `slug` da tabela de Produtos deve armazenar apenas a string amigável enxuta composta por `[marca]-[modelo]-[hash_curto]`.
- **CA09.2:** O Next.js deve responder à rota `/p/[slug]` buscando o produto pelo slug único.
- **CA09.3:** O arquivo `sitemap.ts` do App Router deve consultar a API do NestJS para gerar dinamicamente o XML de sitemap listando todos os produtos ativos.

---

## ÉPICO 3: Experiência do Usuário e Listas de Cotação

### US10 — Autenticação Exclusiva via Google OAuth
**Como** [Visitante]  
**Eu quero** me autenticar na plataforma utilizando exclusivamente minha conta do Google  
**Para que** eu acesse recursos personalizados sem a necessidade de gerenciar senhas ou preencher formulários extensos.

#### Critérios de Aceite:
- **CA10.1:** A interface de login deve oferecer exclusivamente o botão "Entrar com o Google" utilizando o SDK `@supabase/ssr`.
- **CA10.2:** Formulários de e-mail/senha, recuperação de senha e cadastros manuais devem permanecer desativados no Supabase e na UI.
- **CA10.3:** Após a confirmação no Google OAuth, o Supabase deve registrar o usuário na tabela `auth.users` e emitir um token JWT assinado.
- **CA10.4:** O token JWT deve ser mantido em cookies `HttpOnly` seguros e enviado no cabeçalho `Authorization: Bearer <token>` em requisições para a API do NestJS.

---

### US11 — Gestão de Listas de Cotação (Carrinho Virtual Inteligente)
**Como** [Usuário Logado]  
**Eu quero** criar e gerenciar listas de produtos personalizadas  
**Para que** eu simule orçamentos de compras (ex: "Setup Gamer 2026") com salvamento automático na minha conta.

#### Critérios de Aceite:
- **CA11.1:** O usuário logado deve ser capaz de criar, renomear e excluir listas.
- **CA11.2:** Cada item da lista deve armazenar a referência do `product_id`, a quantidade desejada e a cotação selecionada.
- **CA11.3:** A tabela `user_lists` no Supabase deve ter a política de **Row Level Security (RLS)** ativada:
  ```sql
  CREATE POLICY "Acesso exclusivo do proprietário" 
  ON user_lists FOR ALL 
  USING (auth.uid() = user_id);
  ```
- **CA11.4:** Uma tentativa de leitura ou escrita com `user_id` divergente do JWT deve ser bloqueada diretamente no nível do PostgreSQL.

---

### US12 — Cotação Dinâmica da Lista (Preço Mínimo, Médio e Recente)
**Como** [Usuário Logado]  
**Eu quero** alterar a regra de cotação de preço de cada item da minha lista entre "Preço Mínimo", "Preço Médio" e "Preço Recente"  
**Para que** eu visualize o impacto no subtotal e identifique o custo total do meu projeto de compra.

#### Critérios de Aceite:
- **CA12.1:** Cada linha da lista de cotação deve conter um seletor dropdown com as opções:
  - **Menor Preço:** Seleciona a oferta ativa mais barata dos últimos 30 dias.
  - **Preço Médio:** Utiliza a média aritmética dos preços registrados nos últimos 30 dias.
  - **Preço Recente:** Utiliza a oferta com `created_at` mais atual.
- **CA12.2:** Ao alterar o seletor ou incrementar/decrementar a quantidade do produto, o subtotal do item e o total geral da lista devem ser recalculados dinamicamente no frontend sem recarregar a página.
- **CA12.3:** Se um produto da lista estiver no status "Sem ofertas no momento", o sistema deve exibir um alerta visual na linha e desconsiderar o valor no cálculo do subtotal total.

---

## ÉPICO 4: Painel Administrativo e Moderação

### US13 — Gestão da Fila de Candidatos (Moderação de Ofertas)
**Como** [Administrador]  
**Eu quero** acessar um painel de moderação para revisar ofertas que não atingiram os critérios automáticos de matching  
**Para que** eu aprove, rejeite ou vincule manualmente o anúncio ao produto correto sem poluir o banco de dados.

#### Critérios de Aceite:
- **CA13.1:** A tela de Candidatos deve listar a mensagem original do Telegram, a URL resolvida, os dados extraídos pela LLM e a lista de produtos com maior similaridade textual encontrados no banco.
- **CA13.2:** O Administrador deve ter 3 ações disponíveis para cada candidato:
  - **Aprovar como Novo Produto:** Cadastra um novo registro de produto no catálogo e vincula a oferta.
  - **Vincular a Existente:** Associa a oferta a um produto pré-existente selecionado manualmente.
  - **Rejeitar:** Descarta a oferta e marca o candidato como rejeitado.
- **CA13.3:** Ao aprovar ou vincular, o sistema deve atualizar imediatamente o catálogo do site.

---

### US14 — Gestão de Categorias, `specs_schema` e Dicionário de Palavras-Chave
**Como** [Administrador]  
**Eu quero** cadastrar e editar categorias, definindo a categoria pai, o objeto `specs_schema` BJSON e o array de palavras-chave  
**Para que** o Worker de ingestão e o frontend funcionem de forma dinâmica sem necessidade de edições no código-fonte.

#### Critérios de Aceite:
- **CA14.1:** O painel deve oferecer uma interface para criação e edição de categorias com suporte a hierarquia (`parent_id`).
- **CA14.2:** O campo `specs_schema` deve ser editável via construtor visual de campos (definindo chave, rótulo humanizado e tipo do dado: `string`, `number`, `boolean`).
- **CA14.3:** O campo `dictionary` deve aceitar um array de palavras-chave e sinônimos (ex: `["rtx", "placa de video", "gpu"]`).
- **CA14.4:** Salvar alterações em uma categoria deve disparar um webhook para o Worker atualizar seu cache em memória (`Map`) instantaneamente.

---

### US15 — Gestão da Whitelist de Plataformas
**Como** [Administrador]  
**Eu quero** cadastrar lojas e plataformas de e-commerce permitidas, informando nome, ícone, domínios válidos e caminhos a ignorar  
**Para que** o Worker filtre links indesejados antes de enviá-los para o processamento de IA.

#### Critérios de Aceite:
- **CA15.1:** O painel admin deve manter o CRUD da tabela `platforms`.
- **CA15.2:** Cada plataforma deve conter:
  - `name`: Nome oficial (ex: "Amazon Brasil").
  - `icon_url`: URL do ícone para exibição na PDP e ofertas.
  - `valid_domains`: Array de domínios aceitos (ex: `["amazon.com.br", "amzn.to"]`).
  - `ignored_paths`: Array de caminhos de URL sem produtos (ex: `["/gp/help", "/ap/signin"]`).
- **CA15.3:** Apenas links pertencentes a domínios de plataformas ativas devem ser processados no pipeline de ofertas.

---

### US16 — Gestão e Monitoramento de Canais do Telegram
**Como** [Administrador]  
**Eu quero** habilitar ou desabilitar os canais/grupos do Telegram monitorados pelo Worker  
**Para que** eu controle a origem do fluxo de ofertas e pause canais que estejam enviando mensagens com spam.

#### Critérios de Aceite:
- **CA16.1:** O painel admin deve listar os canais monitorados com nome, ID do Telegram, status (`ativo`/`inativo`) e data da última oferta capturada.
- **CA16.2:** Desativar um canal no painel deve fazer com que o Worker pare imediatamente de processar mensagens originadas daquele ID.

---

## ÉPICO 5: Regras de Sistema, Ciclo de Vida e Sincronização

### US17 — Ciclo de Vida de Ofertas (30 Dias) e Exibição em Cascata
**Como** Sistema (Cron Job / PostgreSQL)  
**Eu quero** expirar automaticamente ofertas com mais de 30 dias de criação sem apagar os produtos correspondentes  
**Para que** o histórico de preços permaneça atualizado e produtos antigos continuem indexados.

#### Critérios de Aceite:
- **CA17.1:** Uma rotina agendada (Cron Job diário ou pg_cron) deve marcar como inativas ofertas cujo `created_at` seja superior a 30 dias.
- **CA17.2:** As ofertas inativas continuam sendo utilizadas exclusivamente para a composição do gráfico do histórico de preços da PDP.
- **CA17.3:** Quando um produto tiver todas as suas ofertas expiradas (zero ofertas ativas), o produto **não deve ser removido** do banco de dados nem ter sua URL desindexada.
- **CA17.4:** O frontend deve exibir no card e na PDP do produto sem ofertas a flag visual **"Sem ofertas no momento"**, desabilitando botões de redirecionamento para compra.

---

### US18 — Observabilidade e Alertas de Falha Custo-Zero
**Como** [Administrador]  
**Eu quero** receber notificações instantâneas em um canal do Discord quando ocorrerem erros críticos no Worker ou no Scraping  
**Para que** eu identifique bloqueios de lojas ou falhas de IA sem precisar consultar logs de servidor continuamente.

#### Critérios de Aceite:
- **CA18.1:** O Worker deve integrar um serviço de disparo via Discord Webhook.
- **CA18.2:** Notificações de alerta devem ser disparadas nos seguintes cenários:
  - Respostas com código HTTP 403 persistentes de uma loja cadastrada.
  - Retorno de JSON inválido ou corrompido pela API da LLM.
  - Queda de conexão do Userbot do Telegram.
- **CA18.3:** O SDK do Sentry deve ser mantido no frontend (Next.js) no plano gratuito para capturar exceções de renderização no cliente.

---

## 2. Matriz de Rastreabilidade de Requisitos

| User Story | Requisito Relacionado | Componente Principal | Complexidade |
| :--- | :--- | :--- | :--- |
| **US01** | RF01 — Ingestão | Worker (`gramJS`) | Média |
| **US02** | RF01 / RNF02 — Scraping | Worker (`got-scraping`) | Alta |
| **US03** | RF02 — Extração LLM | Worker + Google Gemini | Alta |
| **US04** | RF03 — Matching | PostgreSQL (`pg_trgm` + JSONB) | Alta |
| **US05** | RNF01 — Open Graph | Worker + Frontend | Baixa |
| **US06** | RF07 / RNF03 — Categorias | Next.js SSG + NestJS | Média |
| **US07** | RN01 / RN03 — Specs BJSON | Next.js + NestJS | Média |
| **US08** | RF05 — PDP & Histórico | Next.js SSR + Chart.js | Média |
| **US09** | RNF03 — SEO & Slugs | Next.js App Router | Baixa |
| **US10** | RF08 — Autenticação | Supabase Auth (Google) | Baixa |
| **US11** | RF06 / RNF04 — Listas & RLS | Supabase DB + Next.js CSR | Média |
| **US12** | RF06 — Cotação Dinâmica | Frontend Next.js | Baixa |
| **US13** | RF04 — Fila Candidatos | NestJS + Next.js Admin | Média |
| **US14** | RF07 / RNF03 — Gestão Admin | NestJS + Next.js Admin | Média |
| **US15** | RF01 — Whitelist | NestJS + Worker | Baixa |
| **US16** | RF01 — Monitoramento | Worker + NestJS Admin | Baixa |
| **US17** | RN02 — Ciclo de Vida 30 dias| PostgreSQL (Cron) | Baixa |
| **US18** | RNF02 — Observabilidade | Worker + Discord Webhooks | Baixa |

---

*Documentação consolidada para o projeto OnyOfertas. Pronta para exportação e uso imediato no backlog de desenvolvimento.*
