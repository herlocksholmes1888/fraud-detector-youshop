# 🛡️ DESAFIO TÉCNICO YOUSHOP — Sistema Detector de Fraudes

Sistema automatizado de detecção de fraudes para infoprodutos utilizando **n8n**.

Este projeto foi desenvolvido como solução para um desafio técnico da **YouShop**, com o objetivo de identificar produtos potencialmente fraudulentos antes da publicação na plataforma.

---

## 📌 Objetivo

Criar um fluxo automatizado capaz de:

* Validar a autenticidade do criador via **CNPJ**
* Detectar inconsistências entre empresa e produto
* Analisar conteúdo de produtos digitais (PDFs)
* Identificar promessas abusivas, plágio e golpes
* Calcular um **score de risco**
* Aprovar, reprovar ou enviar produtos para revisão

---

## 🧠 Como o sistema funciona

O sistema opera em **duas camadas principais de verificação**:

### 1. Verificação de CNPJ (Compliance & Cadastro)

A primeira etapa verifica a legitimidade do criador através da API da Receita Federal.

#### O sistema analisa:

* Existência do CNPJ
* Situação cadastral
* Tempo de abertura da empresa
* Compatibilidade do **CNAE** com o produto
* Capital social
* Coerência entre nicho do produto e ramo da empresa

#### Exemplos de risco detectado

| Situação                                           | Risco            |
| -------------------------------------------------- | ---------------- |
| Empresa inexistente                                | Alto             |
| Conta antiga com CNPJ inválido                     | Fraude cadastral |
| CNAE incompatível                                  | Médio/Alto       |
| Empresa recém-criada vendendo promessas milagrosas | Alto             |

---

### 2. Verificação de Conteúdo (Fraude do Produto)

Os anexos do produto são baixados e analisados.

Atualmente o sistema realiza:

✅ Download dos arquivos do produto
✅ Extração de texto de PDFs
✅ Fragmentação do conteúdo (*chunking*)
✅ Auditoria usando LLM

#### O modelo procura sinais de:

### 🚩 Curso Fantasma

Produto vendido como premium, mas com conteúdo raso, insuficiente ou genérico.

### 🚩 Plágio ou Pirataria

Uso indevido de:

* autores
* marcas
* assinaturas
* conteúdo protegido
* alegações falsas de autoridade

Exemplos:

> “publicado no G1”
> “aprovado pela Anvisa”
> “recomendado pela Forbes”

### 🚩 Promessas abusivas / Nichos Black

Exemplos detectáveis:

* “Enriqueça em 6 meses”
* “Ganhos garantidos”
* “Robô de apostas”
* “Fature sem trabalhar”
* “Brecha no sistema”

---

## ⚙️ Arquitetura do Workflow

```text
Produto enviado
        │
        ▼
 Validação de CNPJ
        │
        ├── Consulta Receita Federal
        ├── Análise de CNAE
        └── Score de risco cadastral
        │
        ▼
 Análise de Conteúdo
        │
        ├── Download de anexos
        ├── Extração de PDFs
        ├── Chunking do texto
        └── Auditoria por IA
        │
        ▼
 Soma dos Scores
        │
        ▼
 Decisão automática
```

---

## 🧮 Lógica de Scoring

O sistema soma:

```text
score_risco (CNPJ)
+
score_fraude_conteudo
=
score_final
```

O score final é limitado a **100 pontos**.

### Regras de decisão

| Score     | Resultado                    |
| --------- | ---------------------------- |
| `≤ 15`    | Produto aprovado             |
| `16 - 74` | Revisão manual               |
| `≥ 75`    | Produto suspeito / reprovado |

---

## 🤖 Modelos de IA utilizados

### Verificação de CNPJ

* `openai/gpt-oss-safeguard-20b`
* Responsável por análise de compliance e coerência cadastral.

### Verificação de Conteúdo

* `llama-3.3-70b-versatile`
* Responsável pela auditoria do material do produto.
* O modelo foi escolhido devido à sua habilidade de lidar com arquivos grandes, já que aceita processar uma quantidade elevada de tokens.

---

## 🧱 Tecnologias Utilizadas

* **n8n**
* **Groq API**
* **LLMs**
* **ReceitaWS API**
* **PDF Text Extraction**
* **JavaScript**
* **Data Tables (n8n)**

---

## 📂 Estrutura do Workflow

### Entrada do Produto

Recebe dados como:

```json
{
  "creator_cnpj": "06990590000123",
  "creator_name": "Luisa Lopes",
  "product_type": "course",
  "product_title": "O Segredo Para Enriquecer em 6 Meses",
  "product_cost": 499.90,
  "product_attachments": [
    "arquivo1.pdf",
    "arquivo2.pdf"
  ]
}
```

### Fluxos principais

#### Cadastro / Compliance

* Consulta Receita Federal
* Merge de dados
* Agente de auditoria CNPJ

#### Conteúdo

* Download de anexos
* Identificação de PDF
* OCR/Text Extraction
* Chunking
* Agente auditor de conteúdo

#### Decisão Final

* Score total
* Switch de decisão
* Aprovação ou rejeição

---

## 📧 Automação de Notificações

O fluxo prevê envio automático de e-mail ao criador em caso de reprovação do produto.

**Observação:** devido às limitações da instância utilizada no desafio, a integração ainda apresenta restrições de funcionamento.

---

## 🔮 Melhorias Futuras

* Integração com **Google Chat**
* Suporte a vídeo, áudio e imagens
* OCR avançado
* Banco histórico de fraude
* Feedback loop para re-treinamento do score
* Sistema de reputação do criador
* Dashboard analítico

---

## ⚠️ Limitações Atuais

* Análise de conteúdo focada em **PDF** - ainda não existe uma etapa de transcrição de conteúdo em vídeo
* Dificuldade em conectar o fluxo de notificação à APIs externas
* O fluxo roda apenas em localhost
* Não há Webhook Trigger, já que não existe um webhook na YouShop criado para suportar este projeto

---

## 💡 Diferencial da Solução

Ao invés de apenas validar um CNPJ ou detectar palavras suspeitas, o sistema realiza uma **análise contextual multicamada**, cruzando:

* Identidade da empresa
* Histórico do criador
* Coerência mercadológica
* Conteúdo real do produto
* Evidências textuais
* Risco comportamental

Isso reduz falsos positivos e aumenta a capacidade de detectar golpes sofisticados.

---

## 👩‍💻 Autora

Projeto desenvolvido como desafio técnico para a **YouShop** por **Luisa Lopes** (herlocksholmes1888) @ 2026.

---
