# 🎯 Radar +EV

> Sistema de recomendação pré-jogo para identificação de apostas com valor esperado positivo (+EV) em mercados estatísticos de futebol.

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![Poetry](https://img.shields.io/badge/poetry-2.3-purple.svg)](https://python-poetry.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Testes](https://github.com/MDProgramado/radar_ev/actions/workflows/testes.yml/badge.svg)](https://github.com/MDProgramado/radar_ev/actions/workflows/testes.yml)

> **Aviso sobre resultados antigos.** Até 23/12/2026, o EV dos mercados com par Over/Under pagava pela odd sem
> a margem da casa, o que inflava o resultado. Oportunidades e resultados de backtest gerados antes disso são
> **inválidos**. O backtest agora recalcula o EV com a odd oferecida, mas ainda não foi refeito com os dados reais.

## 📋 Visão Geral

O Radar +EV analisa mercados estatísticos de futebol (escanteios, cartões) usando:

1. **API-Football** — dados de jogos, odds da Betano, estatísticas históricas
2. **Modelo Poisson** — calcula probabilidade real de eventos (ex: total escanteios > 9.5)
3. **Comparação de odds** — probabilidade do modelo × odd oferecida pela Betano (EV). A margem da casa é removida
   só para estimar a probabilidade do mercado
4. **Regras de negócio** — motivação, escalação, derby mode, janela pré-match
5. **Alertas Telegram** — oportunidades aprovadas são enviadas ao usuário

## 🚀 Instalação

```bash
# Clone o repositório
git clone https://github.com/MDProgramado/radar_ev.git
cd radar_ev

# Instale dependências com Poetry
poetry install

# Copie e configure o .env
cp .env.example .env
# Edite .env com suas credenciais
```

## ⚡ Uso Rápido

```bash
# Modo mock (sem API real, para teste)
poetry run python -m radar_ev.orchestrator --mock

# Modo real (requer chaves válidas no .env)
poetry run python -m radar_ev.orchestrator

# Testar conectividade com a API
poetry run python test_api.py
```

## 🧪 Testes

São 244 testes (pytest), rodados na CI a cada push e a cada PR.

```bash
# Rodar todos os testes
poetry run pytest

# Com cobertura
poetry run pytest --cov=radar_ev --cov-report=term-missing

# Apenas um módulo
poetry run pytest tests/test_predictor.py -v
```

## 🏗️ Arquitetura

```
[Agendador Cron] → [Orquestrador] → [FootballAPICollector]
                                   → [Predictor (Poisson)]
                                   → [RulesEngine]
                                   → [TelegramSender]
```

### Estrutura de Diretórios

```
radar_ev/
├── .env.example            # Template de variáveis de ambiente
├── pyproject.toml           # Configuração Poetry
├── Dockerfile               # Deploy containerizado
├── test_api.py              # Script de teste de conectividade
├── src/radar_ev/
│   ├── config.py            # Carrega .env via pydantic-settings
│   ├── models.py            # Match, Odds, Prediction, Opportunity
│   ├── http_client.py       # Cliente HTTP com retry e logging
│   ├── ev_calculator.py     # Cálculos de valor esperado
│   ├── rules.py             # Motor de regras RN01–RN05
│   ├── predictor.py         # Modelo Poisson (escanteios + cartões)
│   ├── mock_data.py         # Dados fictícios para testes
│   ├── orchestrator.py      # Pipeline principal
│   ├── logger.py            # Configuração do structlog
│   ├── alert/telegram.py    # Envio via Telegram
│   └── collectors/
│       ├── football_api.py  # Wrapper da API-Football
│       └── odds_collector.py # (depreciado)
└── tests/                   # Testes unitários e de integração
```

## 📊 Modelo Poisson

**Premissa:** O número de escanteios/cartões segue uma distribuição de Poisson.

```
λ_total = média_favor_mandante + média_contra_visitante
P(total > 9.5) = 1 – Σ P(X=k) para k=0..9
Odd justa = 1 / P(total > 9.5)
EV% = (P(total > 9.5) × odd_oferecida − 1) × 100
```

A aposta paga pela odd oferecida, então é ela que entra no EV. A remoção da margem (par Over/Under) serve só para
estimar a probabilidade do mercado e comparar com o modelo; ela não entra no pagamento.

Exemplo: modelo diz 55%, a casa paga 1,90 no Over e 1,90 no Under. O mercado, sem margem, diz 50%.
EV = (0,55 × 1,90 − 1) × 100 = **4,5%**. A versão antiga pagava 2,00 (a odd sem margem) e dava 10%.

### Backtest

```bash
poetry run python -m radar_ev.backtester
```

O backtest não usa o `ev_percent` gravado: recalcula `(confidence × offered_odd − 1) × 100` para cada oportunidade
e só mantém as que passam no `MIN_EV_PERCENT` com a fórmula certa. O lucro real (`profit`) já usava a odd oferecida.

## 🐳 Docker

```bash
docker build -t radar-ev .
docker run --env-file .env radar-ev
docker run --env-file .env radar-ev python -m radar_ev.orchestrator --mock
```

## 📅 Agendamento (Cron)

```cron
*/30 * * * * cd /opt/radar_ev && docker run --rm --env-file .env radar-ev >> /var/log/radar_ev.log 2>&1
```

## ⚙️ Configuração (.env)

| Variável | Descrição | Default |
|----------|-----------|---------|
| `RAPIDAPI_KEY` | Chave API-Football | *obrigatório* |
| `RAPIDAPI_HOST` | Host da API | `v3.football.api-sports.io` |
| `TELEGRAM_TOKEN` | Token do bot Telegram | *obrigatório* |
| `TELEGRAM_CHAT_ID` | ID do chat/grupo | *obrigatório* |
| `MIN_EV_PERCENT` | EV mínimo (%) | `5.0` |
| `PRE_MATCH_HOURS` | Janela pré-jogo (horas) | `4` |
| `DERBY_TEAMS` | Times derby (CSV) | `Flamengo,Fluminense,...` |

### 🗄️ Banco de dados (Turso)

Por padrão o sistema usa um arquivo SQLite local (`data/history.db` e
`data/cache.db`), ideal para desenvolvimento. Em ambientes efêmeros (ex.:
GitHub Actions), defina as variáveis abaixo para persistir os dados no
[Turso](https://turso.tech) (SQLite na nuvem). Se qualquer uma estiver
ausente, o fallback local é usado automaticamente — sem quebrar o dev local.

| Variável | Descrição | Default |
|----------|-----------|---------|
| `TURSO_DATABASE_URL` | URL do banco Turso (ex.: `libsql://radar-<org>.turso.io`) | — |
| `TURSO_AUTH_TOKEN` | Token de acesso ao Turso | — |

```bash
# Exemplo (CI/produção) — sem elas, usa data/*.db local
export TURSO_DATABASE_URL="libsql://radar-<org>.turso.io"
export TURSO_AUTH_TOKEN="<token>"
```

As credenciais são lidas do ambiente do processo e nunca ficam no código.

## 📝 Regras de Negócio

- **RN01** — Motivação ≥ 7.0 (jogos decisivos)
- **RN02** — Escalação confirmada (mercados de gols)
- **RN03** — Derby mode (bloqueia gols, permite cartões)
- **RN04** — Bet Builders (placeholder)
- **RN05** — Apenas pré-jogo

---

**Autor:** Maicon Douglas | **Versão:** 1.0.0
