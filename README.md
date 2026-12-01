# Soil monitoring app

Servidor HTTP em Rust para receber leituras de humidade, pH e temperatura do solo e armazená-las no MongoDB.

## Executar com Docker Compose

Requisitos: Docker Engine e Docker Compose v2 (`docker compose`).

Na raiz do repositório, construa e inicie o MongoDB, a API Rust e o frontend:

```sh
docker compose up --build -d
```

O Compose aguarda o MongoDB ficar saudável antes de iniciar o servidor, e o frontend aguarda a API. Acompanhe a inicialização com:

```sh
docker compose ps
docker compose logs -f
```

Abra o painel React em <http://localhost:8080>. O frontend encaminha as chamadas da API ao servidor. A API também fica disponível em <http://localhost:7878>, e seu endpoint de saúde em <http://localhost:7878/health>.

Para parar os serviços sem apagar os dados:

```sh
docker compose down
```

Para apagar também o banco e todas as leituras persistidas:

```sh
docker compose down --volumes
```

As portas do MongoDB, da API e do frontend estão vinculadas a `127.0.0.1` para não ficarem expostas a outras máquinas da rede.

## Requisitos para execução nativa

- Rust (com Cargo)
- MongoDB em execução
- PNPM

O banco padrão é `soil_monitoring`. A API cria a coleção Time Series `readings_ts` na inicialização; ela usa `timestamp` como campo de tempo, `device_id` como metadado e granularidade de minutos. A coleção regular `readings`, se já existir, não é alterada nem migrada; a API e o painel passam a usar somente `readings_ts`, então os dados antigos não aparecerão até serem migrados. Para criar a coleção manualmente no `mongosh`:

```javascript
use soil_monitoring
db.createCollection("readings_ts", {
  timeseries: {
    timeField: "timestamp",
    metaField: "device_id",
    granularity: "minutes"
  }
})
```

## Configuração e execução

Na pasta `server`, configure a conexão se necessário e inicie o servidor:

```sh
export MONGODB_URI='mongodb://localhost:27017'
export MONGODB_DATABASE='soil_monitoring'
export SERVER_ADDR='0.0.0.0:7878'
cargo run
```

Por padrão, o servidor escuta em `0.0.0.0:7878` para aceitar conexões de dispositivos na rede local. 

Na inicialização, o servidor valida a configuração da coleção Time Series existente ou a cria se estiver ausente. O MongoDB 8.0 cria o índice composto de metadados e tempo; a consulta do painel filtra por dispositivo e intervalo de timestamps. `GET /api/devices` usa agregação para listar dispositivos, pois o comando `distinct` não é suportado em coleções Time Series. O endpoint `GET /health` verifica a conexão com o MongoDB.

## Frontend React

O painel é uma aplicação React + TypeScript estilizada com Tailwind CSS. Para executá-la em modo de desenvolvimento, inicie primeiro o servidor e rode:

```sh
cd frontend
pnpm install
pnpm start
```

O servidor de desenvolvimento React abre em <http://localhost:3000> e encaminha as chamadas para a API em `http://localhost:7878`. O Docker Compose serve a versão de produção pelo Nginx.

## Séries temporais

Com os serviços em execução, abra `http://localhost:8080` para visualizar humidade, pH e temperatura nas últimas 24 horas, 7 dias ou 30 dias. Também é possível informar data e hora inicial e final e aplicar um intervalo personalizado. Cada gráfico mostra a média da métrica no intervalo selecionado.

As rotas `GET /api/devices` e `GET /api/readings` não exigem chave de API. A consulta de séries aceita `device_id`, `from` e `to` como parâmetros RFC 3339 e retorna todas as leituras do dispositivo dentro do período, ordenadas por timestamp, além das médias de cada métrica. Cada média considera apenas as leituras que contêm aquela métrica. Períodos extensos podem produzir respostas grandes e aumentar o consumo de memória no servidor e no navegador.

## Enviar uma leitura

`POST /readings` recebe uma leitura, mantendo o formato unitário:

```sh
curl -i http://localhost:7878/readings \
  -H 'content-type: application/json' \
  -d '{"device_id":"esp32-sala","humidity_percent":42.7,"timestamp":"2026-11-24T19:30:00Z"}'
```

## Enviar um lote de leituras

Cada dispositivo pode enviar várias leituras acumuladas em uma única chamada para `POST /readings/batch`. O `device_id` fica no topo do pedido; cada item tem seu próprio timestamp e pode incluir um ou mais campos de medição:

```sh
curl -i http://localhost:7878/readings/batch \
  -H 'content-type: application/json' \
  -d '{
    "device_id": "esp32-sala",
    "readings": [
      {"timestamp":"2026-11-24T19:30:00Z","humidity_percent":42.7},
      {"timestamp":"2026-11-24T19:31:00Z","soil_ph":6.5},
      {"timestamp":"2026-11-24T19:32:00Z","temperature_c":23.1},
      {"timestamp":"2026-11-24T19:33:00Z","humidity_percent":43.0,"soil_ph":6.4,"temperature_c":23.2}
    ]
  }'
```

Uma leitura pode incluir `humidity_percent` (0 a 100), `soil_ph` (0 a 14) e `temperature_c` (graus Celsius). Cada item precisa incluir ao menos um desses campos e um timestamp RFC 3339 com fuso horário. Campos não enviados não são armazenados. A API grava um `_id` ObjectId gerado pelo MongoDB para cada documento e responde `201 Created` com a quantidade e os IDs inseridos na mesma ordem dos itens enviados. Cada request para `/readings/batch` aceita até 6.000 leituras.

O envio unitário responde `201 Created` com o ID da leitura. Timestamps são armazenados como BSON Date UTC. Valores de medição, timestamps ou intervalos inválidos recebem `400 Bad Request`; JSON malformado ou incompatível com o formato esperado recebe `422 Unprocessable Entity`. Como os IDs são gerados no servidor, reenviar um lote após perder a resposta pode criar duplicatas.

As gravações concorrentes de `POST /readings` e `POST /readings/batch` são reunidas por até 10 ms, agrupando no máximo 1.000 documentos de vários requests em cada comando MongoDB. Um request individual pode conter até 6.000 documentos; nesse caso, ele é gravado sozinho em uma operação. Cada request aguarda a confirmação da gravação e recebe somente os IDs dos seus próprios documentos.

Durante a carga, o servidor emite linhas `[mongo-write]` com métricas agregadas em janelas de aproximadamente 1 segundo: `queue_wait_avg_ms`/`queue_wait_max_ms` medem o tempo do início do enfileiramento até o worker retirar cada request; `collect_avg_ms` mede o tempo de formação do lote; e `insert_many_avg_ms`/`insert_many_max_ms` medem a duração da chamada do driver MongoDB, incluindo a comunicação com o banco, não apenas o tempo registrado pelo profiler do MongoDB.

## Gerar dados de teste

O script [seed.js](./scripts/seed.js) gera leituras por minuto por 360 dias (12 meses de 30 dias) para cada um dos 100 dispositivos — 51.840.000 leituras no total — e cria `readings_ts` como Time Series se ainda não existir. Cada dispositivo recebe uma das sete combinações de sensores disponíveis, indicada no nome pelos sufixos `H` (humidade), `P` (pH) e `T` (temperatura), por exemplo `seed-device-001 (H-T)` ou `seed-device-002 (P-T)`. Humidade, pH e temperatura variam como senóides com período de 24 horas; a fase, a amplitude e o valor médio mudam entre dispositivos. Reserve tempo e espaço em disco e execute em um banco de teste dedicado.

Na raiz do repositório, rode:

```sh
mongosh "mongodb://localhost:27017/soil_monitoring_seed" --file scripts/seed.js
```

Com o MongoDB do Docker Compose, inicie primeiro o serviço do banco e envie o arquivo do host para o `mongosh` no container:

```sh
docker compose up -d mongo
docker compose exec -T mongo mongosh "mongodb://localhost:27017/soil_monitoring_seed" < scripts/seed.js
```

Para visualizar esses dados no painel, inicie o servidor apontando para o mesmo banco:

```sh
cd server
MONGODB_DATABASE=soil_monitoring_seed cargo run
```

O script não apaga dados anteriores; executá-lo novamente acrescenta outro conjunto de leituras. Com o Compose, a conexão entre os containers usa o URI interno `mongodb://mongo:27017`; a variável `MONGODB_DATABASE` seleciona o mesmo banco no servidor:

```sh
MONGODB_DATABASE=soil_monitoring_seed docker compose up --build -d server
```

## Testes de carga (k6)

Os três testes usam k6 via Docker Compose e são restritos à API local na porta 7878. Eles gravam dados no MongoDB — use um ambiente de desenvolvimento e, de preferência, um banco de teste separado. Os dados permanecem no volume `mongo_data` depois que os containers param.

### Carga com taxa crescente

O [loadtest.js](./scripts/loadtest.js) envia lotes contínuos de 60 leituras (uma hora de timestamps por lote) para `/readings/batch`. Os workers têm `device_id` próprio e alternam entre as sete combinações de sensores. A taxa de chegada sobe de 1 para 10, 20 e 50 requisições por segundo, mantendo cada etapa por 30 segundos, e então reduz a carga por 10 segundos.

Execute na raiz do repositório:

```sh
docker compose --profile loadtest run --rm k6
```

O k6 mede duração e taxa de falha das requisições HTTP, além da taxa de sucesso dos checks de gravação. Os limites são menos de 1% de requisições falhas, p95 de duração abaixo de 500 ms e mais de 99% dos checks bem-sucedidos. O Compose inicia o servidor e o MongoDB se necessário.

### Ondas horárias

O [hourly-wave-test.js](./scripts/hourly-wave-test.js) envia uma requisição em paralelo por dispositivo em cada onda, com 60 leituras que cobrem uma hora. As ondas aumentam de 1 dispositivo até 25%, 50%, 75% e 100% de `MAX_DEVICES` (padrão: 25), eliminando etapas repetidas; a próxima onda começa quando todas as respostas da atual chegam. IDs são prefixados com `HOURLY_RUN_ID`.

Configure um banco separado para este teste e execute:

```sh
MONGODB_DATABASE=soil_monitoring_hourly_test docker compose up --build -d server
MAX_DEVICES=100 HOURLY_RUN_ID=local-01 MONGODB_DATABASE=soil_monitoring_hourly_test \
  docker compose --profile hourly-wave run --rm hourly-wave-test
```

O script mede, por onda, o número de dispositivos e leituras, o tempo de preparação dos dados, a duração total da onda e as latências média e máxima das requisições; também informa quantas falharam. Aborta se alguma gravação falhar ou se a onda levar 1 segundo ou mais. As requisições individuais têm timeout de 1 segundo. O script não coleta métricas de CPU, RAM ou disco; monitore esses recursos separadamente.

### Capacidade com dispositivos concorrentes

O [capacity-test.js](./scripts/capacity-test.js) simula dispositivos que enviam continuamente lotes de 60 leituras com humidade, pH e temperatura. O número de dispositivos virtuais aumenta em etapas de 25%, 50%, 75% e 100% do alvo, cada uma com duração de 5 segundos, e permanece no alvo por mais 10 segundos. `MAX_DEVICES` define o alvo (padrão: 25); IDs usam o prefixo de `CAPACITY_RUN_ID`.

```sh
MAX_DEVICES=1000 CAPACITY_RUN_ID=local-01 \
  docker compose --profile capacity run --rm capacity-test
```

O teste reporta periodicamente a quantidade de dispositivos ativos e a duração da resposta observada. O k6 também mede duração e falhas das requisições e sucesso dos checks, com limites de menos de 1% de falhas, p95 abaixo de 1 segundo e mais de 99% dos checks bem-sucedidos. Aborta assim que uma resposta ultrapassa 1 segundo ou um lote não é gravado. O número máximo de dispositivos depende dos recursos disponíveis, e o teste não contabiliza o total de registros inseridos.
