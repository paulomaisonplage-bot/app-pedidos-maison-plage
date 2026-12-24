# Teste de acesso à API do Sienge (Maison Plage)

## Resumo
O ambiente na nuvem foi configurado e o login na API do Sienge funciona. Das três chamadas de teste (somente GET), uma retornou 200 e duas retornaram 403 (`Permission denied`). A causa provável é falta de permissão do usuário da API em dois recursos do Sienge.

## Configuração do ambiente
- **Ambiente usado:** `App Fotos  Maison` (dois espaços entre "Fotos" e "Maison").
  O ambiente `Sienge Maison` foi criado, mas não pôde ser editado a partir desta sessão. Ele continua sem host nem credencial.
- **Rede:** Limited, com gerenciadores de pacotes liberados.
- **Host liberado:** `api.sienge.com.br`
- **Credencial:** network secret com autenticação Basic (usuário e senha) para esse host, cadastrada pelo formulário seguro. A senha não passou pelo chat nem por variável de ambiente; o proxy injeta a credencial nas chamadas.

## Chamadas de teste
Base: `https://api.sienge.com.br/conengeeng/public/api`
Uma chamada GET por endpoint, sem repetição em caso de erro (o limite diário é compartilhado com a empresa).

| # | Endpoint | HTTP | Mensagem |
|---|---|---|---|
| 1 | `/v1/enterprises/94` | 403 | `Permission denied` |
| 2 | `/v1/stock-inventories/94/items` | 200 | — |
| 3 | `/bulk-data/v1/outcome` (startDate=2026-11-01, endDate=2026-11-30, selectionType=P, correctionIndexerId=0, correctionDate=2026-11-30, companyId=9, buildingId=94, withBankMovements=false) | 403 | `Permission denied` |

### Chamada 2 (estoque da obra 94)
- A resposta é paginada: 100 itens nesta página (`limit` de 100).
- Total informado pela API: **941 itens**.
- As demais páginas não foram buscadas, para poupar o limite diário. Seriam mais 9 chamadas, com `offset` crescendo de 100 em 100.

### Chamada 3 (outcome)
Sem dados. Por isso não há quantidade de parcelas, soma de `netAmount` dos pagamentos de novembro nem `buildingsCosts`.

## Conclusão
- Rede, host e autenticação estão corretos (a chamada 2 retornou 200).
- O 403 nas chamadas 1 e 3 indica que o usuário da API não tem permissão para os recursos de **Empreendimentos** e de **Dados em massa (Bulk Data)**.

## Próximos passos
1. Pedir ao administrador do Sienge que libere esses recursos para o usuário da API.
2. Refazer as chamadas 1 e 3 depois da liberação.
3. Se necessário, buscar as páginas restantes do estoque (chamada 2).
