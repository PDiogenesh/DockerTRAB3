# Explicacao dos Testes de Carga com Locust

Este material resume como os testes foram feitos, desde a criacao/configuracao do Locust ate a geracao dos CSVs e graficos usados na apresentacao.

## 1. O que foi separado nesta pasta

Pasta `entrega_professor/`:

- `csvs_importantes/`: contem os 36 CSVs principais de estatisticas finais do Locust, um para cada combinacao testada, mais o `summary.csv` consolidado.
- `graficos_importantes/`: contem os graficos finais em SVG, gerados a partir do `summary.csv` e dos CSVs individuais.
- `EXPLICACAO_TESTES_LOCUST.md`: este roteiro de explicacao.

Os 36 CSVs principais seguem esta matriz:

```text
4 cenarios x 3 cargas de usuarios x 3 quantidades de instancias = 36 testes
```

## 2. Arquitetura usada

O ambiente foi montado com Docker Compose no arquivo `docker-compose.yaml`.

Servicos usados:

- `mysql-db`: banco MySQL 5.7 usado pelo WordPress.
- `wordpress1`, `wordpress2`, `wordpress3`: tres instancias iguais do WordPress.
- `nginx`: balanceador de carga, exposto na porta `80`.
- `locust`: gerador de carga, com a imagem `locustio/locust:2.24.1`.

O Nginx fica na frente das instancias WordPress. Os usuarios simulados pelo Locust acessam o Nginx, e o Nginx distribui as requisicoes para as instancias WordPress usando Round Robin.

Foram usados tres arquivos de configuracao do Nginx:

- `nginx-1.conf`: usa apenas `wordpress1`.
- `nginx-2.conf`: usa `wordpress1` e `wordpress2`.
- `nginx.conf`: usa `wordpress1`, `wordpress2` e `wordpress3`.

Assim foi possivel comparar o desempenho com 1, 2 e 3 instancias.

## 3. Como o Locust foi criado

No `docker-compose.yaml`, foi adicionado o servico `locust`:

```yaml
locust:
  image: locustio/locust:2.24.1
  container_name: locust
  ports:
    - "8089:8089"
  volumes:
    - ./locust:/mnt/locust
    - ./reports:/mnt/locust/reports
  working_dir: /mnt/locust
  command: -f locustfile.py --host http://nginx
```

Pontos importantes:

- `./locust:/mnt/locust`: coloca o arquivo `locustfile.py` dentro do container.
- `./reports:/mnt/locust/reports`: salva os CSVs gerados pelo Locust na pasta local `reports/`.
- `--host http://nginx`: o alvo dos testes e o container `nginx`, nao uma instancia WordPress especifica.

## 4. Comportamento simulado no Locust

O comportamento dos usuarios virtuais esta em `locust/locustfile.py`.

Resumo do funcionamento:

- O Locust le a variavel de ambiente `TARGET_PATHS`.
- Essa variavel define qual post (ou quais posts) do WordPress sera acessado.
- Multiplos caminhos podem ser definidos separados por virgula — o usuario faz um GET para cada caminho em sequencia.
- `wait_time = constant(0)`: sem pausa entre requisicoes — os usuarios fazem requisicoes continuamente.

Trecho principal:

```python
class WordpressUser(HttpUser):
    # Sem espera entre tarefas: usuarios fazem requisicoes continuamente
    wait_time = constant(0)

    @task
    def view_posts(self):
        for path in _target_paths():
            self.client.get(path, name=path)
```

Ou seja: cada usuario simulado acessa os caminhos definidos repetidamente durante todo o tempo do teste, sem pausa.

## 5. Cenarios testados

Foram testados 4 cenarios:

| Cenario | Caminho(s) acessado(s) | Descricao |
|---|---|---|
| `texto_300kb` | `/?p=5` | Post somente texto de aproximadamente 300 KB |
| `texto_400kb` | `/?p=8` | Post somente texto de aproximadamente 400 KB |
| `imagem_1mb` | `/?p=15` + GET do arquivo de imagem | HTML do post + GET direto da imagem de ~1 MB |
| `hibrido_3pag` | `/?p=5`, `/?p=8`, `/?p=15` + imagem | 3 GETs em sequencia por iteracao |

**Por que o cenario `imagem_1mb` inclui um GET separado da imagem?**

O Locust nao baixa recursos embutidos no HTML (imagens, CSS, JS) — ele faz apenas o GET da pagina HTML. Se o teste pedisse so `/?p=15`, apenas o HTML seria baixado (~alguns KB), e o trafego real de 1 MB nao seria transferido. Para corrigir isso, o script define `TARGET_PATHS` incluindo tambem o caminho direto do arquivo de imagem:

```
/?p=15,/wp-content/uploads/2026/05/AsterNovi-belgii-flower-1mb-1.jpg
```

Assim, cada iteracao do usuario baixa o HTML do post e depois baixa o arquivo de imagem de ~1 MB, representando o trafego real.

Para cada cenario, foram testadas:

- cargas de usuarios: `152`, `155`, `159`;
- instancias WordPress: `1`, `2`, `3`;
- duracao por teste: `30s`.

Os valores `152`, `155` e `159` foram escolhidos como zona de transicao, onde a degradacao de desempenho comeca a ser observada.

## 6. Automacao dos testes

Os testes foram automatizados no script `scripts/run-load-tests.ps1`.

Comando para rodar a bateria completa:

```powershell
.\scripts\run-load-tests.ps1 -Duration "30s"
```

O script faz este fluxo:

1. Define os 4 cenarios de teste.
2. Sobe os containers `mysql-db`, `wordpress1`, `wordpress2`, `wordpress3` e `locust`.
3. Para cada quantidade de instancias, escolhe o arquivo Nginx correto.
4. Recria o container `nginx` com 1, 2 ou 3 instancias no balanceamento.
5. Executa o Locust em modo headless para cada combinacao (cenario x usuarios).
6. Salva os CSVs em `reports/`.
7. Ao final, gera o `summary.csv` e os graficos.

Exemplo do comando Locust executado pelo script:

```powershell
docker-compose exec -e TARGET_PATHS="/?p=5" locust locust `
  -f locustfile.py `
  --host http://nginx `
  --headless `
  -u 152 `
  -r 15 `
  -t "30s" `
  --csv reports/texto_300kb_1wp_152users `
  --csv-full-history
```

Parametros principais:

- `-u`: numero de usuarios simultaneos.
- `-r`: taxa de criacao de usuarios por segundo (spawn rate).
- `-t`: duracao do teste.
- `--csv`: prefixo dos arquivos CSV gerados.
- `--csv-full-history`: salva historico do teste ao longo do tempo.

## 7. Como os CSVs foram gerados

Para cada execucao, o Locust gera arquivos como:

```text
texto_300kb_1wp_152users_stats.csv
texto_300kb_1wp_152users_failures.csv
texto_300kb_1wp_152users_exceptions.csv
texto_300kb_1wp_152users_stats_history.csv
```

O arquivo mais importante para comparacao final e o `*_stats.csv`, porque ele contem a linha `Aggregated`, que resume o resultado total da execucao.

Por isso, nesta pasta foram separados os 36 arquivos `*_stats.csv`, um para cada combinacao.

O arquivo `summary.csv` foi gerado lendo a linha `Aggregated` de cada `*_stats.csv`.

Metricas consolidadas no `summary.csv`:

- `Request Count`: total de requisicoes realizadas.
- `95%`: percentil 95 do tempo de resposta em milissegundos (P95).
- `Failure Count`: quantidade de requisicoes com falha.

## 8. Como os graficos foram gerados

Os graficos foram gerados por dois scripts:

- `scripts/generate-graphs.py`: gera graficos de linha em `reports/graphs/` (16 arquivos).
- `scripts/generate-bar-graphs.py`: gera graficos de barras em `reports/bar_graphs/` (36 arquivos).

**Graficos de barras (`bar_graphs/`)**

Para cada combinacao de cenario e quantidade de usuarios, e gerado um grafico com:

- Eixo X: numero de instancias WordPress (1, 2, 3).
- Eixo Y: valor da metrica.

Tres metricas por combinacao:

- **P95**: percentil 95 em ms, com eixo Y fixo em 1800 ms para manter escala comparavel.
- **Taxa de falha (%)**: calculada como `falhas / total * 100`.
- **Throughput (req/s)**: lido da coluna `Requests/s` da linha `Aggregated` de cada `*_stats.csv`.

Total: `4 cenarios x 3 usuarios x 3 metricas = 36 SVGs`.

**Graficos de linha (`graphs/`)**

Para cada combinacao de cenario e metrica, dois graficos de linha:

- Por usuarios (eixo X = usuarios, series = instancias).
- Por instancias (eixo X = instancias, series = usuarios).

Metricas: P95 e Failure Count.

Total: `4 cenarios x 2 metricas x 2 agrupamentos = 16 SVGs`.

## 9. Como explicar os resultados

Uma forma simples de apresentar:

1. Primeiro mostrar a arquitetura: Locust → Nginx → WordPress → MySQL.
2. Explicar que o Nginx foi alterado para testar 1, 2 e 3 instancias.
3. Mostrar que cada cenario foi testado com 152, 155 e 159 usuarios.
4. Abrir o `summary.csv` para mostrar que existem 36 linhas, uma por combinacao.
5. Mostrar os graficos de P95 e throughput para avaliar ganho de escala.
6. Depois mostrar os graficos de taxa de falha para discutir saturacao.

Leitura geral dos resultados:

- Com 1 instancia, a maioria dos cenarios ficou sem falhas (especialmente textos e imagem_1mb).
- Com 2 e 3 instancias, apareceram falhas em alguns cenarios (principalmente `texto_300kb` e `texto_400kb`), possivelmente por gargalo no banco MySQL compartilhado.
- O cenario `hibrido_3pag` com 2 e 3 instancias registrou falhas ja em 159 usuarios.
- Isso indica que aumentar instancias WordPress nem sempre elimina gargalos — o banco MySQL pode se tornar o ponto de saturacao.

## 10. Resposta curta caso o professor pergunte "como foi feito?"

Foi criado um container Locust no Docker Compose, apontando para o Nginx. O Nginx balanceia as requisicoes entre 1, 2 ou 3 containers WordPress. O arquivo `locustfile.py` simula usuarios acessando posts especificos do WordPress via GET, sem pausa entre requisicoes (`constant(0)`). Para o cenario de imagem de 1 MB, o Locust tambem faz um GET direto do arquivo de imagem, ja que ele nao baixa recursos embutidos no HTML automaticamente. Um script PowerShell automatiza a troca da configuracao do Nginx, executa o Locust em modo headless para 152, 155 e 159 usuarios, salva os CSVs e depois gera um resumo e graficos das metricas coletadas (P95, taxa de falha e throughput).
