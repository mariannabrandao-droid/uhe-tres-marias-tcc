# HidroClima · Plataforma de Análise Hidroclimática

Ferramenta interativa destinada a pesquisadores, profissionais e estudantes com conhecimentos prévios em recursos hídricos. Três Marias é o caso de aplicação, não uma restrição da arquitetura. Consulte disponibilidade hídrica mensal, associações chuva–vazão, previsões retrospectivas e registros de operação. O exemplo integra dados ANA, ONS e acervo climático para localizar episódios de baixa liberação e recuperar os registros usados na análise.

A consulta livre está disponível no menu **Consulta livre · outras localidades** do painel publicado e também pode ser executada separadamente (`Painel_Tres_Marias/app_publica.py`). Abre em **Configuração da área**, onde é possível pesquisar estações de chuva ou vazão da ANA, reunir séries e calcular correlações mensais com defasagem. Para telas menores, utilize `app_publica_responsiva.py` e consulte [Compatibilidade](Painel_Tres_Marias/COMPATIBILIDADE.md). [Como pesquisar estações e séries](docs/CONSULTA_ANA.md)

[Abrir painel publicado](https://uhe-tres-marias-tcc-otuk87syyzpg5dh82bdq6f.streamlit.app/)

A consulta livre não transfere automaticamente os índices climáticos, os modelos experimentais ou os diagnósticos operacionais de Três Marias. A adaptação dessas rotinas exige dados e validação próprios.

## Histórico de versões e material da defesa

- **Versão apresentada à banca — 03/12/2026:** [código e arquivos da defesa](https://github.com/mariannabrandao-droid/uhe-tres-marias-tcc/tree/1fa50adef8fd94aed79cf5ab9d5d0ad3ab613964). O registro preserva a estrutura de apresentação, os dados e os procedimentos existentes antes da revisão pós-banca. Também está disponível na branch [backup-defesa-2026-12-03](https://github.com/mariannabrandao-droid/uhe-tres-marias-tcc/tree/backup-defesa-2026-12-03).
- **Revisão pós-banca — a partir de 04/12/2026:** branch `main`, destinada à evolução da plataforma como ferramenta técnico-científica independente do roteiro de defesa. A publicação e os testes de execução devem ser conferidos no Streamlit.

Para reproduzir a versão histórica, utilize o código e as instruções disponíveis no respectivo commit, sem substituir os arquivos da versão atual.

## Interface de consulta técnica

A revisão pós-banca prioriza módulos independentes de análise, inventário espacial, indicadores calculados, filtros, metadados e exportação. Os materiais ilustrativos e as justificativas acadêmicas ficam disponíveis em **Sobre o projeto**, sem interferir no fluxo principal. Três Marias permanece a aplicação de referência e a consulta livre permite configurar outras localidades por meio das estações ANA.

## Começar

| Quero | Onde começar |
| --- | --- |
| Rodar a consulta livre no computador | [Instalação e execução](docs/EXECUTAR_E_PUBLICAR.md#executar-no-computador) |
| Publicar minha cópia no Streamlit | [Publicação com GitHub](docs/EXECUTAR_E_PUBLICAR.md#publicar-uma-cópia-no-streamlit-community-cloud) |
| Modificar uma tela, filtro ou base | [Manual de adaptação](docs/ADAPTAR.md) |
| Conferir os dados e a metodologia | [Fontes, métodos e testes](docs/METODOS.md) |

## Coleta convencional ANA

O script [`coletar_ana.py`](coletar_ana.py), descrito na metodologia, consulta o ServiceANA e preserva respostas XML, tabelas CSV e o registro de falhas. Requer Python 3.10 ou superior. Execute `python coletar_ana.py --help` para consultar as opções. A conversão dos registros mensais em série diária é uma etapa posterior.

## Estrutura

- [`Painel_Tres_Marias/app.py`](Painel_Tres_Marias/app.py) abre a interface de análise no endereço publicado, incluindo a consulta livre.
- [`Painel_Tres_Marias/app_publica.py`](Painel_Tres_Marias/app_publica.py) abre a consulta livre.
- [`Painel_Tres_Marias/painel.py`](Painel_Tres_Marias/painel.py) e [`visualizacoes.py`](Painel_Tres_Marias/visualizacoes.py) compõem as telas. As rotinas de cálculo e leitura ficam nos módulos ao lado.
- [`Painel_Tres_Marias/dados_painel.zip`](Painel_Tres_Marias/dados_painel.zip) contém o acervo de exemplo, os recursos das telas e os resultados reproduzíveis do experimento mensal.
- [`docs/`](docs/) reúne os manuais de execução, publicação, adaptação e métodos.
- Dentro de `dados_painel.zip`, a pasta `ANA_Etapa02/` contém as rotinas de tratamento citadas no TCC (`selecionar_limpar.py` e `integrar_clima.py`), as entradas e os resultados intermediários (inventário, qualidade e cobertura, histórico de limpeza e manifesto de integridade). A pasta `previsao_mensal/` contém as rotinas do experimento de previsão (`previsao.py`, `modelagem_temporal.py`, `calibracao_final.py`) e os resultados reproduzíveis (`backtest.csv`, `metricas.csv`, `projecoes.csv`).

## Como citar

FERREIRA, Marianna Brandão. **Desenvolvimento de uma plataforma interativa para análise hidroclimática**. Trabalho de Conclusão de Curso (Graduação em Engenharia de Recursos Hídricos e do Meio Ambiente) – Universidade Federal Fluminense, Niterói, 2026. Orientador: Prof. Dr. Márcio Cataldi.

## Licença

O código está disponível sob a [licença MIT](LICENSE). Os dados de terceiros incluídos no pacote de exemplo (ANA, ONS, NOAA e acervo climático) seguem as condições de uso das respectivas fontes.

Desenvolvido por Marianna Brandão Ferreira, Universidade Federal Fluminense.
