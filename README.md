# OnyOfertas — Agregador Inteligente de Promoções com IA

> Pipeline autônomo e de alta performance que transforma mensagens não estruturadas do Telegram em um catálogo e-commerce e-commerce headless, impulsionado por NestJS, Next.js, Supabase e Google Gemini 1.5 Flash.

---

## 📌 Visão Geral

O **OnyOfertas** é uma plataforma e-commerce *headless* desenvolvida para capturar, higienizar, estruturar e catalogar ofertas divulgadas em canais do Telegram em tempo real. 

Através de um pipeline autônomo de *scraping* e inteligência artificial semântica, o sistema extrai dados cruciais de produtos (preço, especificações, imagens e links de afiliados) e os organiza em um catálogo estruturado com suporte a especificações dinâmicas (BJSON), desduplicação por trigramas e busca em tempo real.

---

## 🛠️ Arquitetura e Tecnologias

A solução adota uma arquitetura distribuída 100% baseada em **TypeScript**, projetada para operar em infraestrutura de **custo zero** (*Free Tiers*):

```
                                  +-----------------------+
                                  |   Canais do Telegram  |
                                  +-----------+-----------+
                                              |
                                              v (MTProto / GramJS)
                                  +-----------+-----------+
                                  | Worker de Ingestão    |
                                  | (Node.js + Scraper)   |
                                  +-----------+-----------+
                                              |
                                              v (Bypass WAF/TLS & Limpeza)
                                  +-----------+-----------+
                                  | Google Gemini 1.5 LLM |
                                  +-----------+-----------+
                                              |
                                              v (JSON Estruturado)
+-----------------------+         +-----------+-----------+
| Frontend Next.js      | <-----> | Backend Core NestJS   |
| (SSR/SSG/ISR)         | (REST)  | & Auth / Business     |
+-----------------------+         +-----------+-----------+
                                              |
                                              v (RLS & JSONB)
                                  +-----------+-----------+
                                  | Supabase PostgreSQL   |
                                  +-----------------------+
```

### Componentes Principais

* **Frontend:** `Next.js 14` (App Router, Tailwind CSS, TypeScript, ISR/SSG com revalidação sob demanda).
* **Backend Core:** `NestJS` (API REST, Auth Guards JWT, validação via Zod, Throttler).
* **Worker de Ingestão:** `Node.js` com `gramJS` (Userbot MTProto) e `got-scraping` (Bypass TLS/Cloudflare WAF).
* **Inteligência Artificial:** `Google Gemini 1.5 Flash` (Extração de metadados e BJSON *specs_schema*).
* **Banco de Dados:** `Supabase PostgreSQL` (`JSONB`, busca por trigramas via `pg_trgm`, RLS).

---

## ⚡ Funcionalidades-Chave

* 🤖 **Ingestão Autônoma:** Interceptação contínua de mensagens no Telegram sem dependência de Bots de terceiros.
* 🛡️ **URL Unroller & Bypass WAF:** Resolução de encurtadores, bypass de checagens TLS/Cloudflare e limpeza de parâmetros de rastreamento mantendo apenas tags de afiliados autorizadas.
* 🧠 **Normalização por IA:** Extração semântica de atributos (marca, modelo, especificações técnicas, categoria, preço e cupons) em JSON estrito.
* 🔍 **Desduplicação Inteligente:** Funil de matching combinando similaridade de nome por trigramas (`pg_trgm > 90%`) e 100% de correspondência nas especificações técnicas.
* 📦 **Motor BJSON (Dynamic Specifications):** Modelo de dados flexível permitindo comparar produtos heterogêneos (ex: RAM de Notebook vs. Pressão de Lavadora) sem alterações no schema do banco.
* 📸 **Captura de Imagem Zero-Cost:** Extração automática via tags OpenGraph (`og:image`) direto da página de destino, eliminando custos de armazenamento/S3.
* 🔒 **Segurança Nativa (RLS):** Políticas de Row Level Security no Supabase garantindo isolamento total de dados entre usuários e administradores.

---
