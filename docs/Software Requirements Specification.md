# Especificação de Requisitos de Software (ERS)
## Projeto: OnyOfertas — Agregador Inteligente de Promoções
**Versão:** 1.0.0  
**Data:** 14/09/2026  
**Status:** Baseline Técnico Aprovado  
**Autor:** Equipe de Arquitetura & Engenharia de Software  

---

## Histórico de Revisões

| Versão | Data | Descrição das Alterações | Autor |
| :--- | :--- | :--- | :--- |
| **1.0.0** | 14/09/2026 | Consolidação final da ERS com arquitetura 100% TypeScript, pipeline de extração por LLM, roteamento anti-bot, design system e modelo de dados. | Arquitetura Ony |

---

## 1. Introdução e Visão Geral

### 1.1 Objetivo do Documento
Este documento de Especificação de Requisitos de Software (ERS) estabelece os requisitos funcionais, não funcionais, regras de negócio e a arquitetura técnica para a plataforma **OnyOfertas** (marca comercial **Ony**). O documento serve como contrato técnico e guia de implementação para os módulos de frontend, backend, worker de ingestão e banco de dados.

### 1.2 Escopo do Projeto
O **OnyOfertas** é um ecossistema apoiador a compras online focado em hardware e tecnologia. O sistema captura mensagens não estruturadas de grupos e canais de promoções do Telegram, resolve links mascarados/encurtados de afiliados, extrai e normaliza dados de produtos via Inteligência Artificial (LLM), desduplica ofertas e disponibiliza um catálogo analítico em interface *headless*.

#### Principais Recursos da Plataforma:
* **Navegação & Ficha Técnica:** Catálogo categorizado com suporte a busca, filtros dinâmicos e Páginas de Detalhes do Produto (PDP) contendo nome, imagem, menor valor histórico, valor médio, valor recente, histórico de preços de 30 dias e tabela técnica dinâmica.
* **Listas de Cotação (Carrinho Virtual):** Ferramenta para usuários criarem listas personalizadas de produtos com seletores de cotação (Preço Mínimo, Médio ou Recente) e cálculo em tempo real de subtotais.
* **Ingestão Autônoma:** Bot/Worker monitorando canais do Telegram via protocolo MTProto, com limpeza profunda de URLs e resolução de redirecionamentos.
* **Fila de Candidatos (Moderação Admin):** Mecanismo de blindagem do catálogo contra falsos positivos, enviando produtos inéditos ou divergentes para aprovação manual.

### 1.3 Definições, Acrônimos e Abreviaturas

* **BJSON / JSONB:** Binary JSON, tipo de dado relacional do PostgreSQL para armazenamento e consulta eficiente de objetos estruturados.
* **CSR:** *Client-Side Rendering* (Renderização no lado do cliente).
* **ISR:** *Incremental Static Regeneration* (Regeneração Estática Incremental no Next.js).
* **LLM:** *Large Language Model* (Modelo de Linguagem de Grande Porte - Google Gemini 1.5 Flash).
* **MTProto:** Protocolo de comunicação oficial do Telegram utilizado por aplicações cliente.
* **PDP:** *Product Detail Page* (Página de Detalhes do Produto).
* **RLS:** *Row Level Security* (Segurança em Nível de Linha do PostgreSQL/Supabase).
* **SSG:** *Static Site Generation* (Geração de Site Estático).
* **SSR:** *Server-Side Rendering* (Renderização no Lado do Servidor).
* **WAF:** *Web Application Firewall* (Sistemas anti-bot como Cloudflare e CloudFront).

---

## 2. Descrição Geral e Arquitetura do Sistema

### 2.1 Perspectiva do Produto e Arquitetura
O OnyOfertas adota uma **Arquitetura Orientada a Serviços/Eventos**, 100% desenvolvida no ecossistema **TypeScript / Node.js** para compartilhamento estrito de interfaces, utilitários e esquemas de validação (Zod). O sistema opera com custo zero de infraestrutura na fase de MVP através de planos gratuitos (*Free Tiers*).

```
 +-----------------------------------------------------------------------------------+
 |                                 FONTE DE DADOS                                    |
 |                         Canais/Grupos Telegram (MTProto)                          |
 +-----------------------------------------------------------------------------------+
                                           |
                                           v
 +-----------------------------------------------------------------------------------+
 |                             WORKER DE INGESTÃO (Node.js)                          |
 |  - Listener gramJS (Userbot)              - Whitelist de Plataformas              |
 |  - Scraping & TLS Bypass (got-scraping)   - In-Memory Cache de Categorias           |
 +-----------------------------------------------------------------------------------+
                       |                                       |
                       v                                       v
 +-----------------------------------+   +-------------------------------------------+
 |      MOTOR DE IA (Gemini API)     |   |         BANCO DE DADOS (Supabase/PG)      |
 |  - Prompts Dinâmicos por Categoria |   |  - Busca por Trigramas (pg_trgm > 90%)    |
 |  - Extração JSON (Price, Specs)   |   |  - Match de Specs JSONB (100%)            |
 +-----------------------------------+   |  - Politicas RLS (user_id = auth.uid())   |
                       |                 +-------------------------------------------+
                       +---------------------------------------^
                                                               |
                                                               v
 +-----------------------------------------------------------------------------------+
 |                                BACKEND API (NestJS)                               |
 |  - REST API & JWT Guard (Google OAuth)     - Service Role DB Access                |
 |  - On-Demand Revalidation Trigger         - Webhook de Atualização de Cache       |
 +-----------------------------------------------------------------------------------+
                                           |
                                           v
 +-----------------------------------------------------------------------------------+
 |                                FRONTEND (Next.js App Router)                      |
 |  - SSG: Home / Categorias (Revalidation)   - CSR: Listas & Painel Admin            |
 |  - SSR: PDP / Produtos (SEO)              - Design System Headless (Tailwind)     |
 +-----------------------------------------------------------------------------------+
```

### 2.2 Divisão de Camadas e Tecnologias

| Camada | Tecnologia | Responsabilidade |
| :--- | :--- | :--- |
| **Frontend** | Next.js (React) + Tailwind CSS | Interface *Headless*, renderização híbrida (SSG/SSR/CSR), componentes dinâmicos baseados no `specs_schema` BJSON das categorias. |
| **Backend Core** | NestJS (Node.js) | API RESTful, validação de tokens JWT (Supabase Auth), regras de negócio administrativas, triggers de revalidação de cache. |
| **Worker (Ingestão)** | Node.js + `got-scraping` + `gramJS` | Monitoramento passivo de canais do Telegram, desencurtamento de links, bypass de WAF/TLS, pipeline de extração e comunicação com a LLM. |
| **Banco de Dados** | PostgreSQL (Supabase) | Modelo relacional, tabelas JSONB para especificações técnicas, extension `pg_trgm` para similaridade textual e políticas RLS. |
| **Motor de IA** | Google Gemini 1.5 Flash | Extração semântica estruturada com modo JSON estrito, desambiguação de categorias e inferência de cupons/preços. |
| **Autenticação** | Supabase Auth (Google OAuth) | Gestão delegada de identidades, emissão de JWTs e eliminação de armazenamento de senhas locais. |

### 2.3 Restrições Globais de Arquitetura e Infraestrutura
1. **Stack 100% TypeScript:** Todo o código do ecossistema deve ser escrito em TypeScript, garantindo tipagem fim-a-fim.
2. **Armazenamento de Imagens Zero-Cost:** É estritamente proibido salvar arquivos de imagem em buckets de storage ou banco de dados. O sistema deve capturar a tag Open Graph (`<meta property="og:image">`) da página da loja e renderizá-la via CDN de origem.
3. **Imunidade a Sleep em Tiers Gratuitos:** Serviços hospedados no Render/Railway devem suportar requisições periódicas de aquecimento (*ping*) para mitigar tempos de inicialização (*cold start*).
4. **Air-Gap no Worker:** O Worker opera sem expor portas públicas desnecessárias, comunicando-se apenas via saída HTTP/MTProto e webhooks internos protegidos por chaves secretas.

---

## 3. Pipeline de Ingestão e Processamento Inteligente

### 3.1 Captura e Ingestão no Telegram
* **Userbot Passivo:** O Worker utiliza a biblioteca `gramJS` (MTProto) conectada a uma conta dedicada em modo estritamente leitura.
* **Persistência de Sessão:** A *Session String* é gerada localmente e mantida em variável de ambiente no servidor de produção, evitando solicitações repetidas de código SMS.

### 3.2 Resolução de URLs e Whitelist
1. **Extração de Links:** Regex varre o texto da mensagem isolando todas as URLs presentes.
2. **Resolução Paralela (`Promise.all`):** O Worker dispara requisições HTTP utilizando a biblioteca `got-scraping` (que forja a assinatura TLS e o cabeçalho de um navegador Chrome real) para seguir redirecionamentos HTTP e capturar redirecionamentos JavaScript/HTML (`<meta refresh>`, `window.location`).
3. **Roteamento por Domínio (`cleanStoreUrl`):**
   * **Mercado Livre:** Captura o parâmetro `go=` dentro das rotas de verificação (`/gz/account-verification`) e decodifica o link final.
   * **AliExpress:** Mantém obrigatoriamente o parâmetro de identificação `productIds=` ou reconstrói a URL `/item/{id}.html`.
   * **Amazon / Shopee / Kabum / Pichau / Terabyte:** Remove todos os parâmetros de rastreamento de afiliados (`?utm_source=`, `&tag=`, `&aff=`).
4. **Filtragem por Whitelist:** A URL resolvida é comparada com a tabela de **Plataformas**. Links direcionados a domínios não cadastrados ou que coincidam com `paths_ignorados` (ex: `/coin-index`, `/cupons`) são descartados.

### 3.3 Processamento LLM (Gemini 1.5 Flash)
* **Triagem Local de Categorias:** O Worker consulta seu cache em memória (`Map<string, Category>`) e cruza palavras-chave normalizadas (`NFD` + lowercase) com a mensagem.
* **Payload Dinâmico:** As categorias candidatas e seus respectivos esquemas de especificações (`chaves_esperadas`) são injetados no *System Prompt*.
* **Extração Estruturada:** A LLM retorna obrigatoriamente um JSON estrito contendo: `categoria_id`, `nome_produto`, `preco_pix`, `preco_parcelado`, `condicoes`, `cupons`, `especificacoes` (JSON) e `sucesso` (boolean).
* **Desambiguação de Hierarquia:** Caso o texto mencione múltiplos itens (ex: "Notebook Acer com RTX 3060 e 16GB RAM"), a LLM é instruída a selecionar a categoria do produto principal (Notebook) em vez dos componentes isolados.

### 3.4 Resolução de Identidade (Funil de Matching)
Para evitar que variações sutis de produtos (ex: "RTX 5060" e "RTX 5060 Ti") sejam unificadas incorretamente, o sistema aplica o seguinte funil:

```
                  [ Nova Oferta Processada ]
                              |
                              v
             +----------------------------------+
             | Busca Textual no Postgres (pg_trgm)|
             |      Similaridade Nome > 90%     |
             +----------------------------------+
                              |
                     +--------+--------+
                     |                 |
                   (SIM)             (NÃO)
                     |                 |
                     v                 v
     +-------------------------------+ |
     | Match de Specs JSONB (100%)?  | |
     +-------------------------------+ |
                     |                 |
            +--------+--------+        |
            |                 |        |
          (SIM)             (NÃO)      |
            |                 |        |
            v                 v        v
   [ Associa Oferta ]   [ Encaminha para Fila ]
   [ Atualiza Data  ]   [   de CANDIDATOS     ]
```

---

## 4. Requisitos Funcionais (RF)

| ID | Nome do Requisito | Descrição Detalhada | Prioridade | Critérios de Aceite |
| :--- | :--- | :--- | :--- | :--- |
| **RF01** | Ingestão Telegram | O Worker deve capturar mensagens recebidas nos canais/grupos monitorados via protocolo MTProto sem gerar mensagens no canal. | Alta | Mensagens capturadas em tempo real com lag < 2 segundos. |
| **RF02** | Resolução de Links | O sistema deve seguir redirecionamentos de encurtadores/afiliados e remover parâmetros de rastreamento usando `got-scraping`. | Alta | Taxa de resolução bem-sucedida > 98% sem erros 403 por TLS. |
| **RF03** | Whitelist de Lojas | O Worker deve comparar as URLs resolvidas com a tabela de Plataformas ativas, descartando links fora da whitelist ou em caminhos ignorados. | Alta | URLs não autorizadas descartadas antes da chamada à LLM. |
| **RF04** | Extração via LLM | O Worker deve submeter o texto da oferta pré-filtrado ao Gemini 1.5 Flash para extração em JSON estrito. | Alta | Retorno em formato JSON válido contendo preço, produto, cupons e specs. |
| **RF05** | Matching e Desduplicação | Vincular automaticamente ofertas a produtos cadastrados se Similaridade de Nome > 90% AND Specs = 100%. Se idêntico, atualiza `last_seen_at`. | Alta | Zerar duplicatas de ofertas do mesmo canal e evitar mescla de produtos distintos. |
| **RF06** | Fila de Candidatos | Ofertas que não atingirem os critérios de matching automático devem ser enviadas à tabela `candidate_offers` para moderação. | Alta | Interface admin permite aprovar (cria produto), vincular (associa a produto existente) ou rejeitar. |
| **RF07** | Página de Produto (PDP) | Apresentar PDP *Headless* com imagem Open Graph, menor preço, preço médio, histórico gráfico de 30 dias, ofertas ativas e tabela técnica. | Alta | PDP renderizada via SSR com suporte a SEO e dados atualizados em tempo real. |
| **RF08** | Listas de Cotação | Permitir que usuários autenticados criem listas de compras, adicionem produtos e escolham o tipo de cotação (Mínimo, Médio ou Recente). | Média | Subtotal da lista calculado dinamicamente com base no tipo de cotação selecionado. |
| **RF09** | Gestão de Categorias | O painel admin deve permitir CRUD de categorias em árvore (`parent_id`) e configuração do objeto `specs_schema` BJSON. | Alta | Alteração em categorias envia webhook para invalidar cache do Worker e do Next.js. |
| **RF10** | Autenticação Google | Permitir login exclusivo via Google OAuth processado pelo Supabase Auth no frontend e validado por Guards no NestJS. | Alta | Usuário autenticado recebe JWT válido; rotas privadas bloqueadas sem o token. |
| **RF11** | Painel de Plataformas | Permitir cadastrar plataformas/lojas com nome, URL do ícone, domínios válidos e caminhos a ignorar. | Média | Filtros de whitelist atualizados dinamicamente pelo Worker. |
| **RF12** | Filtros Dinâmicos | O frontend deve renderizar os filtros da listagem de produtos dinamicamente com base nas chaves contidas no `specs_schema` da categoria. | Média | Filtros geram parâmetros limpos na URL (ex: `?socket=AM5`). |

---

## 5. Requisitos Não Funcionais (RNF)

### RNF01 — Extração de Imagens Zero-Cost (Desempenho e Custo)
O sistema não deve armazenar imagens localmente. O Worker deve extrair a tag `<meta property="og:image">` da página do produto e salvar apenas a URL de texto no banco de dados. O frontend renderiza a imagem diretamente da fonte original.

### RNF02 — Resiliência Anti-Bot e TLS Fingerprinting
O mecanismo de scraping do Worker deve utilizar a biblioteca `got-scraping` para emular a assinatura de cabeçalho e TLS de navegadores comerciais (Google Chrome), contornando proteções Cloudflare/CloudFront (status HTTP 403).

### RNF03 — Estrutura de Rotas e SEO Plano
O banco de dados deve armazenar apenas a identificação única do slug do produto (ex: `amd-ryzen-5-5600-a1b2`). O roteamento no Next.js deve ser plano (`/p/[slug]`), garantindo que mudanças na árvore de categorias não quebrem URLs já indexadas pelos motores de busca.

### RNF04 — Segurança e Isolamento de Dados (RLS)
Todas as tabelas contendo dados de usuários (ex: `user_lists`, `user_list_items`) devem ser protegidas por políticas de *Row Level Security* (RLS) no PostgreSQL, garantindo que `user_id = auth.uid()`.

### RNF05 — Desempenho de Renderização (Estratégia Híbrida Next.js)
* **SSG (Static Site Generation):** Aplicado à página inicial (Home) e páginas de listagem de categorias, utilizando *On-Demand Revalidation* disparado via webhook do NestJS.
* **SSR (Server-Side Rendering):** Aplicado às Páginas de Detalhes do Produto (PDP) para garantir indexação por buscadores e dados de preços em tempo real.
* **CSR (Client-Side Rendering):** Aplicado às interfaces autenticadas (Listas do Usuário e Painel Administrativo).

### RNF06 — Observabilidade Custo Zero
* **Discord Webhooks:** O Worker deve enviar notificações automáticas para um canal privado no Discord em caso de falhas consecutivas de scraping (403) ou respostas inválidas da LLM.
* **Sentry (Free Tier):** O frontend Next.js e a API NestJS devem capturar e reportar exceções não tratadas para a plataforma Sentry.

---

## 6. Regras de Negócio (RN)

* **RN01 — Ciclo de Vida de Ofertas (30 Dias):** Ofertas com data de registro (`created_at`) superior a 30 dias deixam de ser exibidas no catálogo de ofertas ativas e deixam de compor os cálculos de preço atual. Seus dados permanecem registrados exclusivamente para alimentar o gráfico de histórico de preços da PDP.
* **RN02 — Retenção em Cascata ("Sem Ofertas"):** Quando todas as ofertas de um produto expiram (ultrapassam 30 dias), o registro do produto **não é excluído** do banco de dados. O produto permanece ativo e indexado, exibindo a flag visual "Sem ofertas no momento" no frontend.
* **RN03 — Abstração Headless (Separação Apresentação x Dados):**
  * A tabela de **Produtos** armazena os dados brutos extraídos no formato JSONB: `{"socket": "AM4", "cores": 8}`.
  * A tabela de **Categorias** armazena o mapeamento legível no campo `specs_schema`: `{"socket": {"label": "Tipo de Soquete"}, "cores": {"label": "Quantidade de Núcleos"}}`.
  * O cruzamento visual dos rótulos ocorre exclusivamente no tempo de execução do frontend.
* **RN04 — Desduplicação por Timestamp (`last_seen_at`):** Se a mesma oferta for identificada em múltiplos canais do Telegram dentro do período de validade, o sistema não cria um novo registro de oferta, apenas atualiza o campo `last_seen_at` da oferta existente.
* **RN05 — Desambiguação Semântica:** Em mensagens contendo múltiplos componentes (ex: "Notebook Gamer Acer com RTX 3060"), a IA deve obrigatoriamente classificar o produto na categoria do item principal (Notebook) e armazenar os demais componentes no objeto de especificações técnicas.
* **RN06 — Whitelist Rígida:** Ofertas direcionadas a domínios não cadastrados na tabela de Plataformas são rejeitadas imediatamente na fase de pré-processamento, zerando chamadas desnecessárias à API da LLM.

---

## 7. Arquitetura de Dados e Esquema do Banco (PostgreSQL / Supabase)

### 7.1 Diagrama Entidade-Relacionamento (Visão Lógica)

```
 +-------------------+        +-------------------+        +-------------------+
 |    CATEGORIAS     |        |    PLATAFORMAS    |        |     PRODUTOS      |
 +-------------------+        +-------------------+        +-------------------+
 | id (PK)           |<---+   | id (PK)           |<---+   | id (PK)           |<---+
 | nome              |    |   | nome              |    |   | categoria_id (FK) |----+
 | slug              |    |   | icone_url         |    |   | nome              |
 | parent_id (FK)    |----+   | dominios_validos  |    |   | marca             |
 | specs_schema(JSON)|        | paths_ignorados   |    |   | slug              |
 +-------------------+        +-------------------+    |   | specs (JSONB)     |
                                                       |   +-------------------+
                                                       |             ^
                                                       |             | (1:N)
 +-------------------+                                 |   +-------------------+
 |     USUÁRIOS      |                                 |   |      OFERTAS      |
 +-------------------+                                 |   +-------------------+
 | id (PK)           |<---+                            |   | id (PK)           |
 | email             |    |                            +---| plataforma_id (FK)|
 | nome              |    |                            +---| produto_id (FK)   |
 +-------------------+    |                                | preco_pix         |
          ^               |                                | preco_parcelado   |
          | (1:N)         |                                | cupons            |
 +-------------------+    |                                | url_limpa         |
 |   USER_LISTS      |    |                                | og_image_url      |
 +-------------------+    |                                | created_at        |
 | id (PK)           |    |                                | last_seen_at      |
 | user_id (FK)      |----+                                +-------------------+
 | nome_lista        |                                               ^
 +-------------------+                                               |
          ^                                                +-------------------+
          | (1:N)                                          | CANDIDATE_OFFERS  |
 +-------------------+                                     +-------------------+
 | USER_LIST_ITEMS   |                                     | id (PK)           |
 +-------------------+                                     | raw_text          |
 | id (PK)           |                                     | extracted_data    |
 | list_id (FK)      |                                     | status_moderacao  |
 | produto_id (FK)   |------------------------------------>| created_at        |
 | quantidade        |                                     +-------------------+
 | cotacao_tipo      |
 +-------------------+
```

### 7.2 Estrutura Detalhada das Tabelas

#### Tabela: `categories`
* `id` (UUID, PK)
* `name` (VARCHAR(100), NOT NULL)
* `slug` (VARCHAR(100), UNIQUE, NOT NULL)
* `parent_id` (UUID, FK -> `categories.id`, NULLABLE) — Estrutura de árvore (Adjacency List).
* `specs_schema` (JSONB, NOT NULL) — Dicionário de chaves e rótulos de exibição.

#### Tabela: `platforms`
* `id` (UUID, PK)
* `name` (VARCHAR(100), NOT NULL)
* `icon_url` (TEXT, NOT NULL)
* `valid_domains` (TEXT[], NOT NULL) — Ex: `['aliexpress.com', 'pt.aliexpress.com']`.
* `ignored_paths` (TEXT[], DEFAULT '{}') — Ex: `['/coin-index', '/cupons']`.

#### Tabela: `products`
* `id` (UUID, PK)
* `category_id` (UUID, FK -> `categories.id`, NOT NULL)
* `name` (VARCHAR(255), NOT NULL)
* `brand` (VARCHAR(100), NOT NULL)
* `slug` (VARCHAR(255), UNIQUE, NOT NULL) — Ex: `amd-ryzen-5-5600-a1b2`.
* `specs` (JSONB, NOT NULL) — Objeto de valores brutos extraídos pela IA.
* `created_at` (TIMESTAMPTZ, DEFAULT NOW())

#### Tabela: `offers`
* `id` (UUID, PK)
* `product_id` (UUID, FK -> `products.id`, NOT NULL)
* `platform_id` (UUID, FK -> `platforms.id`, NOT NULL)
* `price_pix` (NUMERIC(10,2), NOT NULL)
* `price_installments` (NUMERIC(10,2), NULLABLE)
* `installment_details` (VARCHAR(100), NULLABLE) — Ex: "12x s/ juros".
* `coupons` (TEXT[], DEFAULT '{}')
* `clean_url` (TEXT, NOT NULL)
* `og_image_url` (TEXT, NOT NULL)
* `created_at` (TIMESTAMPTZ, DEFAULT NOW())
* `last_seen_at` (TIMESTAMPTZ, DEFAULT NOW())

#### Tabela: `candidate_offers`
* `id` (UUID, PK)
* `raw_text` (TEXT, NOT NULL)
* `extracted_data` (JSONB, NOT NULL)
* `suggested_product_id` (UUID, FK -> `products.id`, NULLABLE)
* `status` (VARCHAR(20), DEFAULT 'PENDING') — `PENDING`, `APPROVED`, `REJECTED`.
* `created_at` (TIMESTAMPTZ, DEFAULT NOW())

#### Tabela: `user_lists`
* `id` (UUID, PK)
* `user_id` (UUID, NOT NULL) — Referência ao `auth.users` do Supabase.
* `name` (VARCHAR(100), NOT NULL)
* `created_at` (TIMESTAMPTZ, DEFAULT NOW())

#### Tabela: `user_list_items`
* `id` (UUID, PK)
* `list_id` (UUID, FK -> `user_lists.id`, ON DELETE CASCADE)
* `product_id` (UUID, FK -> `products.id`)
* `quantity` (INTEGER, DEFAULT 1)
* `quote_type` (VARCHAR(20), DEFAULT 'MIN') — `MIN`, `AVG`, `RECENT`.

---

## 8. Design System e Identidade Visual (Marca Ony)

### 8.1 Conceito da Marca e Posicionamento
A marca **Ony** adota um tom de voz **utilitário, analítico e transparente**. A interface é projetada sob a premissa ***Dark Mode First***, reduzindo a fadiga visual e priorizando a legibilidade de tabelas de especificações técnicas, gráficos de dispersão financeira e tags de cupons.

### 8.2 Tokens de Cores e Aplicação

| Categoria Token | Nome da Cor | Código Hex / Tailwind | Aplicação no Sistema |
| :--- | :--- | :--- | :--- |
| **Ação Primária** | Verde Esmeralda | `#10B981` (`emerald-500`) | Menor preço histórico, aprovação de oferta, botões de ação e status ativo. |
| **Secundária / Destaque**| Azul Elétrico | `#2563EB` (`blue-600`) | Elementos de tecnologia, escudos de dados, links e realce de marca. |
| **Fundo de Interface** | Cinza Chumbo | `#0F172A` (`slate-900`) | Fundo principal da aplicação (*Dark Mode First*). |
| **Superfície de Cards** | Slate Escuro | `#1E293B` (`slate-800`) | Superfície de cards de produtos, tabelas e modais. |
| **Alerta / Expiração** | Laranja Neon | `#F97316` (`orange-500`) | Cupons prestes a expirar, alertas de moderação e divergências técnicas. |

### 8.3 Tipografia e UI Tokens
* **Fonte Principal (Navegação & Interface):** `Inter` (Google Fonts) — Utilizada em títulos, menus, botões e textos corridos devido à sua alta legibilidade em telas densas.
* **Fonte Monospaçada (Dados e Cupons):** `JetBrains Mono` — Utilizada estritamente para exibição de códigos de cupons, valores numéricos de preços e tabela de especificações técnicas.
* **Arredondamento Padrão:** `rounded-lg` (8px) para cards, botões e campos de entrada.
* **Elevação / Sombras:** `shadow-md` e `shadow-lg` para destacar o carrinho flutuante de cotação e modais.

### 8.4 Logotipo e Isotipo
* **Nome Comercial:** `Ony` (Capitalização mista equilibrando seriedade e acessibilidade).
* **Isotipo (Ícone):** Unificação geométrica de uma **etiqueta de preço** (em Azul Elétrico) cruzada por um **gráfico de linha com tendência de queda** (em Verde Esmeralda) e um ***checkmark* de verificação** integrado no núcleo da letra 'O'.

---

## 9. Matriz de Riscos e Estratégia de Mitigação

| Risco Identificado | Impacto | Mitigação Arquitetural Projetada |
| :--- | :--- | :--- |
| **Bloqueio de IP / Anti-Spam no Telegram** | Alto | Utilização de Userbot passivo (MTProto) operando estritamente em modo leitura. Entrada espaçada em novos canais e persistência de sessão local. |
| **Bloqueio WAF (Status 403) nas Lojas** | Alto | Substituição do `fetch` nativo pela biblioteca `got-scraping`, forjando assinaturas TLS de navegadores Chrome legítimos. |
| **Custo Excessivo de Tokens da LLM** | Média | Whitelist pré-LLM no Worker descartando links irrelevantes; envio de esquemas JSON restritos injetados apenas para a categoria detectada. |
| **Aproveitamento de Limites Free Tier (Sleep)** | Média | Execução de rotina de *ping* (cron-job.org) a cada 10 minutos nas instâncias web; On-Demand Revalidation no Next.js para manter o site rápido. |
| **Poluição do Catálogo por Alucinação da IA** | Alto | Funil de validação exigindo Similaridade de Nome > 90% AND Match de Specs JSONB = 100%. Falhas redirecionadas para a Fila de Candidatos. |

---

**Aprovação Técnica:**  
*Engenharia de Software & Arquitetura — Projeto OnyOfertas*
