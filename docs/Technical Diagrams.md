# OnyOfertas — Documentação de Diagramas Técnicos

Esta documentação reúne a especificação visual e estrutural da arquitetura do projeto **OnyOfertas**, utilizando a notação **Mermaid** e o modelo **C4 (Contexto, Contêineres e Componentes)**, acompanhada de **Diagrama de Classes**, **Diagrama de Sequência** e **Diagrama Entidade-Relacionamento (ERD)**.

---

## 1. Diagrama de Contexto (C4 - Nível 1)

O Diagrama de Contexto descreve o ecossistema do **OnyOfertas**, identificando os atores (usuários finais e administradores), os canais de origem do Telegram e os sistemas externos integrados (Google Gemini IA, Lojas de E-commerce e Google OAuth).

```mermaid
graph TB
    %% Atores
    User["👤 Usuário Comum<br/><i>(Consumidor de Ofertas)</i>"]
    Admin["👨‍💻 Administrador<br/><i>(Curador e Gestor)</i>"]
    
    %% Sistema Principal
    subgraph OnySystem[" System Boundary: OnyOfertas Platform "]
        OnyApp["<b>OnyOfertas</b><br/><i>Agregador Autônomo de Ofertas e Histórico de Preços</i>"]
    end
    
    %% Sistemas Externos
    TelegramGroups["📱 Canais / Grupos Telegram<br/><i>(Origem de Mensagens Não Estruturadas)</i>"]
    GeminiAI["🧠 Google Gemini 1.5 Flash<br/><i>(Motor de IA para Extração Semântica e BJSON)</i>"]
    EcommerceStores["🛒 Lojas de E-Commerce<br/><i>(Kabum, Pichau, Terabyte, Amazon, ML, etc.)</i>"]
    GoogleAuth["🔑 Google OAuth / Supabase Auth<br/><i>(Provedor de Autenticação Delegada)</i>"]

    %% Relacionamentos
    TelegramGroups -->|"Envia mensagens e links de afiliados"| OnyApp
    User -->|"Busca produtos, consulta PDP, gráfico de 30 dias e gera listas de cotação"| OnyApp
    Admin -->|"Aprova candidatos, gerencia categorias e plataformas na Whitelist"| OnyApp
    OnyApp -->|"Envia payload de mensagem + schemas para extração BJSON"| GeminiAI
    OnyApp -->|"Realiza scraping via TLS/WAF bypass e captura og:image"| EcommerceStores
    User -->|"Autentica-se exclusivamente via"| GoogleAuth
    OnyApp -->|"Valida tokens JWT emitidos por"| GoogleAuth

    classDef primary fill:#0F172A,stroke:#10B981,stroke-width:2px,color:#FFFFFF;
    classDef actor fill:#1E293B,stroke:#2563EB,stroke-width:2px,color:#FFFFFF;
    classDef external fill:#334155,stroke:#94A3B8,stroke-width:1px,color:#FFFFFF;
    
    class OnyApp primary;
    class User,Admin actor;
    class TelegramGroups,GeminiAI,EcommerceStores,GoogleAuth external;
```

---

## 2. Diagrama de Contêineres (C4 - Nível 2)

O Diagrama de Contêineres ilustra a divisão arquitetural dos serviços em **TypeScript**, evidenciando o isolamento entre o **Worker de Ingestão**, a **API Core NestJS**, o **Frontend Next.js** e o banco de dados **Supabase PostgreSQL**.

```mermaid
graph TB
    subgraph ClientLayer[" Client Layer "]
        Browser["🌐 Web Browser (Desktop / Mobile)<br/><i>React App / Next.js Client Componentes</i>"]
    end

    subgraph OnyPlatform[" OnyOfertas Infrastructure (TypeScript Stack) "]
        Frontend["⚡ Next.js Frontend (Vercel)<br/><i>Renderização Híbrida (SSG / SSR / CSR)<br/>Tailwind CSS + Headless BJSON UI</i>"]
        
        NestAPI["🛡️ Backend Core API (NestJS / Render)<br/><i>REST API + JWT Guard + Webhook Dispatcher<br/>On-Demand Revalidation & Rate Limiting</i>"]
        
        Worker["🤖 Worker de Ingestão (Node.js / Render)<br/><i>Userbot MTProto (gramJS) + got-scraping<br/>In-Memory Dictionary Cache + Link Router</i>"]
        
        Database[("🐘 Supabase PostgreSQL<br/><i>JSONB Specs + pg_trgm (Matching > 90%)<br/>Row Level Security (RLS)</i>")]
    end

    subgraph ExternalServices[" External Cloud Services "]
        GeminiAPI["🧠 Google Gemini 1.5 Flash API"]
        TelegramMTProto["📱 Telegram MTProto API"]
        Stores["🛒 Lojas e Encurtadores (WAF / Cloudflare)"]
    end

    %% Conexões
    Browser -->|"HTTPS / SSR / CSR"| Frontend
    Frontend -->|"REST / JWT Authorization"| NestAPI
    Worker -->|"Escuta contínua de canais"| TelegramMTProto
    Worker -->|"HTTP / TLS Bypass + Regex Client-Side"| Stores
    Worker -->|"Extração estruturada BJSON"| GeminiAPI
    Worker -->|"Insere ofertas e consulta pg_trgm"| Database
    NestAPI -->|"CRUD / RLS Bypass via service_role"| Database
    NestAPI -->|"Dispara Revalidação SSG (/api/revalidate)"| Frontend
    NestAPI -->|"Webhook atualiza cache em memória"| Worker

    classDef frontendStyle fill:#0F172A,stroke:#2563EB,stroke-width:2px,color:#FFFFFF;
    classDef backendStyle fill:#0F172A,stroke:#10B981,stroke-width:2px,color:#FFFFFF;
    classDef dbStyle fill:#1E293B,stroke:#F59E0B,stroke-width:2px,color:#FFFFFF;
    classDef extStyle fill:#334155,stroke:#64748B,stroke-width:1px,color:#FFFFFF;

    class Frontend frontendStyle;
    class NestAPI,Worker backendStyle;
    class Database dbStyle;
    class GeminiAPI,TelegramMTProto,Stores,Browser extStyle;
```

---

## 3. Diagrama de Componentes — Worker de Ingestão & IA (C4 - Nível 3)

Detalha os módulos internos do **Worker de Ingestão (Node.js)**, desde a captura pelo Userbot até a resolução de links e normalização semântica por IA.

```mermaid
graph TB
    subgraph WorkerContainer[" Worker de Ingestão (Node.js) "]
        Listener["📡 Telegram Listener<br/><i>(gramJS / MTProto Client)</i>"]
        URLResolver["🔗 URL Resolver Engine<br/><i>(got-scraping + TLS Bypass)</i>"]
        HTMLRedirectParser["📄 Client-Side Redirect Parser<br/><i>(Regex Meta Refresh & window.location)</i>"]
        WhitelistFilter["🛡️ Whitelist Filter<br/><i>(Validador de Domínios e Ignorador de Paths)</i>"]
        CategoryMatcher["🏷️ Category Matcher<br/><i>(In-Memory Cache + Normalização NFD)</i>"]
        GeminiClient["🧠 Gemini Extraction Client<br/><i>(Prompt BJSON + Strict Response Schema)</i>"]
        IdentityEngine["⚖️ Identity & Matching Engine<br/><i>(pg_trgm > 90% + Specs BJSON 100%)</i>"]
        OGImageExtractor["🖼️ OG:Image Scraper<br/><i>(Extração de meta property='og:image')</i>"]
        WebhookHandler["🪝 Webhook Receiver<br/><i>(Limpeza de cache de categorias)</i>"]
    end

    subgraph ExternalDeps[" Dependências Externas & DB "]
        Telegram["Telegram MTProto"]
        StoresWeb["Lojas E-Commerce"]
        Gemini["Google Gemini API"]
        Postgres["Supabase Database"]
    end

    Telegram --> Listener
    Listener -->|"Texto + Links Brutos"| URLResolver
    URLResolver -->|"Bypass TLS / 403"| StoresWeb
    StoresWeb -->|"HTML Body"| HTMLRedirectParser
    HTMLRedirectParser -->|"URL Final"| WhitelistFilter
    WhitelistFilter -->|"URLs Limpas"| CategoryMatcher
    CategoryMatcher -->|"Match de Palavras-chave"| GeminiClient
    GeminiClient -->|"Payload + Candidate Schemas"| Gemini
    Gemini -->|"JSON Estrito (Preço, Cupons, Specs)"| IdentityEngine
    IdentityEngine -->|"Obtém og:image do HTML"| OGImageExtractor
    IdentityEngine -->|"Consulta Similaridade e Specs"| Postgres
    IdentityEngine -->|"Persiste Oferta ou Candidato"| Postgres
    WebhookHandler -->|"Invalida Cache Local"| CategoryMatcher

    classDef componentStyle fill:#0F172A,stroke:#10B981,stroke-width:1px,color:#FFFFFF;
    class WorkerContainer componentStyle;
```

---

## 4. Diagrama de Classes (Domínio / Core Backend NestJS)

Mapeamento das classes do modelo de domínio do sistema, refletindo a estrutura utilizada no backend **NestJS**, validações **Zod/DTOs** e mapeamento do banco de dados relacional.

```mermaid
classDiagram
    class Category {
        +string id
        +string? parentId
        +string name
        +string slug
        +Record~string, SpecSchemaItem~ specsSchema
        +string[] dictionary
        +Category? parent
        +Category[] children
        +Product[] products
        +getDisplayLabel(specKey: string) string
    }

    class Platform {
        +string id
        +string name
        +string iconUrl
        +string[] domainWhitelist
        +string[] ignoredPaths
        +boolean active
        +Offer[] offers
        +isValidUrl(url: string) boolean
    }

    class Product {
        +string id
        +string categoryId
        +string name
        +string slug
        +Record~string, any~ specs
        +Category category
        +Offer[] offers
        +CandidateOffer[] candidates
        +getLowestPrice() number
        +getAveragePrice() number
    }

    class Offer {
        +string id
        +string productId
        +string platformId
        +number price
        +string? couponCode
        +string paymentType
        +string storeUrl
        +string ogImageUrl
        +DateTime createdAt
        +DateTime lastSeenAt
        +Product product
        +Platform platform
        +isExpired() boolean
    }

    class CandidateOffer {
        +string id
        +string? matchedProductId
        +string rawText
        +Record~string, any~ extractedData
        +string status
        +DateTime createdAt
        +approve(productId: string)
        +reject()
    }

    class User {
        +string id
        +string email
        +string name
        +string? avatarUrl
        +DateTime createdAt
        +UserList[] lists
    }

    class UserList {
        +string id
        +string userId
        +string name
        +DateTime createdAt
        +User user
        +UserListItem[] items
        +calculateTotal(pricingMode: string) number
    }

    class UserListItem {
        +string id
        +string listId
        +string productId
        +number quantity
        +string pricingMode
        +Product product
    }

    Category "1" -- "0..*" Category : parent_child
    Category "1" -- "0..*" Product : contains
    Platform "1" -- "0..*" Offer : publishes
    Product "1" -- "0..*" Offer : historical_prices
    Product "1" -- "0..*" CandidateOffer : matches
    User "1" -- "0..*" UserList : owns
    UserList "1" -- "0..*" UserListItem : includes
    Product "1" -- "0..*" UserListItem : referenced_in
```

---

## 5. Diagrama de Sequência (Fluxo Fim-a-Fim de Ingestão, Resolução de URL e Desduplicação)

O diagrama de sequência documenta a jornada completa de uma mensagem enviada a um grupo do Telegram até a criação da oferta no catálogo ou o envio para a fila de moderadores.

```mermaid
sequenceDiagram
    autonumber
    actor Telegram as 📱 Grupo Telegram
    participant Worker as 🤖 Worker (Node.js)
    participant Store as 🛒 Lojas / WAF
    participant Gemini as 🧠 Gemini 1.5 Flash
    participant DB as 🐘 Supabase PostgreSQL
    participant NextJS as ⚡ Next.js SSG

    Telegram->>Worker: Envia mensagem não estruturada com link de afiliado
    
    rect rgb(30, 41, 59)
        Note over Worker,Store: Fase 1: Resolução de Link & Bypass WAF
        Worker->>Worker: Extrai URLs por Regex
        Worker->>Store: Requisita URL via got-scraping (TLS Fingerprint Chrome)
        Store-->>Worker: Retorna HTML / Redirecionamento (301/302/200)
        
        alt Possui Meta Refresh ou JS Location
            Worker->>Worker: Parser Regex extrai URL oculta
            Worker->>Store: Segue link real
            Store-->>Worker: URL Final Resolvida + HTML
        end
        
        Worker->>Worker: Valida URL contra Whitelist de Plataformas e Ignored Paths
        Worker->>Worker: Captura tag <meta property="og:image"> do HTML
    end

    rect rgb(15, 23, 42)
        Note over Worker,Gemini: Fase 2: Triagem de Categoria & IA
        Worker->>Worker: Normaliza NFD e compara texto com Cache do Dicionário
        Worker->>Gemini: Envia texto pré-limpo + Esquemas BJSON das categorias candidatas
        Gemini-->>Worker: Retorna JSON estrito (Produto, Preço, Cupons, Specs)
    end

    rect rgb(30, 58, 138)
        Note over Worker,DB: Fase 3: Funil de Identidade & Matching
        Worker->>DB: Busca produtos com similaridade de nome > 90% (pg_trgm)
        DB-->>Worker: Lista de produtos candidatos
        
        alt Produto encontrado (> 90% nome + 100% match em Specs BJSON)
            Worker->>DB: Insere nova Oferta vinculada ao Product_ID
            Note over DB: Atualiza last_seen_at se a oferta for idêntica
        else Specs divergentes ou similaridade < 90%
            Worker->>DB: Insere registro em candidate_offers (Status: PENDING)
        end
    end

    rect rgb(16, 185, 129)
        Note over Worker,NextJS: Fase 4: Sincronização & Revalidação
        opt Se for um Produto Novo Aprovado
            Worker->>NextJS: Dispara HTTP POST /api/revalidate (On-Demand SSG)
            NextJS-->>Worker: Cache de Home / Categorias atualizado
        end
    end
```

---

## 6. Diagrama Entidade-Relacionamento (ERD / Banco de Dados PostgreSQL)

Abaixo é apresentada a modelagem física do banco relacional **PostgreSQL no Supabase**, incluindo os tipos `JSONB` e o suporte à busca por trigramas (`pg_trgm`).

```mermaid
erDiagram
    categories {
        uuid id PK
        uuid parent_id FK "Nullable"
        varchar name
        varchar slug UK
        jsonb specs_schema "Mapeamento BJSON (Chave-Rótulo-Tipo)"
        text_array dictionary "Palavras-chave de triagem"
        timestamp created_at
    }

    platforms {
        uuid id PK
        varchar name
        varchar icon_url
        text_array domain_whitelist "Domínios aceitos"
        text_array ignored_paths "Subrotas a descartar"
        boolean active
        timestamp created_at
    }

    products {
        uuid id PK
        uuid category_id FK
        varchar name
        varchar slug UK "Modelo plano: /p/[slug]"
        jsonb specs "Atributos técnicos brutos BJSON"
        timestamp created_at
    }

    offers {
        uuid id PK
        uuid product_id FK
        uuid platform_id FK
        numeric price "Valor em BRL"
        varchar coupon_code "Código promocional extraído"
        varchar payment_type "PIX, Cartão, Boleto"
        text store_url "Link limpo sem parâmetros de afiliado"
        text og_image_url "URL Open Graph extraída"
        timestamp created_at
        timestamp last_seen_at "Carimbo para desduplicação"
    }

    candidate_offers {
        uuid id PK
        uuid matched_product_id FK "Nullable"
        text raw_text "Texto original do Telegram"
        jsonb extracted_data "Payload bruto retornado pela LLM"
        varchar status "PENDING, APPROVED, REJECTED"
        timestamp created_at
    }

    users {
        uuid id PK "auth.users ID"
        varchar email UK
        varchar name
        varchar avatar_url
        timestamp created_at
    }

    user_lists {
        uuid id PK
        uuid user_id FK
        varchar name
        timestamp created_at
    }

    user_list_items {
        uuid id PK
        uuid list_id FK
        uuid product_id FK
        integer quantity "Quantidade no carrinho"
        varchar pricing_mode "MIN, AVG, RECENT"
        timestamp created_at
    }

    categories ||--o{ categories : "parent_id (Adjacency List)"
    categories ||--o{ products : "classifica"
    platforms ||--o{ offers : "origina"
    products ||--o{ offers : "possui_historico"
    products ||--o{ candidate_offers : "sugere_vinculo"
    users ||--o{ user_lists : "pertence_a (RLS)"
    user_lists ||--o{ user_list_items : "compoe"
    products ||--o{ user_list_items : "referenciado_em"
```

---

## 7. Resumo de Diretrizes Arquiteturais Ilustradas

1. **Arquitetura 100% TypeScript:** Garante compartilhamento de tipos e interfaces Zod entre Worker, Backend NestJS e Frontend Next.js.
2. **Resolução de Ingestão Resiliente:** Combina `got-scraping` para desviar de proteções TLS/WAF (Cloudflare/CloudFront) com parsers Regex para seguir redirecionamentos em JavaScript/HTML Meta Refresh.
3. **Open Graph Image Fetcher (Custo Zero):** Elimina custos com buckets de imagem salvando e servindo diretamente as URLs públicas das tags `<meta property="og:image">`.
4. **Funil de Matching de Duas Camadas:**
   - **Busca Têxtil por Trigramas (`pg_trgm`):** Exige > 90% de similaridade no nome do produto.
   - **Validação de Especificações JSONB:** Exige 100% de equivalência nos campos técnicos estruturados.
5. **Segurança de Dados com RLS:** Garantida no Supabase PostgreSQL onde a política de acesso às tabelas `user_lists` e `user_list_items` restringe a leitura e escrita exclusivamente ao detentor da sessão `auth.uid() == user_id`.
