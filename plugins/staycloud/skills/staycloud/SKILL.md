---
name: staycloud
description: Consulta a conta StayCloud do usuário (serviços de hospedagem, VPS, domínios e faturas) pelas ferramentas do MCP da StayCloud. Use quando o usuário perguntar sobre os serviços, domínios, vencimentos ou faturas dele na StayCloud.
---

# Conta StayCloud

As ferramentas `staycloud` leem a conta do token configurado em `STAYCLOUD_PAT`. Nesta versão elas só
leem: não pagam, não contratam e não alteram nada.

## Como responder

- **"O que eu tenho contratado?"** → `services_list_services` (hospedagem, VPS, revenda) e
  `domains_list_domains` (domínios). Para os ativos, `status: "active"`.
- **"Tenho fatura em aberto?"** → `billing_list_invoices` com `status: "unpaid"`. Some
  `balance_cents` para o total em aberto.
- **"Quando vence X?"** → procure o serviço ou domínio na lista e leia `next_due_date`.
- **Detalhe de um item** → `services_get_service`, `domains_get_domain` ou `billing_get_invoice`
  com o `id` (UUID) que veio da lista.
- **"Este token funciona?"** → `account_get_token_info`.

## Regras

- Valores vêm em **centavos** na moeda de `currency`: `total_cents: 2990` é R$ 29,90. Mostre em
  reais (ou na moeda indicada), nunca em centavos.
- Datas de calendário vêm em `AAAA-MM-DD`; mostre no formato do usuário (`10/01/2027`).
- Listas são paginadas: se `meta.total_pages` for maior que 1 e a pergunta precisar de tudo, peça as
  páginas seguintes com `page` (ou use `per_page: 100`).
- `reference` é o número que o Painel e o suporte mostram; use-o ao citar um serviço ou fatura.
- Erro `INSUFFICIENT_SCOPE`: o token não tem a permissão. Diga qual escopo falta e que o usuário pode
  criar um token com ele no Painel, em Conta › Segurança › Tokens de API.
- Erro `UNAUTHENTICATED`: o `STAYCLOUD_PAT` está ausente, vencido ou revogado.
- Nunca mostre nem repita o valor do token.
