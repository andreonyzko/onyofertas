# Documento de Arquitetura de Software (DAS) - Projeto OnyOfertas

**Versão:** 1.0.0  
**Data:** 14 de Setembro de 2026  
**Status:** Aprovado / Arquitetura Base  
**Autor:** Equipe de Arquitetura OnyOfertas  
**Tecnologia:** Stack 100% TypeScript (Next.js, NestJS, Supabase, Google Gemini 1.5 Flash, Node.js Worker)

---

## 1. Visão Geral e Objetivos Arquiteturais

### 1.1 Contexto do Sistema
O **OnyOfertas** (ou simplesmente **Ony**) é um agregador inteligente e autônomo de promoções de e-commerce. O sistema capta mensagens não estruturadas disseminadas em canais do Telegram, resolve redirecionamentos de links de afiliados, burla proteções WAF/anti-bot de grande porte, e utiliza Inteligência Artificial Generativa (LLM) para extrair metadados estruturados, convertendo fluxos caóticos de dados em um catálogo estruturado, comparável e otimizado para SEO.

```
+-------------------+      +----------------------+      +----------------------+
|  Canais Telegram  | ---> |  Worker Ingestão     | ---> |  Google Gemini LLM   |
| (Mensagens Brutas)|      |  (MTProto + Scraper) |      | (Extração BJSON)     |
+-------------------+      +----------------------+      +----------------------+
                                                                   |
                                                                   v
+-------------------+      +----------------------+      +----------------------+
|  Next.js Frontend | <--- |  Supabase Postgres   | <--- |  NestJS API Core     |
|  (App Router/SEO) |      | (RLS + pg_trgm)      |      | (Matching Engine)    |
+-------------------+      +----------------------+      +----------------------+
```

### 1.2 Princípios Arquiteturais Orientadores
1. **Zero-Cost First (Infraestrutura sem Custo):** A arquitetura foi estritamente dimensionada para operar dentro dos limites gratuitos (*free tiers*) de plataformas gerenciadas (Supabase, Vercel/Render, Gemini API), mitigando custos operacionais sem comprometer a escalabilidade inicial.
2. **Catálogo Headless e Esquema Flexível (BJSON):** Separação total da oferta temporária (30 dias) em relação ao produto canônico. Especificações técnicas são armazenadas em `JSONB` com esquemas dinâmicos, permitindo comparação precisa sem rigidez de schema de tabelas SQL tradicionais.
3. **Resiliência e Sanidade Clínico-Cadastral:** Nenhuma informação poluída ou mal formatada entra no catálogo público. O pipeline aplica limpezas profundas em URLs, verificação rigorosa por whitelist de plataformas e validação estrita de tipos via Zod.
4. **Isolamento de Responsabilidades (Micro-Serviços Lógicos):** Separação clara entre a captura/scraping contínuo (Worker Node.js), as regras de negócio/API (NestJS), a persistência/segurança de dados (Supabase) e a apresentação/SEO (Next.js).
5. **Estratégia Dark-Mode First & Design System Consistente:** Interface moderna com foco em performance, acessibilidade e conversão, utilizando Slate 900, Verde Esmeralda e Azul Elétrico.

---

## 2. Visão de Contexto (C4 - Nível 1)

### 2.1 Diagrama de Contexto do Sistema

```mermaid
C4Context
    title Diagrama de Contexto de Sistema (Nível 1) - OnyOfertas

    Person(user, "Usuário Final", "Navega pelas ofertas, compara preços históricos, cria listas de favoritos.")
    Person(admin, "Administrador", "Gerencia a whitelist de plataformas e modera a Fila de Candidatos.")

    System(ony, "Sistema OnyOfertas", "Agregador autônomo de ofertas e catálogo inteligente.")

    System_Ext(telegram, "Telegram MTProto API", "Fonte de dados primária contendo mensagens de ofertas.")
    System_Ext(ecommerce, "Lojas & Agregadores", "Plataformas de e-commerce destino (Amazon, Shopee, Mercado Livre, etc.).")
    System_Ext(gemini, "Google Gemini 1.5 Flash", "Provedor de LLM para extração semântica de especificações e marcas.")

    Rel(user, ony, "Acessa ofertas, pesquisa produtos e gerencia listas", "HTTPS / WSS")
    Rel(admin, ony, "Modera produtos candidatos e configura plataformas", "HTTPS")
    Rel(ony, telegram, "Captura mensagens em tempo real via Userbot", "MTProto Protocol")
    Rel(ony, ecommerce, "Extrai metadados Open Graph e resolve URLs finais", "HTTPS")
    Rel(ony, gemini, "Envia texto/HTML limpo para estruturação JSON", "HTTPS / REST")
```

---

## 3. Visão de Contêineres (C4 - Nível 2)

O ecossistema OnyOfertas é subdividido em 4 contêineres principais construídos em TypeScript:

```mermaid
C4Container
    title Diagrama de Contêineres (Nível 2) - OnyOfertas

    Container(frontend, "Next.js Web Frontend", "TypeScript, Next.js 14, Tailwind CSS", "Apresenta o catálogo público, roteamento SEO /p/[slug], renderização híbrida ISR/SSR/CSR.")
    Container(api, "NestJS API Core", "TypeScript, NestJS, Node.js", "Expõe endpoints REST, executa o Matching Engine de produtos e gerencia a autenticação JWT.")
    Container(worker, "Ingestion Worker", "TypeScript, Node.js, gramJS, got-scraping", "Escuta canais Telegram, resolve encurtadores/afiliados, desvia de WAF/TLS e chama a LLM.")
    
    ContainerDb(database, "Supabase Postgres", "PostgreSQL 15, RLS, pg_trgm", "Armazena produtos, ofertas, histórico de preços, candidates e regras de segurança RLS.")
    System_Ext(llm, "Google Gemini API", "LLM Flash 1.5", "Processa o texto limpo da oferta e retorna JSON estrito conforme o schema esperado.")

    Rel(worker, database, "Lê plataformas e grava novos Candidatos/Ofertas", "SQL / Supabase JS Client")
    Rel(worker, llm, "Envia prompt de extração semântica", "HTTPS REST")
    Rel(api, database, "Executa queries, procedures SQL e valida RLS", "SQL / Prisma ou Supabase Client")
    Rel(frontend, api, "Consome dados dinâmicos e autenticação", "HTTPS / REST")
    Rel(frontend, database, "Leitura direta de produtos públicos (opcional via RLS)", "HTTPS / REST")
```

### 3.1 Detalhamento dos Contêineres

| Contêiner | Tecnologia | Responsabilidade Principal | Estratégia de Deploy |
| :--- | :--- | :--- | :--- |
| **Ingestion Worker** | Node.js, `gramJS`, `got-scraping`, `jsdom` | Conexão MTProto, bypass de WAF/TLS, resolução de URLs, extração `og:image`, integração Gemini. | Daemon / Background Worker (Render / Fly.io Free) |
| **API Core** | NestJS, TypeScript, Zod, JWT Guard | Validação de payloads, Matching Engine (trigramas + specs), gerenciamento de usuários e Fila de Candidatos. | Web Service (Render / Railway / Fly.io) |
| **Web Frontend** | Next.js (App Router), Tailwind, React | Interface responsiva, SEO otimizado (`/p/[slug]`), Dark Mode, cotação dinâmica de listas de compras. | Vercel Platform (Edge Network) |
| **Database & Auth** | Supabase (Postgres 15, GoTrue, RLS) | Persistência de dados, triggers de preço histórico, índices de trigramas (`pg_trgm`), controle de acesso RLS. | Supabase Managed Cloud (Free Tier) |

---

## 4. Pipeline de Ingestão e Inteligência Artificial

O pipeline de ingestão é o coração autônomo do OnyOfertas. Ele transforma dados desestruturados e protegidos em registros clínicos.

```
 [ Telegram MTProto ] 
        │
        ▼
 1. Interceptação de Mensagem
        │
        ▼
 2. Resolução de URL & Sanitização ──► Limpeza de parâmetros UTM/Tracking
        │                             Bypass de WAF/TLS via got-scraping
        ▼
 3. Whitelist Check (Platforms) ────► Rejeita se o domínio final não estiver na tabela 'platforms'
        │
        ▼
 4. Extração de Imagem (og:image) ──► Captura URL de imagem a CUSTO ZERO
        │
        ▼
 5. Extração Semântica (Gemini 1.5) ─► Prompt BJSON: Marca, Modelo, Preço, Cupom, Specs
        │
        ▼
 6. Matching Engine (NestJS) ───────► Trigram Match (>90%) + BJSON Spec Match (100%)
        ├──► Encontrado: Associa nova Oferta ao Produto Canônico
        └──► Não Encontrado: Insere na Fila de 'candidates' para Moderação/Auto-aprovação
```

### 4.1 Mecanismo de Bypass de WAF/TLS e Scraping
* **Tecnologia:** `got-scraping` com personificação de assinaturas TLS/JA3 de navegadores reais (Chrome/Firefox).
* **Fluxo de URL:** Encurtadores (bit.ly, t.me, amzn.to) são seguidos sequencialmente até atingir a URL final da loja.
* **Limpeza de URL:** Todos os parâmetros de rastreamento (`utm_source`, `utm_medium`, `click_id`, `gclid`) são purgados. Apenas os parâmetros necessários para identificação do produto e a tag de afiliado do OnyOfertas são preservados.
* **Imagem sem Custo:** A imagem do produto é obtida através da meta tag `og:image` ou `twitter:image` do HTML da loja destino, eliminando a necessidade de armazenamento ou processamento de imagens local.

### 4.2 Integração com Google Gemini 1.5 Flash
* **Prompting Estruturado:** A mensagem do Telegram + o título obtido via HTML são enviados com instruções para retorno em formato **JSON estrito**.
* **BJSON Schema:**
```json
{
  "product_name": "Smartphone Samsung Galaxy S24 Ultra",
  "brand": "Samsung",
  "category": "Smartphones",
  "price": 5499.00,
  "original_price": 6999.00,
  "coupon_code": "VALE200",
  "specs_schema": {
    "storage": "256GB",
    "ram": "12GB",
    "color": "Titanium Gray",
    "5g": true
  }
}
```

---

## 5. Arquitetura de Dados e Persistência

### 5.1 Modelo Relacional de Dados (ERD)

```mermaid
erDiagram
    PLATFORMS ||--o{ OFFERS : "hospeda"
    CATEGORIES ||--o{ PRODUCTS : "classifica"
    PRODUCTS ||--o{ OFFERS : "possui"
    PRODUCTS ||--o{ PRICE_HISTORY : "registra"
    OFFERS ||--o{ PRICE_HISTORY : "gera"
    USERS ||--o{ FAVORITE_LISTS : "cria"
    FAVORITE_LISTS ||--o{ LIST_ITEMS : "contém"
    PRODUCTS ||--o{ LIST_ITEMS : "inclui"
    CANDIDATES }|--|| USERS : "moderado_por"

    PLATFORMS {
        uuid id PK
        string name
        string domain
        string affiliate_param
        boolean is_active
    }

    CATEGORIES {
        uuid id PK
        string name
        string slug
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        string name
        string slug
        string brand
        jsonb specs_schema
        string image_url
        boolean is_active
        timestamp created_at
    }

    OFFERS {
        uuid id PK
        uuid product_id FK
        uuid platform_id FK
        numeric price
        numeric original_price
        string coupon_code
        string affiliate_url
        timestamp expires_at
        string status
    }

    PRICE_HISTORY {
        uuid id PK
        uuid product_id FK
        uuid offer_id FK
        numeric price
        timestamp recorded_at
    }

    CANDIDATES {
        uuid id PK
        string raw_message
        jsonb extracted_data
        string status
        numeric confidence_score
        timestamp created_at
    }

    USERS {
        uuid id PK
        string email
        string role
    }

    FAVORITE_LISTS {
        uuid id PK
        uuid user_id FK
        string title
        boolean is_public
    }

    LIST_ITEMS {
        uuid id PK
        uuid list_id FK
        uuid product_id FK
    }
```

### 5.2 Estratégia de Matching Engine e Trigramas
Para evitar duplicidade no catálogo de produtos, o sistema adota um funil de similaridade em duas etapas executado no PostgreSQL:

1. **Similaridade de Nome (Trigramas):** Utiliza a extensão `pg_trgm` com um threshold mínimo de `0.90` (90%).
   ```sql
   SELECT id, name, similarity(name, 'Samsung Galaxy S24 Ultra 256GB') AS sim
   FROM products
   WHERE name % 'Samsung Galaxy S24 Ultra 256GB' AND similarity(name, 'Samsung Galaxy S24 Ultra 256GB') > 0.90
   ORDER BY sim DESC;
   ```
2. **Igualdade Estrita em JSONB Specs:** Para candidatos pré-selecionados pela similaridade de nome, as chaves críticas do `specs_schema` (ex: `storage`, `ram`, `voltage`) devem ter correspondência exata (100% de match) para garantir que um modelo de 128GB não seja mesclado com um de 256GB.

### 5.3 Ciclo de Vida e Retenção de Ofertas
* **Janela Ativa de Ofertas:** Cada registro em `offers` possui validade padrão de 30 dias (`expires_at`), ajustável conforme expiração informada na promoção.
* **Preservação de SEO:** Quando todas as ofertas de um produto expiram, o produto **não é excluído**. Seu status passa a indicar *"Sem ofertas ativas no momento"*. A página `/p/[slug]` continua ativa e indexável pelo Google, garantindo autoridade orgânica contínua.
* **Histórico Automático de Preços:** Triggers no banco capturam qualquer alteração de valor em `offers` e registram em `price_history`, alimentando os gráficos de menor preço histórico (30/60/90 dias) no Frontend.

---

## 6. Atributos de Qualidade e Decisões de Arquitetura (ADRs)

### ADR-01: Utilização de Stack 100% TypeScript
* **Status:** Aprovado
* **Contexto:** Necessidade de agilidade no desenvolvimento, compartilhamento de tipos (interfaces de produtos, DTOs e BJSON) entre Frontend, Backend e Worker.
* **Decisão:** Adotar TypeScript em todos os componentes (Next.js, NestJS, Ingestion Worker).
* **Consequência:** Redução drástica de falhas de contrato na API, reaproveitamento de rotinas de validação com Zod.

### ADR-02: Armazenamento Dinâmico de Especificações via JSONB
* **Status:** Aprovado
* **Contexto:** Produtos de categorias distintas possuem atributos totalmente incomensuráveis (ex: "Consumo em Watts" para Air Fryer vs "Capacidade de RAM" para Notbooks).
* **Decisão:** Utilizar a coluna `specs_schema` do tipo `JSONB` no PostgreSQL com suporte a indexação GIN.
* **Consequência:** Flexibilidade total do catálogo sem necessidade de migrações DDL a cada nova categoria inserida.

### ADR-03: Roteamento SEO Plano `/p/[slug]` e Geração Híbrida (SSG/ISR/SSR)
* **Status:** Aprovado
* **Contexto:** Páginas de produtos precisam de altíssimo desempenho no Google e tempos de carregamento instantâneos (< 1.2s LCP).
* **Decisão:** Adotar estrutura plana de URLs (`onyofertas.com.br/p/samsung-galaxy-s24-ultra`) combinando Revalidação Incremental e Server-Side Rendering no Next.js.
* **Consequência:** Estrutura de URLs limpa, resiliente a mudanças de categorias e otimizada para rastreadores do Google.

### ADR-04: Segurança com Row Level Security (RLS) no Supabase
* **Status:** Aprovado
* **Contexto:** Proteger dados sensíveis (Fila de Candidatos, perfis de usuários, logs de auditoria) mantendo a leitura de ofertas pública e rápida.
* **Decisão:** Implementar políticas estritas de RLS no PostgreSQL.
* **Consequência:**
  * `products`, `offers`, `platforms`: Leitura pública (`anon`, `authenticated`), escrita restrita ao papel `service_role` (Backend NestJS / Worker).
  * `candidates`: Leitura/Escrita restrita a administradores e `service_role`.
  * `favorite_lists`: Leitura/Escrita restrita ao proprietário do registro (`auth.uid() = user_id`).

---

## 7. Design System e Requisitos de Interface (UI/UX)

### 7.1 Identidade Visual e Tokens da Marca
A interface adota a estratégia **Dark-Mode First**, projetada para reduzir fadiga visual e destacar o valor do desconto de forma imediata.

```
+-------------------------------------------------------------------+
|  Fundo Principal: Slate 900 (#0F172A)                             |
|  Superfícies/Cards: Slate 800 (#1E293B)                           |
|  Bordas/Divisores: Slate 700 (#334155)                            |
|                                                                   |
|  Destaque de Preços/Descontos: Verde Esmeralda (#10B981)         |
|  Ações Primárias/Links: Azul Elétrico (#3B82F6)                  |
|  Alertas/Expirados: Âmbar/Vermelho (#F59E0B / #EF4444)            |
+-------------------------------------------------------------------+
```

### 7.2 Tipografia e Componentes
* **Fonte Primária (Interface):** `Inter` (sans-serif) para leitura clara e limpa.
* **Fonte Secundária (Valores/Cupons):** `JetBrains Mono` (monospace) para preços, códigos de cupons e especificações técnicas.
* **Isotipo Ony:** Elemento gráfico minimalista estilizado representando convergência e precisão.

---

## 8. Infraestrutura, Implantação e Monitoramento

### 8.1 Topologia de Implantação

```
 [ Vercel Edge Network ] ──► Next.js App Router (Frontend Web)
            │
            ▼ (HTTPS REST / Auth JWT)
 [ Render / Fly.io ] ──────► NestJS API Core + Worker Node.js (Background)
            │
            ▼ (Connection Pooling / Port 6543)
 [ Supabase Cloud ] ───────► PostgreSQL 15 (DB + Auth + RLS + Triggers)
```

### 8.2 Gestão de Limites e Quotas (Free Tier Resilience)
To manter o projeto 100% gratuito durante a fase inicial, os seguintes mecanismos de controle foram implementados:

1. **Google Gemini API:** Respeito rigoroso ao limite de 15 Requisições Por Minuto (RPM) no plano de testes. O Worker gerencia uma fila em memória com *backoff* exponencial em caso de erro `429 Too Many Requests`.
2. **Supabase Storage/DB:** Limite de 500MB mantido através do reuso de links externos de imagem (`og:image`), eliminando upload de arquivos binários no bucket.
3. **Render/Fly.io Web Services:** Utilização de instâncias *sleep-on-idle* para a API, com o Worker atuando em modelo de pooling contínuo e baixo consumo de memória (< 256MB RAM).

---

## 9. Matriz de Riscos Arquiteturais e Mitigações

| Risco Arquitetural | Impacto | Probabilidade | Estratégia de Mitigação |
| :--- | :--- | :--- | :--- |
| **Bloqueio de IP por WAF das lojas no scraping** | Alto | Média | Utilização da biblioteca `got-scraping` com variação de cabeçalhos TLS/JA3 e retentativa por proxies residenciais leves se necessário. |
| **Bloqueio da conta Telegram (Userbot MTProto)** | Alto | Baixa | Configuração de limites conservadores de requisição no `gramJS`, utilização de sessões persistentes e canais de leitura passiva. |
| **Estouro de cota da LLM (Gemini 1.5)** | Médio | Média | Implementação de cache de extrações idênticas via hash da mensagem e controle de concorrência com fila no Worker. |
| **Falsos positivos no Matching Engine de produtos** | Alto | Média | Exigência estrita de 100% de correspondência nas chaves do `specs_schema` do BJSON antes da fusão de produtos. Em dúvida, o item é desviado para a Fila de Candidatos. |
| **Inativação de plano Free Tier por inatividade** | Baixo | Média | Script automatizado de *ping/healthcheck* diário entre os serviços. |

---

## 10. Considerações Finais e Próximos Passos
O presente Documento de Arquitetura de Software consolida as diretrizes fundamentais para o desenvolvimento e evolução do ecossistema **OnyOfertas**. A arquitetura garante alta fidelidade de dados, experiência de usuário otimizada para conversão e SEO, e sustentabilidade financeira com custo operacional zero na fase inicial.

**Próximas etapas recomendadas:**
1. Execução dos scripts DDL para criação do schema e políticas RLS no PostgreSQL/Supabase.
2. Implementação das rotinas de bypass e scraping no repositório do Worker.
3. Construção das rotas de renderização ISR/SSR no Next.js Frontend.
