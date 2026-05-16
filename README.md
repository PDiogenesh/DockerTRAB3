# Arquitetura de Alta Disponibilidade com WordPress e Nginx

Este projeto implementa uma infraestrutura com Docker composta por MySQL, tres instancias WordPress e um balanceador de carga Nginx. O objetivo e distribuir as requisicoes entre as instancias da aplicacao usando Round Robin.

## Integrantes
| Pedro Diógenes
| Erich Schlaepfer
| Rebeca Pinheiro 
| Matheus Vasconcelos 

## Estrutura

- `mysql-db`: banco de dados MySQL com armazenamento persistente em `mysql_data/`.
- `wordpress1`, `wordpress2`, `wordpress3`: instancias da aplicacao WordPress.
- `nginx`: balanceador de carga na porta `80`.
- `wordpress-net`: rede Docker bridge usada na comunicacao entre os containers.
- `locust`: gerador de carga usado nos testes do Trabalho 3.

## Pre-requisitos

- Docker
- Docker Compose

## Executar com Docker Compose

Na pasta do projeto, execute:

```bash
docker-compose up -d
```

Depois acesse:

```text
http://localhost
```

Para verificar os containers:

```bash
docker ps
```

Para testar via terminal:

```bash
curl -I http://localhost
```

## Executar Manualmente sem Docker Compose

Crie a rede:

```bash
docker network create wordpress-net
```

Crie o MySQL:

```bash
docker run -d --name mysql-db --network wordpress-net ^
  -e MYSQL_ROOT_PASSWORD=r00t ^
  -e MYSQL_DATABASE=wordpress ^
  -e MYSQL_USER=usr-wordpress ^
  -e MYSQL_PASSWORD=pwd-wordpress ^
  -v %cd%/mysql_data:/var/lib/mysql ^
  mysql:5.7
```

Crie as tres instancias WordPress:

```bash
docker run -d --name wordpress1 --network wordpress-net ^
  -v %cd%/html:/var/www/html ^
  -e WORDPRESS_DB_HOST=mysql-db ^
  -e WORDPRESS_DB_USER=usr-wordpress ^
  -e WORDPRESS_DB_PASSWORD=pwd-wordpress ^
  -e WORDPRESS_DB_NAME=wordpress ^
  wordpress:5.4.2-php7.2-apache

docker run -d --name wordpress2 --network wordpress-net ^
  -v %cd%/html:/var/www/html ^
  -e WORDPRESS_DB_HOST=mysql-db ^
  -e WORDPRESS_DB_USER=usr-wordpress ^
  -e WORDPRESS_DB_PASSWORD=pwd-wordpress ^
  -e WORDPRESS_DB_NAME=wordpress ^
  wordpress:5.4.2-php7.2-apache

docker run -d --name wordpress3 --network wordpress-net ^
  -v %cd%/html:/var/www/html ^
  -e WORDPRESS_DB_HOST=mysql-db ^
  -e WORDPRESS_DB_USER=usr-wordpress ^
  -e WORDPRESS_DB_PASSWORD=pwd-wordpress ^
  -e WORDPRESS_DB_NAME=wordpress ^
  wordpress:5.4.2-php7.2-apache
```

Crie o Nginx:

```bash
docker run -d --name nginx -p 80:80 --network wordpress-net ^
  -v %cd%/nginx.conf:/etc/nginx/nginx.conf:ro ^
  -v %cd%/html:/usr/share/nginx/html ^
  nginx:1.19.0
```

Para remover a infraestrutura manual:

```bash
docker stop mysql-db wordpress1 wordpress2 wordpress3 nginx
docker rm mysql-db wordpress1 wordpress2 wordpress3 nginx
docker network rm wordpress-net
```

## Trabalho 3 - Testes de Carga com Locust

O Locust foi adicionado ao `docker-compose.yaml` para executar testes de carga contra o Nginx, que distribui as requisicoes entre as instancias WordPress.

### Cenarios

Foram testados quatro cenarios:

- `texto_300kb` (`/?p=5`): post somente texto de aproximadamente 300 KB.
- `texto_400kb` (`/?p=8`): post somente texto de aproximadamente 400 KB.
- `imagem_1mb` (`/?p=15` + GET explicito da imagem): post com imagem de aproximadamente 1 MB — o Locust faz o GET da pagina HTML e em seguida um GET direto do arquivo de imagem para transferir os dados reais.
- `hibrido_3pag` (`/?p=5`, `/?p=8`, `/?p=15` + imagem): cenario hibrido com tres GETs em sequencia por iteracao do usuario, cobrindo texto 300 KB, texto 400 KB e imagem 1 MB.

Cada cenario foi executado variando:

- usuarios simultaneos: `152`, `155`, `159`;
- instancias WordPress: `1`, `2`, `3`;
- duracao por teste: `30s`.

Total:

```text
4 cenarios x 3 quantidades de usuarios x 3 quantidades de instancias = 36 testes
```

### Comportamento do Locust

O `locust/locustfile.py` usa `wait_time = constant(0)`, ou seja, os usuarios virtuais fazem requisicoes continuamente sem pausa entre elas. Para cada iteracao, o usuario faz um GET para cada caminho definido em `TARGET_PATHS` (separados por virgula).

No cenario `imagem_1mb`, `TARGET_PATHS` inclui tanto o caminho do post HTML quanto o caminho direto da imagem, garantindo que o trafego de 1 MB seja efetivamente transferido (o Locust nao baixa recursos embutidos no HTML automaticamente).

### Arquivos Importantes

- `locust/locustfile.py`: script de comportamento dos usuarios.
- `scripts/run-load-tests.ps1`: executa todos os testes.
- `scripts/generate-bar-graphs.py`: gera graficos de barras em SVG.
- `scripts/generate-graphs.py`: gera graficos de linha em SVG e o `summary.csv`.
- `reports/summary.csv`: resumo das metricas coletadas.
- `reports/bar_graphs/`: graficos de barras finais em SVG (36 arquivos).
- `reports/graphs/`: graficos de linha em SVG (16 arquivos).
- `nginx-1.conf`, `nginx-2.conf`, `nginx.conf`: configuracoes para 1, 2 e 3 instancias.

### Rodar Todos os Testes

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s"
```

Para rodar apenas alguns cenarios, informe as chaves desejadas:

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s" -Scenarios texto_300kb,imagem_1mb
```

### Gerar os Graficos Novamente

```powershell
python scripts/generate-graphs.py
python scripts/generate-bar-graphs.py
```

## Entrega do Trabalho e Resultados

A pasta principal para avaliacao deste trabalho e a `entrega_professor/`. Nela se encontram:
- Todos os gráficos gerados (`entrega_professor/graficos_importantes/`)
- Todos os CSVs de estatísticas (`entrega_professor/csvs_importantes/`)
- A explicação detalhada da arquitetura de testes (`entrega_professor/EXPLICACAO_TESTES_LOCUST.md`)

Abaixo estao **alguns dos principais graficos de barras** obtidos durante os testes (com 152 usuarios simulados). Para ver os demais graficos (com 155 e 159 usuarios, graficos de throughput e graficos de linha), por favor, acesse a pasta `entrega_professor/graficos_importantes/`.

As metricas destacadas abaixo sao:
- percentil 95 (P95) do tempo de resposta;
- taxa de falha (%);

### Texto 300 KB — P95 com 152 usuarios

![Texto 300 KB - P95 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/texto_300kb_p95_152users.svg)

### Texto 300 KB — Taxa de Falha com 152 usuarios

![Texto 300 KB - Taxa de falha 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/texto_300kb_taxa_falha_152users.svg)

### Texto 400 KB — P95 com 152 usuarios

![Texto 400 KB - P95 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/texto_400kb_p95_152users.svg)

### Texto 400 KB — Taxa de Falha com 152 usuarios

![Texto 400 KB - Taxa de falha 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/texto_400kb_taxa_falha_152users.svg)

### Imagem 1 MB — P95 com 152 usuarios

![Imagem 1 MB - P95 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/imagem_1mb_p95_152users.svg)

### Imagem 1 MB — Taxa de Falha com 152 usuarios

![Imagem 1 MB - Taxa de falha 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/imagem_1mb_taxa_falha_152users.svg)

### Hibrido 3 Paginas — P95 com 152 usuarios

![Hibrido 3 paginas - P95 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/hibrido_3pag_p95_152users.svg)

### Hibrido 3 Paginas — Taxa de Falha com 152 usuarios

![Hibrido 3 paginas - Taxa de falha 152 usuarios](entrega_professor/graficos_importantes/graficos_de_barras/hibrido_3pag_taxa_falha_152users.svg)

### CSVs Importantes

Os resultados completos, bem como o consolidado de todas as execucoes, encontram-se na pasta `entrega_professor/csvs_importantes/`. Destacam-se:
- `summary.csv`: Resumo de todas as 36 execucoes, consolidando Request Count, P95 e Failure Count.
- `texto_300kb_1wp_152users_stats.csv` (e os demais `*_stats.csv`): Metricas detalhadas de cada execucao.

## Observacao

Os usuarios simultaneos utilizados (152, 155, 159) foram escolhidos na zona de transicao, onde a degradacao de desempenho comeca a aparecer. Nessa faixa, cenarios com 2 e 3 instancias apresentaram falhas HTTP e conexoes encerradas/resetadas em alguns testes, indicando que o gargalo pode estar no WordPress/PHP/Apache, no MySQL ou nos recursos do ambiente Docker local.

O cenario `imagem_1mb` inclui um GET explicito do arquivo de imagem porque o Locust nao baixa automaticamente os recursos embutidos no HTML do WordPress. Sem esse GET adicional, o trafego real de 1 MB nao seria transferido, comprometendo a representatividade do teste.
