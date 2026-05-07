# Agent Log - Contexto do Projeto

Atualizado em: 2026-05-06

## Atualizacao 2026-05-06 - Reestruturacao completa dos cenarios

### Resumo das mudancas

O trabalho foi completamente reestruturado apos a versao anterior. Os cenarios, posts, quantidades de usuarios e metricas dos graficos foram alterados. Os arquivos `.md` e a pasta `entrega_professor/` foram atualizados para refletir o estado atual.

### 1. `locust/locustfile.py`

- `wait_time = constant(0)`: sem pausa entre requisicoes (igual a versao anterior).
- Le `TARGET_PATHS` (separados por virgula) e faz um GET para cada caminho por iteracao.
- Sem nenhuma tarefa de POST ou login — apenas GETs.

### 2. Cenarios atuais (`scripts/run-load-tests.ps1`)

| Chave | Caminho(s) | Descricao |
|---|---|---|
| `texto_300kb` | `/?p=5` | Post somente texto de ~300 KB |
| `texto_400kb` | `/?p=8` | Post somente texto de ~400 KB |
| `imagem_1mb` | `/?p=15` + GET da imagem | HTML do post + GET direto da imagem de ~1 MB |
| `hibrido_3pag` | `/?p=5`, `/?p=8`, `/?p=15` + imagem | 3 GETs em sequencia cobrindo os 3 cenarios acima |

O cenario `imagem_1mb` inclui o GET direto do arquivo:

```
/wp-content/uploads/2026/05/AsterNovi-belgii-flower-1mb-1.jpg
```

Isso foi necessario porque o Locust nao baixa recursos embutidos no HTML automaticamente.

### 3. Quantidades de usuarios

- `152`, `155`, `159` (zona de transicao escolhida para observar degradacao gradual).
- Taxa de spawn: 15 usuarios/s para 152 e 155; 16 usuarios/s para 159.

### 4. Instancias WordPress

- `1`, `2`, `3` (igual a versao anterior).

### 5. Total de testes

```text
4 cenarios x 3 quantidades de usuarios x 3 quantidades de instancias = 36 testes
```

### 6. `scripts/generate-bar-graphs.py` — Metricas e graficos

- **3 metricas por grafico**: P95 (ms), Taxa de falha (%), Throughput (req/s).
- Estrutura dos graficos: para cada combinacao (cenario, usuarios), um grafico com eixo X = instancias (1, 2, 3).
- Total de graficos de barras: `4 cenarios x 3 usuarios x 3 metricas = 36 SVGs` em `reports/bar_graphs/`.
- Eixo Y do P95 fixo em **1800 ms** para manter escala comparavel entre graficos.
- Throughput lido diretamente dos `*_stats.csv` individuais (coluna `Requests/s` da linha `Aggregated`).

### 7. `scripts/generate-graphs.py` — Graficos de linha

- Metricas: **P95** e **Failure Count** (2 metricas).
- Para cada cenario e metrica, gera dois graficos de linha:
  - Por usuarios (series = instancias).
  - Por instancias (series = usuarios).
- Total: `4 cenarios x 2 metricas x 2 agrupamentos = 16 SVGs` em `reports/graphs/`.
- Tambem gera `reports/summary.csv` com as colunas: `scenario`, `instances`, `users`, `Request Count`, `95%`, `Failure Count`.

### 8. `entrega_professor/`

- `csvs_importantes/`: substituido pelos 36 `*_stats.csv` atuais + `summary.csv` (37 arquivos no total).
- `graficos_importantes/`: substituido pelos 52 SVGs de `reports/bar_graphs/` + 16 SVGs de `reports/graphs/` = 68 arquivos.
- `EXPLICACAO_TESTES_LOCUST.md`: atualizado para refletir os cenarios, comportamento e metricas atuais.

### Observacoes dos resultados atuais

- Com 152 usuarios, a maioria dos cenarios ficou sem falhas em 1 instancia.
- Com 2 e 3 instancias, apareceram falhas em alguns cenarios mesmo em 152 usuarios (especialmente `texto_300kb` e `texto_400kb`).
- O cenario `hibrido_3pag` com 2 e 3 instancias registrou falhas ja em 159 usuarios (85 falhas em 2 WP, 46 em 3 WP).
- O P95 de `texto_300kb` com 3 instancias ficou em 7200-7300 ms para 152 e 155 usuarios, indicando degradacao inesperada com mais instancias (possivel overhead de sincronizacao/banco).

---

## Atualizacao 2026-05-05 - Orientacoes do professor

Mudancas aplicadas conforme orientacoes passadas em aula:

### 1. `locust/locustfile.py`
- Removido `wait_time` (era `between(1, 3)`) → substituido por `constant(0)` para requisicoes continuas sem pausa.
- O cenario hibrido agora usa TARGET_PATHS com multiplos paths separados por virgula (ex: `/?p=5,/?p=10,/?p=13`), resultando em 3 GETs em sequencia por iteracao do usuario.
- Apenas GETs (sem POST, login, etc.).

### 2. `scripts/run-load-tests.ps1`
- Quantidades de usuarios alteradas para `150, 200, 250` (zona de transicao mais interessante para analise).
- Cenario hibrido renomeado de `hibrido_1mb_texto_400kb` (/?p=17) para `hibrido_3gets` com TARGET_PATHS=`/?p=5,/?p=10,/?p=13` (3 GETs em sequencia).
  - Motivo: o Locust nao baixa as imagens embutidas no HTML do WordPress, entao o `/?p=17` com imagem de 1MB nao testava o tamanho real. O cenario hibrido agora pede os 3 posts em sequencia, variando o tamanho de pagina.
- Taxas de spawn ajustadas para 15, 20 e 25.

### 3. `scripts/generate-bar-graphs.py`
- Metricas reduzidas a APENAS 2 conforme pedido do professor:
  - **P95** (percentil 95 em ms) - eixo Y fixo em **1800 ms** para todos os graficos de tempo (mesma escala para comparacao).
  - **Taxa de falha (%)** - calculada como `falhas / total * 100`.
- Eixo X: numero de usuarios (150, 200, 250) OU numero de instancias (1, 2, 3).
- Valores numericos exibidos acima de cada barra.
- Cenario hibrido atualizado para `hibrido_3gets`.

### 4. `scripts/generate-graphs.py`
- Cenario `hibrido_1mb_texto_400kb` substituido por `hibrido_3gets`.
- Metricas reduzidas a P95 e Falhas.
- Usuarios atualizados para 150, 200, 250.

### Problema das imagens no Locust
O Locust faz GET apenas na pagina HTML do WordPress, nao baixa os recursos embutidos (imagens, CSS, JS). Portanto, um post com imagem de 1MB no WordPress nao resulta em 1MB transferido por requisicao Locust - apenas o HTML e baixado (~alguns KB). Para contornar isso sem complicar demais, o cenario hibrido foi redesenhado para fazer 3 GETs em sequencia (paginas de tamanhos diferentes), o que aumenta a carga por iteracao de usuario e varia o tamanho de transferencia por ciclo.

---

## Atualizacao 2026-05-04

O Trabalho 3 foi ajustado para a matriz atual pedida pelo usuario:

- `/?p=5`: `imagem_1mb`, post com imagem de aproximadamente 1 MB.
- `/?p=10`: `post_400kb`, texto de aproximadamente 400 KB.
- `/?p=13`: `imagem_300kb`, imagem de aproximadamente 300 KB.
- `/?p=17`: `hibrido_1mb_texto_400kb`, imagem de aproximadamente 1 MB e texto de aproximadamente 400 KB.

A matriz consolidada agora e:

```text
4 cenarios x 3 quantidades de usuarios x 3 quantidades de instancias = 36 testes
```

Foram executados os 18 testes complementares para `imagem_1mb` e `hibrido_1mb_texto_400kb` com duracao de `30s`; os 18 testes de `post_400kb` e `imagem_300kb` ja existiam e foram reaproveitados no consolidado. O arquivo `reports/summary.csv` ficou com 36 linhas, 9 por cenario.

O script `scripts/run-load-tests.ps1` agora aceita filtro por cenario:

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s" -Scenarios imagem_1mb,hibrido_1mb_texto_400kb
```

Os geradores `scripts/generate-graphs.py` e `scripts/generate-bar-graphs.py` foram atualizados para considerar apenas os 4 cenarios atuais no resumo/graficos novos.

Observacao dos testes: em 1000 usuarios, o cenario hibrido teve falhas HTTP 500 e o Locust registrou aviso de CPU acima de 90% em pelo menos uma execucao, entao essa carga deve ser interpretada como saturacao do ambiente.

## Visao geral

Este projeto e um ambiente Docker para estudar alta disponibilidade e balanceamento de carga com WordPress, MySQL, Nginx e Locust.

O objetivo principal ate agora foi montar uma arquitetura com varias instancias WordPress atras de um Nginx usando balanceamento Round Robin, depois executar testes de carga variando quantidade de usuarios e quantidade de instancias da aplicacao.

## Arquitetura atual

Servicos definidos em `docker-compose.yaml`:

- `mysql-db`: banco MySQL 5.7, com dados persistidos em `mysql_data/`.
- `wordpress1`: WordPress 5.4.2 com PHP 7.2 e Apache.
- `wordpress2`: segunda instancia WordPress igual a primeira.
- `wordpress3`: terceira instancia WordPress igual a primeira.
- `nginx`: balanceador de carga exposto na porta `80`.
- `locust`: gerador de carga exposto na porta `8089`.

Rede Docker:

- `wordpress-net`: rede bridge compartilhada pelos containers.

Volumes principais:

- `./html:/var/www/html` nas instancias WordPress.
- `./mysql_data:/var/lib/mysql` no MySQL.
- `./locust:/mnt/locust` no Locust.
- `./reports:/mnt/locust/reports` para salvar CSVs dos testes.

## Balanceamento Nginx

Existem tres arquivos de configuracao para alternar a quantidade de instancias WordPress durante os testes:

- `nginx-1.conf`: usa apenas `wordpress1`.
- `nginx-2.conf`: usa `wordpress1` e `wordpress2`.
- `nginx.conf`: usa `wordpress1`, `wordpress2` e `wordpress3`.

O Nginx usa upstream chamado `wordpress` e faz `proxy_pass http://wordpress`. Como nao ha estrategia especial configurada, o comportamento e Round Robin padrao do Nginx.

O `docker-compose.yaml` usa a variavel `NGINX_CONF`:

```powershell
${NGINX_CONF:-./nginx.conf}:/etc/nginx/nginx.conf:ro
```

Assim, o script de testes consegue recriar o Nginx apontando para 1, 2 ou 3 instancias.

## WordPress e banco

O WordPress esta persistido em `html/`, incluindo `wp-config.php`, `wp-content/`, `wp-admin/` e `wp-includes/`.

As credenciais usadas no Compose sao:

- Banco: `wordpress`
- Usuario: `usr-wordpress`
- Senha: `pwd-wordpress`
- Root password MySQL: `r00t`
- Host do banco para WordPress: `mysql-db`

Essas credenciais estao no projeto para ambiente local e academico.

## Locust

Arquivo principal:

- `locust/locustfile.py`

O comportamento do usuario virtual e:

- Le a variavel `TARGET_PATHS`.
- Separa multiplos caminhos por virgula.
- Para cada caminho, faz `GET`.
- `wait_time = constant(0)`: sem pausa entre requisicoes — usuarios fazem requisicoes continuamente.

Classe principal:

- `WordpressUser(HttpUser)`

Task principal:

- `view_posts`

## Cenarios de teste atuais

Os testes do Trabalho 3 usam quatro cenarios:

- `texto_300kb` (`/?p=5`): post somente texto de aproximadamente 300 KB.
- `texto_400kb` (`/?p=8`): post somente texto de aproximadamente 400 KB.
- `imagem_1mb` (`/?p=15` + GET da imagem): post com imagem de aproximadamente 1 MB, com GET explicito do arquivo de imagem.
- `hibrido_3pag` (`/?p=5`, `/?p=8`, `/?p=15` + imagem): cenario hibrido com 3 GETs em sequencia.

Variacoes executadas:

- Usuarios simultaneos: `152`, `155`, `159`.
- Instancias WordPress: `1`, `2`, `3`.
- Duracao: `30s` por teste.

Total:

```text
4 cenarios x 3 quantidades de usuarios x 3 quantidades de instancias = 36 testes
```

## Automacao dos testes

Script principal:

- `scripts/run-load-tests.ps1`

O script:

1. Define os cenarios de teste.
2. Sobe `mysql-db`, `wordpress1`, `wordpress2`, `wordpress3` e `locust`.
3. Para cada quantidade de instancias, define `NGINX_CONF`.
4. Recria o container `nginx`.
5. Executa o Locust em modo headless.
6. Salva CSVs em `reports/`.
7. Ao final, roda `python scripts/generate-graphs.py` e `python scripts/generate-bar-graphs.py`.

Comando para rodar todos os testes:

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s"
```

## Relatorios gerados

Pasta principal:

- `reports/`

Arquivos importantes:

- `reports/summary.csv`: consolidado das metricas agregadas (colunas: scenario, instances, users, Request Count, 95%, Failure Count).
- `reports/*_stats.csv`: metricas finais de cada execucao.
- `reports/*_stats_history.csv`: historico durante cada teste.
- `reports/*_failures.csv`: falhas por teste.
- `reports/*_exceptions.csv`: excecoes por teste.
- `reports/graphs/`: graficos de linha em SVG (16 arquivos).
- `reports/bar_graphs/`: graficos de barras em SVG (36 arquivos).

Contagem atual:

- CSVs de stats: 36 (um por combinacao cenario/instancias/usuarios).
- SVGs em `reports/graphs/`: 16.
- SVGs em `reports/bar_graphs/`: 36.

## Geracao de graficos

Scripts:

- `scripts/generate-graphs.py`
- `scripts/generate-bar-graphs.py`

`generate-graphs.py`:

- Le `reports/*_stats.csv`.
- Procura a linha `Aggregated`.
- Gera ou atualiza `reports/summary.csv`.
- Gera graficos de linha em `reports/graphs/` (P95 e Failure Count, por usuarios e por instancias).

`generate-bar-graphs.py`:

- Le `reports/summary.csv` e os `*_stats.csv` individuais (para Throughput).
- Gera graficos de barras em `reports/bar_graphs/`.
- Metricas: P95 (eixo Y fixo em 1800 ms), Taxa de falha (%), Throughput (req/s).
- Estrutura: para cada (cenario, usuarios), um grafico com X = instancias (1, 2, 3).

Comando para regenerar todos os graficos:

```powershell
python scripts/generate-graphs.py
python scripts/generate-bar-graphs.py
```

## README

O `README.md` foi atualizado com:

- Descricao da arquitetura.
- Pre-requisitos.
- Como executar com Docker Compose.
- Como executar manualmente.
- Secao do Trabalho 3 com cenarios e usuarios atuais.
- Como rodar todos os testes.
- Como gerar graficos.
- Exemplos de graficos finais.
- Observacao sobre o GET explicito da imagem no cenario `imagem_1mb`.

## Estado do repositorio

- `entrega_professor/csvs_importantes/`: contem os 36 `*_stats.csv` atuais + `summary.csv`.
- `entrega_professor/graficos_importantes/`: contem os SVGs atuais de `reports/bar_graphs/` e `reports/graphs/`.
- `entrega_professor/EXPLICACAO_TESTES_LOCUST.md`: atualizado para os cenarios e metricas atuais.

## Comandos uteis

Subir o ambiente:

```powershell
docker-compose up -d
```

Ver containers:

```powershell
docker ps
```

Ver logs do Nginx:

```powershell
docker logs --tail 60 nginx
```

Rodar smoke test manual pelo Locust:

```powershell
docker-compose exec -e TARGET_PATHS="/?p=5" locust locust -f locustfile.py --host http://nginx --headless -u 1 -r 1 -t 5s --csv reports/smoke_test
```

Rodar bateria completa:

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s"
```

Regenerar graficos de linha e resumo:

```powershell
python scripts/generate-graphs.py
```

Regenerar graficos de barras:

```powershell
python scripts/generate-bar-graphs.py
```

## Pontos de atencao

- `mysql_data/` e uma pasta de dados locais e pode ficar grande.
- `html/` contem uma instalacao WordPress inteira versionada/local no workspace.
- O ambiente usa imagens antigas por requisito/contexto do trabalho: MySQL 5.7, WordPress 5.4.2 PHP 7.2, Nginx 1.19.0.
- O arquivo `nginx.conf` atual representa o cenario com 3 instancias.
- Para testar 1 ou 2 instancias, usar `NGINX_CONF` ou o script de testes.
- O cenario `imagem_1mb` faz dois GETs por iteracao (HTML + imagem), o que dobra o numero de requisicoes registradas pelo Locust nesse cenario em relacao aos de texto puro.

## Proximos passos possiveis

- Escrever a analise final comparando 1, 2 e 3 instancias nos cenarios atuais.
- Incluir interpretacao dos graficos no README ou em um relatorio separado.
- Investigar por que cenarios com mais instancias (2 e 3 WP) apresentaram mais falhas em alguns casos (possivel gargalo no banco MySQL compartilhado).
- Conferir limites de Apache/PHP/MySQL se o objetivo for reduzir falhas.
