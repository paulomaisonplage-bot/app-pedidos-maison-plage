# O que o usuário da API do Sienge pode ler

Subdomínio: `conengeeng`. Base: `https://api.sienge.com.br/conengeeng/public/api`.
Foi feita **uma chamada GET de listagem por recurso**, sem repetição, com `limit=1` quando o endpoint aceita. Nenhum dado pessoal ou bancário foi exibido.

| Recurso | Endpoint testado | Filtros | HTTP | Total de registros | Para que serve |
|---|---|---|---|---|---|
| purchase-orders-v1 | `/v1/purchase-orders` | buildingId=94 | **200** | 2.718 | Pedidos de compra da obra |
| purchase-requests-v1 | `/v1/purchase-requests/all/items` | buildingId=94 | **200** | 7.215 | Itens de solicitações de compra |
| purchase-invoices-v1 | `/v1/purchase-invoices` | companyId=9 | 403 (`Permission denied`) | — | Notas fiscais de compra |
| contracts-v1 | `/v1/supply-contracts/all` | buildingId=94, companyId=9, contratos de 2026-01-01 a 2026-12-31 | **200** | 26 | Contratos de suprimentos (empreiteiros e terceirizados) |
| measurement-v1 | `/v1/supply-contracts/measurements/all` | buildingId=94 | **200** | 1.398 | Medições de contratos |
| bill-debt-v1 | `/v1/bills` | costCenterId=94, vencimento de 2026-11-01 a 2026-11-30 | **200** | 274 | Títulos a pagar (contas a pagar) |
| creditor-v1 | `/v1/creditors` | sem filtro | 403 (`Permission denied`) | — | Cadastro de credores/fornecedores |
| cost-center-v1 | `/v1/cost-centers` | sem filtro | 403 (`Permission denied`) | — | Centros de custo |
| building-cost-estimations-v1 | `/v1/building-cost-estimations/94/sheets` | obra 94 | 403 (`Permission denied`) | — | Planilhas do orçamento da obra |
| bulk-data-building-resource-v1 | `/bulk-data/v1/building/resources` | buildingId=94, 2026-11-01 a 2026-11-30 | 403 (`Permission denied`) | — | Insumos da obra por detalhe e marca (Bulk Data) |

## Leitura dos resultados
- **Liberado (5):** pedidos de compra, solicitações de compra, contratos, medições e títulos a pagar.
- **Negado (5):** notas fiscais de compra, credores, centros de custo, orçamento da obra e insumos da obra (Bulk Data).
- O 403 vem da permissão do usuário no Sienge, não de erro de rede ou de login.
- Nas chamadas anteriores, `enterprises` e `bulk-data/outcome` também deram 403, e `stock-inventories` deu 200 (941 itens).

## Observações
- Os totais de cada recurso vêm de `resultSetMetadata.count`. Os filtros mudam o que cada total representa: títulos só de novembro/2026, contratos só de 2026, os demais por obra 94 (notas fiscais, por empresa 9, ficaram negadas).
- O total de títulos (274) usa `costCenterId=94`, supondo que o centro de custo seja o mesmo código da obra.
- O endpoint `/v1/bills` exige datas de início e fim; por isso o filtro de novembro.
- O recurso `bulk-data-building-resource-v1` não aceita `limit`; a resposta foi negada, então nada foi baixado.
- Para liberar os recursos negados, peça ao administrador do Sienge que ajuste as permissões do usuário da API.
