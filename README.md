# DeFi DEX Scanner Bot

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-williandev-ff5f5f?logo=ko-fi)](https://ko-fi.com/williandev)

**English** | [Português](#defi_combo_scanner_bot-1)

Python 3.11+ bot that scans DeFi arbitrage opportunities, Furucombo-style, using **live real data** from DEXs/APIs, with **opt-in real execution on Arbitrum**.

## Important notice

- The project is designed to work with **live real data**.
- Real mode is **opt-in** and currently focused on **Arbitrum**.
- Real mode **uses a wallet, private key and RPC**.
- Real mode **signs transactions** and may send on-chain swaps.
- If you enable real mode, you assume **full financial risk**.

## Features

- Opportunity scanner with **real data** from DEXs/APIs (Dexscreener, GeckoTerminal, 0x).
- Real pool lookup and price comparison per chain.
- Execution estimate with real data before any on-chain send.
- Gross and net profit calculation (gas + slippage aware).
- Persistence in SQLite.
- Optional Telegram alerts.
- Continuous loop with error handling that keeps the bot alive.
- Local FastAPI dashboard to track opportunities and errors.
- Real mode on Arbitrum with your own wallet, ERC-20 approval and execution via 0x.

## Stack

- **Python 3.11+**
- **web3.py / eth-account** - on-chain interaction and signing
- **FastAPI + uvicorn** - local dashboard
- **httpx / requests** - API clients
- **python-dotenv** - configuration
- **SQLite** - persistence

## Quick start

```bash
python -m venv venv
source venv/bin/activate   # Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
python main.py
```

Run bot + dashboard together:

```bash
python run_all.py   # dashboard at http://localhost:5055
```

## Configuration

Copy `.env.example` to `.env` and fill the values. Where to get each key:

| Variable | Where to get |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Create a bot with [@BotFather](https://t.me/BotFather) on Telegram |
| `TELEGRAM_CHAT_ID` | Get it with [@userinfobot](https://t.me/userinfobot) |
| `ZEROX_API_KEY` | [0x dashboard](https://dashboard.0x.org/) |
| `ONEINCH_API_KEY` | [1inch developer portal](https://portal.1inch.dev/) |
| `RPC_ARBITRUM` / `RPC_BASE` / etc. | [Alchemy](https://www.alchemy.com/), [Infura](https://www.infura.io/) or public RPCs |
| `EXECUTION_WALLET_ADDRESS` / `EXECUTION_PRIVATE_KEY` | Your own wallet (use a **disposable** one - never your main wallet) |

Main safety flags:

- `DRY_RUN=true` - monitoring only, nothing is sent on-chain (default).
- `REAL_EXECUTION_ENABLED=false` - real execution stays off unless explicitly enabled.

Real execution requires **both** `REAL_EXECUTION_ENABLED=true` **and** `DRY_RUN=false`, plus `RPC_ARBITRUM`, `ZEROX_ENABLED=true` and the wallet variables.

## Project structure

```text
Bot-defi/
├── main.py               # scanner loop
├── dashboard.py          # FastAPI dashboard
├── run_all.py            # bot + dashboard together
├── config.py             # .env settings
├── storage.py / models.py
├── connectors/           # dexscreener, geckoterminal, 0x, 1inch
├── chains/               # base, arbitrum, bsc, ...
├── scanners/             # dex_price, pool, route scanners
├── simulator/            # route simulator, profit calculator
├── execution/            # real on-chain executor (Arbitrum)
└── utils/
```

## Known limitations

- Real execution works **only on Arbitrum** and only for `stable -> token -> stable` style routes.
- It is **not a flash-loan contract** and does **not guarantee atomic arbitrage** - if prices move between legs, results can be worse than estimated.
- DEX data is limited by the public API rate limits of Dexscreener/GeckoTerminal/0x.

## ☕ Support this project

This project is open-source and free. If it helped you, consider supporting -
it keeps development going and new bots coming.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Crypto donations**

| Coin | Address |
|------|---------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contact:** willianfcamara.dev@gmail.com

---

# defi_combo_scanner_bot

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-williandev-ff5f5f?logo=ko-fi)](https://ko-fi.com/williandev)

Bot em Python 3.11+ para buscar oportunidades DeFi no estilo Furucombo, com **dados reais ao vivo** e **execução real opt-in na Arbitrum**.

## Aviso importante

- O projeto foi desenhado para trabalhar com **dados reais ao vivo**.
- O modo real é **opcional** e hoje está focado em **Arbitrum**.
- O modo real **usa wallet, private key e RPC**.
- O modo real **assina transações** e pode enviar swaps on-chain.
- Se você ativar o modo real, você assume **risco financeiro total**.

## Funcionalidades do MVP

- Scanner de oportunidades com **dados reais** de DEXs/APIs.
- Consulta de pools reais e comparação de preços por chain.
- Estimativa de execução com dados reais antes do envio on-chain.
- Cálculo de lucro bruto e líquido.
- Persistência em SQLite.
- Alertas opcionais no Telegram.
- Loop contínuo com tratamento de erros sem derrubar o bot.
- Dashboard local em FastAPI para acompanhar oportunidades e erros.
- Modo real em Arbitrum com wallet própria, aprovação ERC-20 e execução via 0x.

## Estrutura

```text
defi_combo_scanner_bot/
├── main.py
├── dashboard.py
├── run_all.py
├── config.py
├── requirements.txt
├── .env.example
├── README.md
├── telegram_alert.py
├── storage.py
├── models.py
├── connectors/
│   ├── __init__.py
│   ├── dexscreener_client.py
│   ├── geckoterminal_client.py
│   ├── oneinch_client.py
│   └── zerox_client.py
├── chains/
│   ├── __init__.py
│   ├── base.py
│   ├── arbitrum.py
│   └── bsc.py
├── scanners/
│   ├── __init__.py
│   ├── dex_price_scanner.py
│   ├── pool_scanner.py
│   └── route_scanner.py
├── simulator/
│   ├── __init__.py
│   ├── route_simulator.py
│   └── profit_calculator.py
└── utils/
    ├── __init__.py
    └── logger.py
```

## Instalação

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

No Windows PowerShell, o equivalente é:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python main.py
```

## Configuração `.env`

Edite o arquivo `.env` com os valores desejados.

Exemplo:

```env
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=

LOOP_SECONDS=30
START_AMOUNT_USD=30
MIN_NET_PROFIT_USD=0.005
MIN_NET_PROFIT_PCT=0.0
MAX_SLIPPAGE_PCT=0.5
MAX_GAS_COST_USD=0.20

MIN_LIQUIDITY_USD=50000
MIN_VOLUME_24H_USD=10000
MIN_TXNS_24H=20

ENABLE_BASE=true
ENABLE_ARBITRUM=true
ENABLE_BSC=true
ENABLE_POLYGON=true
ENABLE_OPTIMISM=true
ENABLE_ETHEREUM=false

DEXSCREENER_ENABLED=true
GECKOTERMINAL_ENABLED=true
ZEROX_ENABLED=true
ONEINCH_ENABLED=false

ZEROX_API_KEY=
ONEINCH_API_KEY=

REAL_EXECUTION_ENABLED=false
EXECUTION_WALLET_ADDRESS=
EXECUTION_PRIVATE_KEY=
EXECUTION_SLIPPAGE_PCT=0.5
EXECUTION_TX_TIMEOUT_SECONDS=300

RPC_BASE=
RPC_ARBITRUM=
RPC_BSC=
RPC_POLYGON=
RPC_OPTIMISM=
RPC_ETHEREUM=

DASHBOARD_HOST=0.0.0.0
DASHBOARD_PORT=5055
DASHBOARD_REFRESH_SECONDS=10

DRY_RUN=true
LOG_LEVEL=INFO
```

## Telegram

1. Abra o Telegram e fale com `@BotFather`.
2. Crie um bot e copie o `TELEGRAM_BOT_TOKEN`.
3. Obtenha seu `TELEGRAM_CHAT_ID`.
4. Preencha as variáveis no `.env`.

Se Telegram não estiver configurado, o bot apenas registra o alerta no terminal.

## Como funciona o fluxo

- O bot carrega a configuração via `.env`.
- Habilita as chains configuradas.
- Busca pools e preços reais em DEXs/APIs.
- Usa apenas tokens da whitelist por chain.
- Compara oportunidades e calcula o lucro líquido.
- Salva tudo no SQLite `opportunities.db`.
- Envia alerta no Telegram se a oportunidade estiver aprovada.
- Repete no intervalo definido por `LOOP_SECONDS`.

## Whitelist de tokens por chain

O scanner não procura tokens aleatórios. Ele trabalha só com a whitelist abaixo:

- **Base**
  - Stable: `USDC`
  - Tokens: `WETH`, `cbETH`, `wstETH`, `DAI`

- **Arbitrum**
  - Stable: `USDC`
  - Tokens: `WETH`, `ARB`, `WBTC`, `GMX`, `LINK`, `USDT`

- **BSC**
  - Stable: `USDT`
  - Tokens: `WBNB`, `BTCB`, `ETH`, `CAKE`, `USDC`

- **Polygon**
  - Stable: `USDC`
  - Tokens: `WETH`, `WMATIC`, `WBTC`, `DAI`, `QUICK`, `USDT`

O scanner busca:

- `stable -> token -> stable` em estratégias DEX x DEX;
- `stable -> tokenA -> tokenB -> stable` em rotas triangulares quando existirem pools reais.

Se a chain não tiver stable configurada, ela é ignorada com aviso no log.

## Regras de lucro líquido

O projeto suporta dois limites independentes para aprovar uma oportunidade:

- `MIN_NET_PROFIT_USD`: lucro líquido mínimo em dólar.
- `MIN_NET_PROFIT_PCT`: lucro líquido mínimo em percentual.

A regra de aprovação funciona assim:

- Se os dois valores forem maiores que zero, **os dois** precisam ser atendidos.
- Se apenas um deles for maior que zero, o bot usa **somente esse** limite.
- Se ambos estiverem vazios ou zero, o bot não aplica filtro de lucro e usa apenas os limites de custo.

Isso continua funcionando como **estimativa baseada em dados reais**.

## Modo real na Arbitrum

O modo real atual executa apenas na **Arbitrum** e usa:

- `USDC` como token de entrada e saída da rota;
- `ETH` para pagar gas;
- quotes e transações via **0x**;
- aprovação ERC-20 automática quando necessário.

### O que você precisa configurar

- `REAL_EXECUTION_ENABLED=true`
- `DRY_RUN=false`
- `ENABLE_ARBITRUM=true`
- `ZEROX_ENABLED=true`
- `RPC_ARBITRUM=<seu RPC>`
- `EXECUTION_WALLET_ADDRESS=<sua wallet>`
- `EXECUTION_PRIVATE_KEY=<private key da wallet>`

### Como o executor trabalha

- Ele valida a rota aprovada pelo scanner.
- Confere saldo da wallet.
- Gera quote real na 0x para cada perna da rota.
- Faz aprovação ERC-20 se precisar.
- Envia as transações e aguarda receipt.
- Soma o gas real e calcula o lucro líquido em USDC.

### Limitação atual

- O executor real está focado em rotas **stable -> token -> stable** e sequências equivalentes.
- Ele **não é um contrato de flash loan**.
- Ele **não garante arbitragem atômica** entre múltiplas DEXs.
- Se o preço mudar entre as pernas, você pode ter resultado pior que o esperado.

## Dashboard web

O dashboard agora tem uma área dedicada para destacar oportunidades **APPROVED**:

- resumo apenas com registros `status='APPROVED'`;
- card grande com a última oportunidade aprovada;
- tabela separada só com oportunidades aprovadas;
- filtro na tabela geral para `All`, `Approved` e `Rejected`.

Importante:

- `APPROVED` significa **aprovado pelos filtros do scanner**;
- `EXECUTED` significa que o executor real enviou a rota on-chain com sucesso;
- enquanto `DRY_RUN=true`, o bot fica em **monitoramento apenas**;
- o dashboard é **somente leitura** e não assina transações.

### Rodar somente o bot

```bash
python main.py
```

### Rodar somente o dashboard

```bash
python dashboard.py
```

### Rodar bot + dashboard juntos

```bash
python run_all.py
```

O dashboard fica em:

```text
http://localhost:5055
```

Em um servidor Linux/VPS, use:

```text
http://IP_DO_SERVIDOR:5055
```

### Endpoints úteis

- `GET /api/stats` — estatísticas gerais, com campos APPROVED separados;
- `GET /api/approved/stats` — estatísticas somente de APPROVED;
- `GET /api/opportunities` — oportunidades recentes;
- `GET /api/approved` — oportunidades recentes apenas APPROVED;
- `GET /api/errors` — erros recentes.

## SQLite

O banco é criado automaticamente em:

```text
opportunities.db
```

Tabela:

- `opportunities`

Campos principais:

- `created_at`
- `chain`
- `strategy_type`
- `route`
- `amount_in_usd`
- `amount_out_usd`
- `gross_profit_usd`
- `gross_profit_pct`
- `estimated_gas_usd`
- `estimated_slippage_usd`
- `net_profit_usd`
- `net_profit_pct`
- `status`
- `reason`
- `raw_json`

## Rodando como serviço no Ubuntu

### Opção 1: systemd

Crie um service como exemplo:

```ini
[Unit]
Description=defi_combo_scanner_bot
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/defi_combo_scanner_bot
ExecStart=/opt/defi_combo_scanner_bot/venv/bin/python main.py
Restart=always
RestartSec=5
EnvironmentFile=/opt/defi_combo_scanner_bot/.env

[Install]
WantedBy=multi-user.target
```

Depois:

```bash
sudo systemctl daemon-reload
sudo systemctl enable defi_combo_scanner_bot
sudo systemctl start defi_combo_scanner_bot
sudo systemctl status defi_combo_scanner_bot
```

### Opção 2: pm2

Se você preferir usar `pm2` para manter o processo vivo:

```bash
pm2 start main.py --interpreter ./venv/bin/python --name defi_combo_scanner_bot
pm2 save
pm2 startup
```

## Próximos passos de evolução

- Integrar mais DEXs e pools por chain.
- Melhorar a avaliação de slippage com mais granularidade.
- Adicionar filtros por token, chain e limite de risco.
- Incluir backtesting e métricas de performance.
- Separar estratégias por módulos de regras mais avançadas.

## Observação final

Este MVP foi desenhado para funcionar com **dados reais de DEX/API** e com **execução real opt-in na Arbitrum**.

## ☕ Apoie o projeto

Este projeto é open-source e gratuito. Se ele te ajudou, considere apoiar —
ajuda a manter o desenvolvimento e novos bots chegando.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Doações em cripto**

| Moeda | Endereço |
|-------|----------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contato:** willianfcamara.dev@gmail.com
