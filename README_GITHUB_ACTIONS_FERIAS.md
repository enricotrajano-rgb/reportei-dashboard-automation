# Atualização do Dashboard Reportei pelo GitHub Actions

Agendamento diário migrado para o Apps Script em 24/11/2026.

## Atenção antes de executar

O workflow desta pasta chama diretamente `Exportação_Oficial.py`; `export_reportei_dashboard.py` permanece apenas como compatibilidade no GitHub.

`RUN_TOP_POSTS` está como `true`. Top Posts roda depois da Base na mesma execução, tanto no disparo diário quanto no manual.

## Workflow

Arquivo:

```text
.github/workflows/reportei-dashboard.yml
```

Nome:

```text
Atualizar Dashboard Reportei
```

O Apps Script da planilha chama o workflow uma vez por dia entre 05:00 e 06:00 em São Paulo. O mesmo evento `workflow_dispatch` atende à execução manual.

## Secrets obrigatórios

No repositório GitHub, em `Settings -> Secrets and variables -> Actions`, são esperados:

```text
REPORTEI_TOKEN
GOOGLE_SERVICE_ACCOUNT_JSON
GOOGLE_SPREADSHEET_ID
```

`GOOGLE_SERVICE_ACCOUNT_JSON` deve conter o JSON completo da service account. A planilha deve estar compartilhada com o `client_email` dessa conta como Editor.

## Configuração observada

- Python 3.11.
- Timeout do job: 120 minutos.
- Uma execução por vez, sem cancelamento da anterior.
- Cache persistente em `.reportei_cache`.
- Modo `update_values`.
- Aba principal `Base`.
- Redes: Facebook, Instagram, LinkedIn, TikTok e YouTube.
- Projeto excluído: `Agro Agenda`.
- Ranking de até cinco posts de Facebook e Instagram por produto e rede na aba `Top Posts`.

## Execução manual

O `workflow_dispatch` aceita:

- `period`: `current_month_until_yesterday`, `previous_month`, `last_7_days` ou `last_30_days`;
- `start` e `end`: intervalo fixo em `DD/MM/YYYY` ou `YYYY-MM-DD`.

Ao usar intervalo fixo, preencha as duas datas. O workflow valida o intervalo antes das atualizações e passa as mesmas datas às duas etapas. No padrão, usa do dia 1 do mês até ontem em São Paulo. No dia 1, usa o mês anterior completo.

## Comportamento por rede

O workflow chama o exportador uma vez para cada rede. Uma falha não impede automaticamente as redes seguintes.

- Se pelo menos uma rede tiver sucesso, o step termina com sucesso e registra avisos para as demais.
- Se todas falharem, o step termina com erro.

Por isso, um workflow verde pode representar atualização parcial. Revise os avisos `Rede ... falhou` no log ou implemente notificação estruturada antes de depender apenas da cor da run.

## Top Posts

A etapa usa o mesmo intervalo da Base e substitui as linhas de Top Posts desse período. Ela roda se pelo menos uma rede da Base terminar com sucesso. Uma falha da etapa de Top Posts deixa a execução com erro.

## Artifacts

O workflow publica, quando existirem:

```text
reportei_dashboard_run_history.csv
reportei_dashboard_block_history.csv
```

O segundo CSV local possui linhas com uma coluna `erro` adicional que não aparece no cabeçalho original. Corrija/migre esse schema antes de usá-lo em análises automáticas.

## Recuperação da automação

1. Confirmar que `Exportação_Oficial.py` está presente e que o wrapper compatível, se necessário, aponta para ele; `export_reportei_csv.py` está aposentado e não deve ser restaurado como dependência.
2. Confirmar que o workflow remoto e o arquivo local são equivalentes.
3. Executar verificação offline e um teste CSV de um dia/rede/produto.
4. Testar escrita em uma planilha não produtiva.
5. Confirmar a expansão de `A:C` da Base para o período atual.
6. Verificar o acionador do Apps Script e o resultado da Base e de Top Posts na primeira execução.

Para o runbook completo, consulte `docs/OPERATIONS.md`.

