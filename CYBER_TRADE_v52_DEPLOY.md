# CYBER TRADE v5.2 — BUNDLE COMPLETO PARA DEPLOY
> Arquivo único gerado automaticamente. Cole no Claude Code para deploy.
> 39 arquivos | Python 3.11+ | Gemma 4 (paper) + Claude (produção)

## INSTRUÇÕES DE DEPLOY (Claude Code)

```bash
# 1. Criar estrutura
mkdir cyber_trade && cd cyber_trade

# 2. Copiar cada arquivo da seção correspondente abaixo

# 3. Instalar dependências
pip install -r requirements.txt

# 4. Configurar ambiente
cp .env.template .env
# Editar .env com suas chaves de API

# 5. Iniciar Redis (WSL2 ou Docker)
redis-server &

# 6. Iniciar sistema (dois terminais)
python guard.py    # Terminal 1 — PRIMEIRO
python main.py     # Terminal 2
```

---


---
## `CLAUDE.md`

```markdown
# CYBER TRADE v5.2 — CLAUDE CODE PROJECT

## CONTEXTO DO PROJETO

Sistema de trading algorítmico para WDO (Mini Dólar Futuro B3), operando scalping em candles de 5 minutos com 7 agentes de IA especializados. Mercado: B3, contrato WDOFUT, horário 09:15–16:00 BRT.

**Stack:**
- Python 3.11+, asyncio, Redis, SQLite, Telegram Bot
- LLMs: Gemma 4 (Google AI Studio) + Claude Sonnet 4.6 (Anthropic)
- Dados: ProfitDLL (Nelogica Profit Pro) via bridge Python

**Regra de ouro: PAPER_MODE=true sempre, até validação completa.**

---

## ARQUITETURA — 7 AGENTES + LEARN

```
PAPER_MODE=true  → TODOS os agentes usam Gemma 4 (custo ~$0/dia)
PAPER_MODE=false → CYBER e LEARN usam Claude Sonnet 4.6
```

| Agente   | Função                          | Paper          | Produção        | Tipo     |
|----------|---------------------------------|----------------|-----------------|----------|
| GRAPH    | Análise técnica 5m+15m          | Gemma 4 31B    | Gemma 4 31B     | LLM      |
| FLOW     | Fluxo + Tape + CVD + Iceberg    | Gemma 4 31B    | Gemma 4 31B     | LLM      |
| CONTEXT  | Macro DXY + DI1F + Ptax         | Gemma 4 E4B    | Gemma 4 E4B     | LLM      |
| CYBER    | Orquestrador + Decisão final    | Gemma 4 31B    | Claude Sonnet   | LLM      |
| EXEC     | Execução de ordens              | Python puro    | Python puro     | Regras   |
| GUARD    | Watchdog + Saúde do sistema     | Python puro    | Python puro     | Regras   |
| COST_MON | Tokens + Custo + Alertas        | Python puro    | Python puro     | Regras   |
| LEARN    | Otimizador + Pesquisador        | Gemma 4 26B    | Claude Sonnet   | LLM      |

---

## FLUXO POR CANDLE (5min)

```
FASE 1: Pré-filtro local (ATR, horário, cool-down, stop-day, orçamento) → zero custo API
FASE 2: Coleta → ProfitDLL (candles, book, tape) + tape_reader.py (CVD, Iceberg, TPS)
FASE 3: asyncio.gather → GRAPH + FLOW + CONTEXT em paralelo (~3-4s)
FASE 4: CYBER recebe os 3 JSONs → 7 passos → CANCELAR | AGUARDAR | ARMAR
FASE 5: Se ARMAR → EXEC monitora gatilho via tape_reader em tempo real
FASE 6: Gatilho ativado → ordem → monitoramento (break-even + trailing ATR)
FASE 7: COST_MONITOR registra tokens de cada chamada
```

---

## SNIPER MODE

Toggle via Telegram: `SNIPER ON` / `SNIPER OFF`
Persiste no Redis: `redis.set("sniper_mode", "true"/"false")`

| Parâmetro            | Normal   | Sniper   |
|----------------------|----------|----------|
| Score mínimo CYBER   | 65       | 80       |
| Contratos máximos    | 3        | 2        |
| Held vol base        | 300c     | 500c     |
| Iceberg múltiplo     | 3×       | 4×       |
| Break-even           | +3.5 pts | +2.5 pts |
| Trailing ATR         | 3 min    | 2 min    |
| Slippage máximo      | 3.0 pts  | 2.0 pts  |

---

## GESTÃO DE RISCO — PARÂMETROS IMUTÁVEIS

```
Risco por trade  : 1.0% do capital (NUNCA alterável pelo LEARN)
Stop-day         : -2.5% (NUNCA alterável)
Max trades/dia   : 5
Cool-down        : 3 losses → 30 min pausa
Stop > 2×ATR     : NUNCA permitido
R:R < 1.5        : NUNCA autorizar
CVD divergente   : NUNCA autorizar na direção da divergência
DI1F distorcido  : NUNCA autorizar contra a distorção
Latência >5s + deslocamento >1.5pts : CANCELAR automático
Posição às 16:00 : FECHAR (EXEC fecha automaticamente)
```

---

## ESTRUTURA DE ARQUIVOS

```
cyber_trade/
├── CLAUDE.md                        ← este arquivo
├── .env                             ← NUNCA versionar (copiar de .env.template)
├── .env.template                    ← versionar este
├── .gitignore
├── requirements.txt
├── main.py                          ← ponto de entrada
├── guard.py                         ← iniciar PRIMEIRO (processo separado)
│
├── infrastructure/
│   ├── llm_router.py                ← ★ CORE: roteamento LLM + CostMonitor
│   ├── profit_bridge.py             ← bridge ProfitDLL
│   ├── redis_state.py               ← estado persistente
│   ├── database.py                  ← SQLite audit trail
│   ├── telegram_bot.py              ← alertas + bidirecional
│   └── sheets_logger.py             ← Google Sheets (opcional)
│
├── agents/
│   ├── base_agent.py                ← herança para todos os agentes LLM
│   ├── graph_agent.py
│   ├── flow_agent.py
│   ├── context_agent.py
│   ├── cyber_agent.py               ← ★ CRÍTICO: 7 passos + Sniper Mode
│   └── exec_agent.py                ← Python puro, sem LLM
│
├── learn/
│   ├── learn_agent.py
│   ├── learn_optimizer.py
│   ├── learn_researcher.py
│   ├── learn_memory.py
│   └── learn_telegram_handler.py
│
├── tape/
│   └── tape_reader.py               ← CVD, Iceberg, Exaustão TPS, Burst
│
├── skills/                          ← system prompts dos agentes
│   ├── graph_skill.md
│   ├── flow_skill.md
│   ├── context_skill.md
│   ├── cyber_skill.md
│   └── learn_skill.md
│
├── utils/
│   ├── indicators.py                ← EMA, RSI, MACD, ATR, VWAP
│   ├── risk_manager.py              ← sizing, equity filter
│   └── cool_down.py
│
├── logs/
│   └── cost_today.json              ← gerado automaticamente
│
├── openclaw.json                    ← configuração completa do sistema
├── cyber_trade.db                   ← SQLite (gerado)
└── learn_memory.db                  ← memória do LEARN (gerado)
```

---

## CONVENÇÕES DE CÓDIGO

- Todos os agentes LLM herdam `BaseAgent` e chamam `self.invocar()`
- `LLMRouter` é o único ponto de contato com APIs externas
- `CostMonitor` é injetado no router, não nos agentes
- Sniper Mode lido do Redis em cada ciclo (não requer restart)
- JSON inválido do LLM → log de erro → retorno NEUTRO (nunca crash)
- `PAPER_MODE=true` sempre em desenvolvimento e validação

---

## COMANDOS TELEGRAM

```
SNIPER ON           → ativa Sniper Mode (score mínimo 80)
SNIPER OFF          → desativa Sniper Mode (score mínimo 65)
/status             → status do sistema + custo API
/custo              → relatório de custo detalhado por agente
/pausar             → pausa ciclos de trading manualmente
/operar             → retoma ciclos
LEARN, analise ...  → comando manual para o LEARN
APROVO #N           → aprova proposta N do LEARN
REJEITO #N          → rejeita proposta N do LEARN
```

---

## DEPENDÊNCIAS CRÍTICAS

- ProfitDLL: `profit_bridge.py` assume DLL local no Windows (WSL2 ou VM)
- Redis: deve estar rodando antes do `main.py`
- GUARD: deve ser iniciado em processo separado ANTES do `main.py`
- Google AI Studio free tier: ~50 req/dia para Gemma 4 31B (suficiente para paper)

---

## O QUE NÃO FAZER

- Nunca alterar `PAPER_MODE=false` sem completar o checklist de validação
- Nunca remover filtros de segurança (stop-day, score mínimo, CVD)
- Nunca deixar LEARN alterar risco_por_trade ou stop_day
- Nunca ter posição aberta após 16:00 BRT
- Nunca confiar só na IA — operador valida, IA sugere

```

---
## `.env.template`

```text
# ══════════════════════════════════════════════════════════════
# CYBER TRADE v5.2 — CONFIGURAÇÃO DE AMBIENTE
# ══════════════════════════════════════════════════════════════
# ⚠️  NUNCA versionar este arquivo. Adicionar ao .gitignore.
# ⚠️  Fazer backup offline antes de alterar PAPER_MODE.

# ──────────────────────────────────────────────────────────────
# 🔑 APIS
# ──────────────────────────────────────────────────────────────

# Anthropic (Claude) — usado APENAS em PAPER_MODE=false para CYBER/LEARN
# Obter em: https://console.anthropic.com/settings/keys
ANTHROPIC_API_KEY=sk-ant-api03-SUBSTITUA_AQUI

# Google AI Studio (Gemma 4) — usado em AMBOS os modos para GRAPH/FLOW/CONTEXT
# Obter em: https://aistudio.google.com/app/apikey
# Free tier: ~50 req/dia no Gemma 4 31B. Para mais, use o plano pago.
GOOGLE_AI_API_KEY=AI_SUBSTITUA_AQUI

# ──────────────────────────────────────────────────────────────
# 🤖 MODO DE OPERAÇÃO (A VARIÁVEL MAIS IMPORTANTE)
# ──────────────────────────────────────────────────────────────

# true  = Paper Trading — TODOS os agentes usam Gemma 4 (custo ~$0/dia)
# false = Produção Real — CYBER e LEARN usam Claude Sonnet 4.6
#
# ┌─────────────────┬────────────────────────┬──────────────────────┐
# │ Agente          │ PAPER_MODE=true         │ PAPER_MODE=false     │
# ├─────────────────┼────────────────────────┼──────────────────────┤
# │ GRAPH           │ Gemma 4 31B (free)      │ Gemma 4 31B          │
# │ FLOW            │ Gemma 4 31B (free)      │ Gemma 4 31B          │
# │ CONTEXT         │ Gemma 4 E4B (free)      │ Gemma 4 E4B          │
# │ CYBER ★         │ Gemma 4 31B (free)      │ Claude Sonnet 4.6    │
# │ LEARN ★         │ Gemma 4 26B MoE (free)  │ Claude Sonnet 4.6    │
# └─────────────────┴────────────────────────┴──────────────────────┘
# ★ = modelos críticos que mudam na transição
#
# ATENÇÃO: Alterar para false SÓ após cumprir checklist de validação.
PAPER_MODE=true

# ──────────────────────────────────────────────────────────────
# 💰 CONTROLE DE CUSTOS
# ──────────────────────────────────────────────────────────────

# Orçamento diário em USD
# Paper mode: coloque 0.10 (só para monitorar — custo real é ~$0)
# Produção:   recomendado 2.00 (CYBER + LEARN via Claude ≈ $1.00/dia)
DAILY_API_BUDGET_USD=0.10

# Percentual do orçamento que dispara alerta + throttle (0-100)
COST_ALERT_THRESHOLD_PCT=80

# Arquivo de log de custo diário (gerado automaticamente)
COST_LOG_PATH=./logs/cost_today.json

# ──────────────────────────────────────────────────────────────
# 📡 TELEGRAM
# ──────────────────────────────────────────────────────────────
# Obter em: https://t.me/BotFather
TELEGRAM_BOT_TOKEN=123456789:AAH_SUBSTITUA_AQUI
TELEGRAM_CHAT_ID=-1001234567890

# ──────────────────────────────────────────────────────────────
# 📊 GOOGLE SHEETS (opcional — SQLite é fallback)
# ──────────────────────────────────────────────────────────────
GOOGLE_SHEETS_CREDENTIALS=./credentials.json
GOOGLE_SHEETS_ID=SUBSTITUA_ID_DA_PLANILHA

# ──────────────────────────────────────────────────────────────
# 🗄️ BANCO DE DADOS / REDIS
# ──────────────────────────────────────────────────────────────
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

DB_PATH=./cyber_trade.db
MEMORY_DB_PATH=./learn_memory.db
OPENCLAW_JSON_PATH=./openclaw.json

# ──────────────────────────────────────────────────────────────
# 💼 CAPITAL E RISCO
# ──────────────────────────────────────────────────────────────
CAPITAL_INICIAL=50000.00

# ──────────────────────────────────────────────────────────────
# 🔧 SISTEMA
# ──────────────────────────────────────────────────────────────
LOG_LEVEL=INFO

```

---
## `.gitignore`

```text
# CYBER TRADE v5.2 — .gitignore

# ── NUNCA versionar ──────────────────────────────────────────
.env
credentials.json
*.db
*.db-shm
*.db-wal

# ── Logs e dados gerados ─────────────────────────────────────
logs/
*.log

# ── Python ───────────────────────────────────────────────────
__pycache__/
*.py[cod]
*.pyo
.pytest_cache/
.mypy_cache/
venv/
.venv/
*.egg-info/
dist/
build/

# ── OS ───────────────────────────────────────────────────────
.DS_Store
Thumbs.db

# ── IDE ──────────────────────────────────────────────────────
.vscode/
.idea/
*.swp

# ── Versionar ─────────────────────────────────────────────────
# (estes arquivos DEVEM ir para o git)
# .env.template   ✅
# openclaw.json   ✅
# requirements.txt ✅
# CLAUDE.md       ✅
# skills/*.md     ✅

```

---
## `requirements.txt`

```text
# CYBER TRADE v5.2 — requirements.txt
# pip install -r requirements.txt

# ── LLM APIs ────────────────────────────────────────────────
anthropic>=0.40.0              # Claude (CYBER/LEARN em produção)
google-generativeai>=0.8.0    # Gemma 4 via Google AI Studio

# ── Core ────────────────────────────────────────────────────
pydantic>=2.7.0
python-dotenv>=1.0.1

# ── Estado e BD ─────────────────────────────────────────────
redis>=5.0.4
sqlalchemy>=2.0.30

# ── Google APIs (Sheets) ─────────────────────────────────────
google-auth>=2.30.0
google-auth-oauthlib>=1.2.0
google-api-python-client>=2.131.0
gspread>=6.1.2

# ── Telegram ────────────────────────────────────────────────
python-telegram-bot>=21.3

# ── Logging ─────────────────────────────────────────────────
loguru>=0.7.2

# ── Dados e Indicadores ─────────────────────────────────────
numpy>=1.26.4
pandas>=2.2.2

# ── Utilitários ─────────────────────────────────────────────
schedule>=1.2.2
aiohttp>=3.9.5
requests>=2.31.0

```

---
## `openclaw.json`

```json
{
  "version": "5.2",
  "description": "Cyber Trade v5.2 — Gemma 4 Paper + Claude Produção + Sniper Mode + Cost Monitor",
  "gateway": "localhost:3000",

  "llm_routing": {
    "paper_mode_env": "PAPER_MODE",
    "note": "true=Gemma4 em todos | false=Claude no CYBER/LEARN",
    "modelos": {
      "paper": {
        "graph":   "gemma-4-31b-it",
        "flow":    "gemma-4-31b-it",
        "context": "gemma-4-e4b-it",
        "cyber":   "gemma-4-31b-it",
        "learn":   "gemma-4-26b-a4b-it"
      },
      "producao": {
        "graph":   "gemma-4-31b-it",
        "flow":    "gemma-4-31b-it",
        "context": "gemma-4-e4b-it",
        "cyber":   "claude-sonnet-4-6",
        "learn":   "claude-sonnet-4-6"
      }
    }
  },

  "cost_monitor": {
    "orcamento_diario_usd_paper": 0.10,
    "orcamento_diario_usd_producao": 2.00,
    "alert_threshold_pct": 80,
    "throttle_agentes_secundarios": ["graph", "flow", "context"],
    "custo_maximo_por_chamada_usd": 0.50,
    "tokens_input_alerta": 5000
  },

  "agents": {
    "defaults": {
      "temperature": 0.1,
      "max_tokens": 1200,
      "timeout_s": 12
    },
    "list": [
      {
        "id": "graph",
        "name": "GRAPH — Análise Técnica Multi-Timeframe",
        "skill": "./skills/graph_skill.md",
        "workspace": "./workspaces/graph/",
        "timeout_s": 10,
        "prompt_cache": true
      },
      {
        "id": "flow",
        "name": "FLOW — Fluxo + Tape Reading + CVD + Iceberg",
        "skill": "./skills/flow_skill.md",
        "workspace": "./workspaces/flow/",
        "timeout_s": 10,
        "prompt_cache": true
      },
      {
        "id": "context",
        "name": "CONTEXT — Macro DXY + DI1F + Ptax",
        "skill": "./skills/context_skill.md",
        "workspace": "./workspaces/context/",
        "timeout_s": 6,
        "prompt_cache": true
      },
      {
        "id": "cyber",
        "name": "CYBER — Orquestrador e Decisão Final",
        "skill": "./skills/cyber_skill.md",
        "workspace": "./workspaces/cyber/",
        "max_tokens": 1500,
        "timeout_s": 12,
        "prompt_cache": true,
        "telegram_eventos": ["ARMAR", "PREMIUM", "CANCELAR_MACRO", "SNIPER_TOGGLE"]
      },
      {
        "id": "exec",
        "name": "EXEC — Execução Determinística",
        "engine": "python",
        "script": "./agents/exec_agent.py",
        "paper_mode": true
      },
      {
        "id": "guard",
        "name": "GUARD — Watchdog do Sistema",
        "engine": "python",
        "script": "./guard.py",
        "process": "separado",
        "interval_s": 60
      },
      {
        "id": "learn",
        "name": "LEARN — Agente Evolutivo v5.2",
        "skill": "./skills/learn_skill.md",
        "workspace": "./workspaces/learn/",
        "process": "separado",
        "schedule_brt": "12:05",
        "manual_trigger": true,
        "comando_telegram": "LEARN,",
        "limites": {
          "risco_por_trade_pct_max": 1.0,
          "pode_remover_filtros": false,
          "requer_aprovacao": true,
          "max_propostas_por_ciclo": 5
        },
        "telegram_comandos": ["APROVO", "REJEITO", "DADOS", "LEARN,"]
      }
    ]
  },

  "tape_reader": {
    "versao": "4.3",
    "held_prints_min": 2,
    "held_vol_base": 300,
    "iceberg_multiplo": 3.0,
    "iceberg_janela_ms": 60000,
    "tps_exaustao_mult": 4.0,
    "tps_colapso_thresh": 1.0,
    "sweep_niveis_min": 3,
    "sweep_vol_base": 100,
    "sweep_ms_max": 3000,
    "spoof_vol_min": 200,
    "spoof_ms_max": 2000,
    "ny_open_pausa_min": 3,
    "ny_open_limite_min": 15,
    "cvd_limiar_divergencia": 80,
    "trailing_atr_minutos": 3,
    "trailing_floor_pts": 5.0,
    "breakeven_pts": 3.5
  },

  "risk": {
    "risco_por_trade_pct": 1.0,
    "stop_day_pct": 2.5,
    "max_operacoes_dia": 5,
    "max_contratos": 3,
    "rr_minimo": 1.5,
    "score_minimo": 65,
    "score_premium": 85,
    "atr_minimo": 3.0,
    "slippage_maximo_pts": 3.0,
    "cool_down_losses": 3,
    "cool_down_minutos": 30,
    "equity_filter_hard_pct": -3.0,
    "equity_filter_soft_pct": -1.5,
    "latencia_max_segundos": 5.0,
    "deslocamento_max_pts": 1.5
  },

  "sniper_mode": {
    "ativo": false,
    "redis_key": "sniper_mode",
    "telegram_toggle": "SNIPER ON / SNIPER OFF",
    "parametros": {
      "score_minimo": 80,
      "max_contratos": 2,
      "held_vol_base": 500,
      "iceberg_multiplo": 4.0,
      "breakeven_pts": 2.5,
      "trailing_atr_minutos": 2,
      "slippage_maximo_pts": 2.0
    },
    "nota": "Ativado via Telegram → persiste no Redis → lido a cada candle"
  },

  "horarios": {
    "inicio": "09:00",
    "fim": "16:00",
    "proibidos": [
      {"nome": "Abertura",         "inicio": "09:00", "fim": "09:15"},
      {"nome": "Almoço",           "inicio": "12:00", "fim": "13:30"},
      {"nome": "Pré-fechamento",   "inicio": "16:00", "fim": "17:15"}
    ],
    "ny_open_pausa_min": 3,
    "ny_open_limite_min": 15,
    "ptax_janelas_brt": ["10:00", "11:00", "12:00", "13:00"],
    "ptax_cautela_min": 5
  },

  "sessoes": {
    "ABERTURA":      {"inicio": "09:00", "fim": "09:15", "qualidade": "PROIBIDO",   "fator": 0.0},
    "MANHA_INICIAL": {"inicio": "09:15", "fim": "10:15", "qualidade": "MODERADA",   "fator": 0.85},
    "NY_TRANSICAO":  {"inicio": "10:15", "fim": "10:48", "qualidade": "CAUTELA",    "fator": 0.75},
    "MANHA_ATIVA":   {"inicio": "10:48", "fim": "12:00", "qualidade": "EXCELENTE",  "fator": 1.00},
    "ALMOCO":        {"inicio": "12:00", "fim": "13:30", "qualidade": "PROIBIDO",   "fator": 0.0},
    "TARDE_INICIAL": {"inicio": "13:30", "fim": "14:15", "qualidade": "MODERADA",   "fator": 0.80},
    "TARDE_ATIVA":   {"inicio": "14:15", "fim": "15:30", "qualidade": "BOA",        "fator": 0.90},
    "TARDE_FINAL":   {"inicio": "15:30", "fim": "16:00", "qualidade": "MODERADA",   "fator": 0.60},
    "PRE_FECHAMENTO":{"inicio": "16:00", "fim": "17:15", "qualidade": "PROIBIDO",   "fator": 0.0}
  },

  "score_pesos": {
    "graph":   0.35,
    "flow":    0.30,
    "context": 0.20,
    "timing":  0.05
  },

  "score_ajustes": {
    "iceberg_detectado":          +10,
    "held_confirmacao_dupla":     +7,
    "absorcao":                   +5,
    "delta_candle_alto":          +5,
    "sweep_massivo":              +5,
    "regime_coerente":            +5,
    "dxy_alinhado":               +5,
    "rompimento_fraco":           -5,
    "divergencia_delta_preco":    -10,
    "volume_relativo_baixo":      -10,
    "divergencia_win_dxy":        -10,
    "desalinhamento_timeframes":  -10,
    "dxy_contra":                 -10,
    "spoof_detectado":            -15
  },

  "learn_changes": []
}

```

---
## `main.py`

```python
"""
CYBER TRADE v5.2 — MAIN
=========================
Ponto de entrada. Inicializa todos os componentes e roda o ciclo principal.

Executar em dois terminais:
    Terminal 1: python guard.py
    Terminal 2: python main.py

Variável crítica (.env):
    PAPER_MODE=true   → Gemma 4 em todos os agentes (~$0/dia)
    PAPER_MODE=false  → Claude no CYBER/LEARN (produção real)
"""

import asyncio
import logging
import os
from datetime import datetime, time as dtime

from dotenv import load_dotenv
load_dotenv()

from infrastructure.llm_router    import LLMRouter, CostMonitor
from infrastructure.redis_state   import RedisState
from infrastructure.database      import Database
from infrastructure.telegram_bot  import TelegramBot
from infrastructure.profit_bridge import ProfitBridge
from agents.graph_agent   import GraphAgent
from agents.flow_agent    import FlowAgent
from agents.context_agent import ContextAgent
from agents.cyber_agent   import CyberAgent
from agents.exec_agent    import ExecAgent
from tape.tape_reader     import TapeReader
from utils.indicators     import calcular_todos
from utils.risk_manager   import RiskManager
from utils.cool_down      import CoolDown

logging.basicConfig(
    level=os.getenv("LOG_LEVEL", "INFO"),
    format="%(asctime)s %(name)-16s %(levelname)s %(message)s"
)
logger = logging.getLogger("main")
PAPER_MODE = os.getenv("PAPER_MODE", "true").lower() == "true"


class CyberTrade:
    def __init__(self):
        self.tg      = TelegramBot()
        self.redis   = RedisState()
        self.db      = Database()
        self.profit  = ProfitBridge()
        self.tape    = TapeReader()
        self.risk    = RiskManager()
        self.cost_monitor = CostMonitor(alerta_callback=self.tg.alertar)
        self.router  = LLMRouter(self.cost_monitor)
        self.graph   = GraphAgent(router=self.router)
        self.flow    = FlowAgent(router=self.router)
        self.context = ContextAgent(router=self.router)
        self.cyber   = CyberAgent(router=self.router, redis_state=self.redis)
        self.exec    = ExecAgent(redis_state=self.redis, db=self.db,
                                 tg=self.tg, profit_bridge=self.profit)
        self.cool_down = CoolDown(self.redis)

    async def iniciar(self):
        modo   = "🟡 PAPER (Gemma 4)" if PAPER_MODE else "🔴 REAL (Claude)"
        budget = float(os.getenv("DAILY_API_BUDGET_USD", "0.10"))
        m      = self.router.status()["modelos"]
        self.tg.alertar(
            f"✅ Cyber Trade v5.2 | {datetime.now().strftime('%d/%m/%Y %H:%M')}\n"
            f"Modo: {modo} | Budget: ${budget:.2f}/dia\n"
            f"GRAPH:{m['graph']} | FLOW:{m['flow']}\n"
            f"CONTEXT:{m['context']} | CYBER:{m['cyber']}\n"
            f"Aguardando: ✅ OPERAR ou ❌ PAUSAR"
        )
        await asyncio.gather(
            self._ciclo_trading(),
            self._ciclo_learn(),
            self._ciclo_telegram(),
        )

    async def _ciclo_trading(self):
        while True:
            hora = datetime.now().time()
            if hora < dtime(9, 15) or hora >= dtime(16, 0):
                await asyncio.sleep(30); continue
            if dtime(12, 0) <= hora < dtime(13, 30):
                await asyncio.sleep(60); continue
            if self.redis.get_sistema_pausado():
                await asyncio.sleep(10); continue
            try:
                await self._candle()
            except RuntimeError as e:
                logger.error(str(e)); self.tg.alertar(f"⛔ {e}")
            except Exception as e:
                logger.exception(str(e))
            await asyncio.sleep(300)

    async def _candle(self):
        agora = datetime.now()
        t0 = asyncio.get_event_loop().time()

        # FASE 1 — Pré-filtro local
        if not self._pre_filtro(): return

        # FASE 2 — Coleta
        dados = await self._coletar(agora)

        # FASE 3 — Paralelas
        resultados = await asyncio.gather(
            self.graph.analisar(dados),
            self.flow.analisar(dados),
            self.context.analisar(dados),
            return_exceptions=True,
        )
        graph_r, flow_r, context_r = resultados
        for nome, res in [("GRAPH",graph_r),("FLOW",flow_r),("CONTEXT",context_r)]:
            if isinstance(res, Exception):
                logger.error(f"{nome} erro: {res}"); return

        # FASE 4 — CYBER decide
        latencia = asyncio.get_event_loop().time() - t0
        preco = float(self.redis.get("preco_atual_wdo") or 0)
        estado = self._estado(agora, latencia, preco)
        decisao = await self.cyber.decidir(
            {"estado_sistema": estado, "graph": graph_r,
             "flow": flow_r, "context": context_r}
        )

        # FASE 5 — Log ciclo
        self.db.registrar_ciclo({
            "timestamp": agora.isoformat(), "decisao": decisao.get("decisao"),
            "score": decisao.get("score_final",0), "motivo": decisao.get("motivo","")[:300],
            "custo_api_usd": self.cost_monitor.total_usd,
            "graph_sinal": graph_r.get("sinal"),
            "flow_forca": flow_r.get("forca_fluxo",0),
            "context_regime": context_r.get("regime_mercado"),
            "sniper_mode": estado.get("sniper_mode",False),
        })

        # FASE 6 — Executar
        if decisao.get("decisao") == "ARMAR":
            await self.exec.armar(decisao)

        self.cool_down.verificar_e_ativar()
        logger.info(
            f"[{agora.strftime('%H:%M')}] score={decisao.get('score_final',0)} "
            f"| {decisao.get('decisao')} | custo=${self.cost_monitor.total_usd:.4f}"
        )

    def _pre_filtro(self) -> bool:
        if float(self.redis.get("atr_atual") or 8) < float(os.getenv("ATR_MINIMO","3.0")):
            return False
        if self.cost_monitor.orcamento_esgotado: return False
        if self.redis.get_resultado_dia_pct() <= -float(os.getenv("STOP_DAY_PCT","2.5")):
            return False
        if self.redis.get_operacoes_hoje() >= int(os.getenv("MAX_OPERACOES_DIA","5")):
            return False
        if self.redis.get_cool_down(): return False
        return True

    async def _coletar(self, agora: datetime) -> dict:
        loop = asyncio.get_event_loop()
        c5m  = await loop.run_in_executor(None, lambda: self.profit.get_candles("WDOFUT",5,20))
        c15m = await loop.run_in_executor(None, lambda: self.profit.get_candles_15m("WDOFUT",10))
        book = await loop.run_in_executor(None, lambda: self.profit.get_book("WDOFUT"))
        tape = await loop.run_in_executor(None, lambda: self.profit.get_tape("WDOFUT",50))
        preco= await loop.run_in_executor(None, self.profit.get_preco_atual)
        self.redis.set_preco_atual(preco)
        ind  = calcular_todos(c5m, c15m)
        self.redis.set_atr_atual(ind.get("atr14_5m", 8.0))
        tm   = self.tape.processar(novos_prints=tape, book_atual=book)
        self.redis.set_tape_metricas(tm)
        return {
            "symbol": "WDOFUT", "timestamp": agora.isoformat(),
            "regime_mercado": "TRENDING_NORMAL",
            "candles_5min": c5m, "candles_15min": c15m,
            "indicadores": ind,
            "estrutura": {
                "maxima_dia": max((c["high"] for c in c5m), default=0),
                "minima_dia":  min((c["low"]  for c in c5m), default=0),
                "suportes": [], "resistencias": [], "range_dia_pct_usado": 0.5,
            },
            "candle_atual": c5m[-1] if c5m else {},
            "book_atual": book, "book_historico_3s": [],
            "tape_candle_completo": tape, "tape_ultimos_10s": tape[-10:],
            "tape_ultimos_3s": tape[-3:], "tape_metricas": tm,
            "delta": {"candle_atual": tm.get("delta_candle",0),
                      "acumulado_dia": 0, "candle_anterior": 0, "sequencia_positiva": 0},
            "sessao_americana": agora.hour >= 10,
            "minutos_desde_ny_open": max(0,(agora.hour*60+agora.minute)-(10*60+30)),
        }

    def _estado(self, agora, latencia, preco) -> dict:
        capital = self.redis.get_capital() or float(os.getenv("CAPITAL_INICIAL","50000"))
        return {
            "capital_atual": capital,
            "operacoes_hoje": self.redis.get_operacoes_hoje(),
            "losses_consecutivos": self.redis.get_losses_consecutivos(),
            "resultado_dia_percentual": self.redis.get_resultado_dia_pct(),
            "em_cool_down": self.redis.get_cool_down(),
            "equity_filter_10d": self.redis.get_equity_filter(),
            "modo": "PAPER" if PAPER_MODE else "REAL",
            "latencia_ciclo_segundos": round(latencia,2),
            "deslocamento_preco_desde_analise": 0.0,
            "sniper_mode": self.redis.get_sniper_mode(),
            "score_minimo_ativo": 80 if self.redis.get_sniper_mode() else 65,
            "custo_api_hoje_usd": self.cost_monitor.total_usd,
            "orcamento_restante_usd": self.cost_monitor.restante_usd,
        }

    async def _ciclo_learn(self):
        from learn.learn_agent import LearnAgent
        learn = LearnAgent(router=self.router, db=self.db, tg=self.tg)
        while True:
            agora = datetime.now()
            if agora.hour == 12 and agora.minute == 5:
                await learn.ciclo_almoco()
                await asyncio.sleep(90*60)
            await asyncio.sleep(30)

    async def _ciclo_telegram(self):
        from learn.learn_agent import LearnAgent
        learn = LearnAgent(router=self.router, db=self.db, tg=self.tg)
        while True:
            await asyncio.sleep(5)
            try:
                for msg in self.tg.obter_mensagens():
                    self.redis.rpush("telegram_inbox", msg)
                    mu = msg.upper()
                    if mu.startswith("LEARN,"):
                        await learn.comando_manual(msg)
                    elif any(mu.startswith(x) for x in ("APROVO","REJEITO","DADOS")):
                        await learn.tg_handler.processar_resposta(msg)
            except Exception as e:
                logger.error(f"Telegram polling: {e}")


if __name__ == "__main__":
    ct = CyberTrade()
    asyncio.run(ct.iniciar())

```

---
## `guard.py`

```python
"""
CYBER TRADE v5.2 — GUARD
==========================
Watchdog do sistema. Processo separado — iniciar ANTES do main.py.

Responsabilidades:
  1. Health check a cada 60s (ProfitDLL, Redis, APIs, Telegram)
  2. Reconexão automática ProfitDLL (até 3 tentativas)
  3. Alerta ao reiniciar com posição aberta
  4. Relatório diário às 16:45 BRT
  5. Monitoramento de custos de API
  6. Toggle Sniper Mode via Telegram
  7. Alertas em tempo real (losses, stop-day, violinadas, DI1F)

Rodar:
    python guard.py
"""

import asyncio
import json
import logging
import os
import time
from datetime import datetime, time as dtime

import redis as redis_lib
from dotenv import load_dotenv

load_dotenv()
logger = logging.getLogger("guard")
logging.basicConfig(level=os.getenv("LOG_LEVEL", "INFO"),
                    format="%(asctime)s %(name)s %(levelname)s %(message)s")

PAPER_MODE = os.getenv("PAPER_MODE", "true").lower() == "true"


class Guard:

    def __init__(self):
        self.r = redis_lib.Redis(
            host=os.getenv("REDIS_HOST", "localhost"),
            port=int(os.getenv("REDIS_PORT", "6379")),
            password=os.getenv("REDIS_PASSWORD") or None,
            decode_responses=True,
        )
        # Importar Telegram e outros apenas se disponíveis
        try:
            from infrastructure.telegram_bot import TelegramBot
            self.tg = TelegramBot()
        except Exception as e:
            logger.warning(f"Telegram não disponível: {e}")
            self.tg = None

        self._sniper_mode = False
        self._custo_alerta_enviado = False

    # ─────────────────────────────────────────────────────────────────────
    # ENTRY POINT
    # ─────────────────────────────────────────────────────────────────────

    async def iniciar(self):
        modo = "🟡 PAPER" if PAPER_MODE else "🔴 PRODUÇÃO"
        self._alertar(f"🛡️ GUARD v5.2 iniciado | {modo}")

        # Verificar posições abertas do dia anterior
        await self._checar_posicoes_abertas()

        # Inicializar Sniper Mode no Redis (desligado por padrão)
        if not self.r.exists("sniper_mode"):
            self.r.set("sniper_mode", "false")

        # Loops concorrentes
        await asyncio.gather(
            self._loop_health_check(),
            self._loop_monitoramento_custo(),
            self._loop_telegram_handler(),
            self._loop_relatorio_diario(),
        )

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 1 — HEALTH CHECK (60s)
    # ─────────────────────────────────────────────────────────────────────

    async def _loop_health_check(self):
        while True:
            await asyncio.sleep(60)
            await self._health_check()

    async def _health_check(self):
        falhas = []

        # Redis
        try:
            self.r.ping()
        except Exception as e:
            falhas.append(f"Redis offline: {e}")

        # API Google (Gemma 4) — teste simples de conectividade
        try:
            import google.generativeai as genai
            genai.configure(api_key=os.getenv("GOOGLE_AI_API_KEY", ""))
            # Só verifica se a chave está configurada
            if not os.getenv("GOOGLE_AI_API_KEY"):
                falhas.append("GOOGLE_AI_API_KEY não configurada")
        except Exception as e:
            falhas.append(f"Google AI indisponível: {e}")

        # API Anthropic (apenas em produção)
        if not PAPER_MODE:
            try:
                import anthropic
                client = anthropic.Anthropic()
                # Não fazemos chamada real — só verifica a chave
                if not os.getenv("ANTHROPIC_API_KEY"):
                    falhas.append("ANTHROPIC_API_KEY não configurada")
            except Exception as e:
                falhas.append(f"Anthropic indisponível: {e}")

        # Alertas de custo
        await self._checar_custo()

        # Alertas de operação
        await self._checar_metricas_operacao()

        if len(falhas) >= 2:
            self._alertar(
                f"🚨 GUARD: {len(falhas)} FALHAS SIMULTÂNEAS\n" +
                "\n".join(f"  • {f}" for f in falhas) +
                "\n⛔ Ciclos pausados até resolução manual."
            )
            self.r.set("sistema_pausado", "true")
        elif falhas:
            for f in falhas:
                self._alertar(f"⚠️ GUARD: {f}")

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 2 — MONITORAMENTO DE CUSTO (1min)
    # ─────────────────────────────────────────────────────────────────────

    async def _loop_monitoramento_custo(self):
        while True:
            await asyncio.sleep(60)
            await self._checar_custo()

    async def _checar_custo(self):
        try:
            cost_path = os.getenv("COST_LOG_PATH", "./logs/cost_today.json")
            with open(cost_path) as f:
                dados = json.load(f)

            total = dados.get("total_usd", 0.0)
            orcamento = dados.get("orcamento_usd",
                                  float(os.getenv("DAILY_API_BUDGET_USD", "2.00")))
            pct = total / orcamento * 100 if orcamento > 0 else 0

            # Salvar no Redis para consulta rápida
            self.r.set("custo_api_hoje", f"{total:.4f}")
            self.r.set("custo_pct", f"{pct:.1f}")

            # Alerta 80%
            if pct >= 80 and not self._custo_alerta_enviado:
                self._custo_alerta_enviado = True
                self._alertar(
                    f"⚠️ COST MONITOR: {pct:.0f}% do orçamento atingido\n"
                    f"   Gasto: ${total:.3f} / ${orcamento:.2f}\n"
                    f"   Throttle ativado em GRAPH/FLOW/CONTEXT"
                )

            # Hard stop 100%
            if pct >= 100:
                self._alertar(
                    f"🛑 COST MONITOR: ORÇAMENTO ESGOTADO!\n"
                    f"   ${total:.3f} / ${orcamento:.2f}\n"
                    f"   Apenas EXEC + GUARD continuam."
                )

        except (FileNotFoundError, json.JSONDecodeError):
            pass  # Arquivo ainda não criado — normal no início do dia
        except Exception as e:
            logger.error(f"Erro ao checar custo: {e}")

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 3 — CHECAR POSIÇÃO ABERTA AO INICIAR
    # ─────────────────────────────────────────────────────────────────────

    async def _checar_posicoes_abertas(self):
        try:
            posicao_str = self.r.get("posicao_aberta")
            if posicao_str:
                posicao = json.loads(posicao_str)
                if posicao.get("status") == "ABERTA":
                    self._alertar(
                        f"⚠️ REINÍCIO COM POSIÇÃO ABERTA!\n"
                        f"   Direção: {posicao.get('direcao')}\n"
                        f"   Contratos: {posicao.get('contratos')}\n"
                        f"   Entrada: {posicao.get('entrada')}\n"
                        f"   Stop: {posicao.get('stop')}\n"
                        f"   Verificar manualmente no Profit Pro!"
                    )
        except Exception as e:
            logger.error(f"Erro ao checar posições abertas: {e}")

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 4 — MÉTRICAS DE OPERAÇÃO
    # ─────────────────────────────────────────────────────────────────────

    async def _checar_metricas_operacao(self):
        try:
            losses = int(self.r.get("losses_consecutivos") or 0)
            res_dia = float(self.r.get("resultado_dia_pct") or 0)
            viol_n  = int(self.r.get("violinada_count") or 0)

            if losses >= 3:
                self._alertar(
                    f"⛔ {losses} losses consecutivos → cool-down ativado"
                )

            if res_dia <= -2.0 and res_dia > -2.5:
                self._alertar(
                    f"⚠️ Resultado {res_dia:.2f}% — próximo do stop-day (-2.5%)"
                )

            if res_dia <= -2.5:
                self._alertar(
                    f"🛑 STOP-DAY atingido: {res_dia:.2f}% → operações encerradas"
                )

            if viol_n >= 2:
                self._alertar(
                    f"🎻 VIOLINADA #{viol_n} detectada hoje\n"
                    f"   Considerar aumentar stop +2pts na próxima entrada"
                )

        except Exception as e:
            logger.error(f"Erro ao checar métricas: {e}")

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 5 — TOGGLE SNIPER MODE VIA TELEGRAM
    # ─────────────────────────────────────────────────────────────────────

    async def _loop_telegram_handler(self):
        """Escuta mensagens do Telegram para comandos de controle."""
        while True:
            await asyncio.sleep(5)
            try:
                msg = self.r.lpop("telegram_inbox")  # main.py empurra mensagens aqui
                if msg:
                    await self._processar_comando(msg)
            except Exception as e:
                logger.error(f"Erro no telegram handler: {e}")

    async def _processar_comando(self, msg: str):
        msg_upper = msg.strip().upper()

        if msg_upper == "SNIPER ON":
            self.r.set("sniper_mode", "true")
            self._sniper_mode = True
            self._alertar(
                "🎯 SNIPER MODE ATIVADO\n"
                "   Score mínimo: 80\n"
                "   Contratos máx: 2\n"
                "   Held vol: 500c\n"
                "   Break-even: +2.5pts"
            )

        elif msg_upper == "SNIPER OFF":
            self.r.set("sniper_mode", "false")
            self._sniper_mode = False
            self._alertar(
                "📊 SNIPER MODE DESATIVADO\n"
                "   Score mínimo: 65\n"
                "   Contratos máx: 3\n"
                "   Held vol: 300c\n"
                "   Break-even: +3.5pts"
            )

        elif msg_upper == "/STATUS":
            sniper = self.r.get("sniper_mode") == "true"
            custo  = self.r.get("custo_api_hoje") or "0.0000"
            pct    = self.r.get("custo_pct") or "0.0"
            pausado = self.r.get("sistema_pausado") == "true"
            modo   = "🟡 PAPER" if PAPER_MODE else "🔴 REAL"

            self._alertar(
                f"📊 STATUS Cyber Trade v5.2\n"
                f"Modo: {modo}\n"
                f"Sniper: {'🎯 ON' if sniper else '📊 OFF'}\n"
                f"Custo hoje: ${custo} ({pct}% do orçamento)\n"
                f"Sistema: {'⛔ PAUSADO' if pausado else '✅ ATIVO'}"
            )

        elif msg_upper == "/CUSTO":
            try:
                cost_path = os.getenv("COST_LOG_PATH", "./logs/cost_today.json")
                with open(cost_path) as f:
                    dados = json.load(f)
                total = dados.get("total_usd", 0)
                orcamento = dados.get("orcamento_usd", 2.0)
                agents = dados.get("agents", {})

                linhas = [
                    f"💰 CUSTO API — {dados.get('date', 'hoje')}\n"
                    f"Total: ${total:.4f} / ${orcamento:.2f} "
                    f"({total/orcamento*100:.0f}%)\n"
                    "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
                ]
                for nome, u in agents.items():
                    linhas.append(
                        f"  {nome.upper():8s}: ${u['custo_usd']:.4f} | "
                        f"{u['calls']} calls | "
                        f"{u['input_tokens']+u['output_tokens']:,} tokens"
                    )
                self._alertar("\n".join(linhas))
            except Exception as e:
                self._alertar(f"Erro ao ler custo: {e}")

        elif msg_upper == "/PAUSAR":
            self.r.set("sistema_pausado", "true")
            self._alertar("⛔ Sistema PAUSADO manualmente via Telegram")

        elif msg_upper == "/OPERAR":
            self.r.delete("sistema_pausado")
            self._alertar("✅ Sistema RETOMADO via Telegram")

    # ─────────────────────────────────────────────────────────────────────
    # RESPONSABILIDADE 6 — RELATÓRIO DIÁRIO (16:45 BRT)
    # ─────────────────────────────────────────────────────────────────────

    async def _loop_relatorio_diario(self):
        while True:
            agora = datetime.now()
            # Aguardar até 16:45
            alvo = agora.replace(hour=16, minute=45, second=0, microsecond=0)
            if agora >= alvo:
                alvo = alvo.replace(day=alvo.day + 1)
            await asyncio.sleep((alvo - agora).total_seconds())
            await self._relatorio_diario()

    async def _relatorio_diario(self):
        try:
            # Métricas operacionais do Redis
            trades    = int(self.r.get("trades_dia") or 0)
            ganhos    = int(self.r.get("ganhos_dia") or 0)
            perdas    = trades - ganhos
            res_dia   = float(self.r.get("resultado_dia_reais") or 0)
            score_med = float(self.r.get("score_medio_dia") or 0)
            viol_n    = int(self.r.get("violinada_count") or 0)
            be_n      = int(self.r.get("breakeven_ativado_n") or 0)
            trail_n   = int(self.r.get("trailing_ativado_n") or 0)

            acerto = ganhos / trades * 100 if trades > 0 else 0

            # Custo API
            custo_hoje = float(self.r.get("custo_api_hoje") or 0)
            orcamento  = float(os.getenv("DAILY_API_BUDGET_USD", "2.00"))

            sniper = self.r.get("sniper_mode") == "true"
            modo   = "🟡 PAPER" if PAPER_MODE else "🔴 REAL"

            self._alertar(
                f"📊 CYBER TRADE v5.2 — {datetime.now().strftime('%d/%m/%Y')}\n"
                f"Modo: {modo} | Sniper: {'🎯 ON' if sniper else '📊 OFF'}\n"
                f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
                f"Trades  : {trades} | ✅ {ganhos} | ❌ {perdas}\n"
                f"Acerto  : {acerto:.1f}% (meta >60%)\n"
                f"Resultado: R$ {res_dia:+.2f}\n"
                f"Score médio: {score_med:.0f}/100\n"
                f"Break-even: {be_n}× | Trailing: {trail_n}×\n"
                f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
                f"🎻 Violinadas: {viol_n}\n"
                f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
                f"💰 Custo API: ${custo_hoje:.4f} / ${orcamento:.2f} "
                f"({custo_hoje/orcamento*100:.0f}%)"
            )

            # Reset contadores diários no Redis
            for key in ["trades_dia", "ganhos_dia", "resultado_dia_reais",
                         "score_medio_dia", "violinada_count",
                         "breakeven_ativado_n", "trailing_ativado_n",
                         "losses_consecutivos", "custo_api_hoje", "custo_pct"]:
                self.r.delete(key)
            self._custo_alerta_enviado = False

        except Exception as e:
            logger.error(f"Erro no relatório diário: {e}")

    # ─────────────────────────────────────────────────────────────────────
    # HELPER
    # ─────────────────────────────────────────────────────────────────────

    def _alertar(self, msg: str):
        logger.info(f"[GUARD] {msg}")
        if self.tg:
            try:
                self.tg.alertar(msg)
            except Exception as e:
                logger.error(f"Erro ao enviar Telegram: {e}")


if __name__ == "__main__":
    guard = Guard()
    asyncio.run(guard.iniciar())

```

---
## `infrastructure/__init__.py`

```python

```

---
## `infrastructure/llm_router.py`

```python
"""
CYBER TRADE v5.2 — LLM ROUTER
================================
Controla qual modelo cada agente usa baseado em PAPER_MODE.

PAPER_MODE=true  → TUDO no Gemma 4 via Google AI Studio (custo ~$0)
PAPER_MODE=false → GRAPH/FLOW/CONTEXT no Gemma 4, CYBER/LEARN no Claude

Uma variável de ambiente. Dois mundos completamente diferentes.
Nenhuma mudança de código na transição.
"""

import os
import json
import time
import asyncio
import logging
from datetime import date
from typing import Literal
from dataclasses import dataclass, field

import anthropic
import google.generativeai as genai
from dotenv import load_dotenv

load_dotenv()
logger = logging.getLogger("llm_router")

# ─────────────────────────────────────────────────────────────
# CONFIGURAÇÃO CENTRAL DE MODELOS
# ─────────────────────────────────────────────────────────────

PAPER_MODE = os.getenv("PAPER_MODE", "true").lower() == "true"

# Modelos disponíveis
GEMMA_31B   = "gemma-4-31b-it"           # Google AI Studio
GEMMA_E4B   = "gemma-4-e4b-it"           # Google AI Studio (edge, menor)
GEMMA_26B   = "gemma-4-26b-a4b-it"       # MoE — mais barato que 31B
CLAUDE_SONNET = "claude-sonnet-4-6"       # Anthropic
CLAUDE_HAIKU  = "claude-haiku-4-5-20251001"  # Anthropic (fallback econômico)

# Custo estimado por 1M tokens (USD) — para tracking
CUSTO_POR_MILHAO = {
    GEMMA_31B:    {"input": 0.13,  "output": 0.38},
    GEMMA_E4B:    {"input": 0.00,  "output": 0.00},   # Free tier
    GEMMA_26B:    {"input": 0.08,  "output": 0.35},
    CLAUDE_SONNET:{"input": 3.00,  "output": 15.00},
    CLAUDE_HAIKU: {"input": 1.00,  "output": 5.00},
}

# ─────────────────────────────────────────────────────────────
# TABELA DE ROTEAMENTO
#
#  PAPER_MODE=true  → Gemma 4 para TODOS (validação com custo zero)
#  PAPER_MODE=false → Claude para agentes críticos (CYBER + LEARN)
# ─────────────────────────────────────────────────────────────

ROUTING_TABLE = {
    #          PAPER_MODE=true       PAPER_MODE=false
    "graph":  (GEMMA_31B,           GEMMA_31B),
    "flow":   (GEMMA_31B,           GEMMA_31B),
    "context":(GEMMA_E4B,           GEMMA_E4B),
    "cyber":  (GEMMA_31B,           CLAUDE_SONNET),   # <-- mudança crítica
    "learn":  (GEMMA_26B,           CLAUDE_SONNET),   # <-- mudança crítica
}

def get_model(agente: str) -> str:
    """Retorna o modelo correto para o agente no modo atual."""
    idx = 0 if PAPER_MODE else 1
    modelo = ROUTING_TABLE.get(agente, (GEMMA_31B, GEMMA_31B))[idx]
    return modelo

def is_gemma(modelo: str) -> bool:
    return modelo.startswith("gemma")

def is_claude(modelo: str) -> bool:
    return modelo.startswith("claude")


# ─────────────────────────────────────────────────────────────
# COST MONITOR (integrado ao router)
# ─────────────────────────────────────────────────────────────

@dataclass
class TokenUsage:
    input_tokens: int = 0
    output_tokens: int = 0
    calls: int = 0
    custo_usd: float = 0.0


class CostMonitor:
    """
    Rastreia tokens e custos por agente.
    Persiste em arquivo JSON para sobreviver a restarts.
    Emite alertas via callback quando orçamento é atingido.
    """

    def __init__(self,
                 orcamento_diario: float = None,
                 alert_pct: float = None,
                 alerta_callback=None):

        self.orcamento = float(os.getenv("DAILY_API_BUDGET_USD", "2.00")
                               if orcamento_diario is None
                               else orcamento_diario)
        self.alert_pct = float(os.getenv("COST_ALERT_THRESHOLD_PCT", "80")
                               if alert_pct is None
                               else alert_pct) / 100.0
        self.alerta_callback = alerta_callback

        self._data: dict[str, TokenUsage] = {}
        self._total_usd: float = 0.0
        self._hoje = date.today()
        self._arquivo = os.getenv("COST_LOG_PATH", "./logs/cost_today.json")
        self._alerta_enviado = False
        self._throttle_ativo = False

        self._carregar()

    # ── persistência ────────────────────────────────────────

    def _carregar(self):
        try:
            with open(self._arquivo, "r") as f:
                raw = json.load(f)
            if raw.get("date") == str(self._hoje):
                for agente, d in raw.get("agents", {}).items():
                    self._data[agente] = TokenUsage(**d)
                self._total_usd = raw.get("total_usd", 0.0)
                logger.info(f"Cost monitor: dados de hoje carregados. Total: ${self._total_usd:.4f}")
        except (FileNotFoundError, json.JSONDecodeError):
            pass

    def _salvar(self):
        os.makedirs(os.path.dirname(self._arquivo) or ".", exist_ok=True)
        with open(self._arquivo, "w") as f:
            json.dump({
                "date": str(self._hoje),
                "total_usd": self._total_usd,
                "orcamento_usd": self.orcamento,
                "agents": {
                    a: {
                        "input_tokens": u.input_tokens,
                        "output_tokens": u.output_tokens,
                        "calls": u.calls,
                        "custo_usd": u.custo_usd,
                    }
                    for a, u in self._data.items()
                }
            }, f, indent=2)

    # ── interface pública ────────────────────────────────────

    def registrar(self, agente: str, modelo: str,
                  input_tokens: int, output_tokens: int):
        """Registra uso após cada chamada de API."""

        # Reset diário
        hoje = date.today()
        if hoje != self._hoje:
            self._hoje = hoje
            self._data = {}
            self._total_usd = 0.0
            self._alerta_enviado = False
            self._throttle_ativo = False

        tabela = CUSTO_POR_MILHAO.get(modelo, {"input": 0.0, "output": 0.0})
        custo = (input_tokens / 1_000_000 * tabela["input"] +
                 output_tokens / 1_000_000 * tabela["output"])

        if agente not in self._data:
            self._data[agente] = TokenUsage()

        u = self._data[agente]
        u.input_tokens  += input_tokens
        u.output_tokens += output_tokens
        u.calls         += 1
        u.custo_usd     += custo
        self._total_usd += custo

        self._salvar()
        self._verificar_alertas(agente, custo)

        return custo

    def _verificar_alertas(self, agente: str, custo_chamada: float):
        pct = self._total_usd / self.orcamento if self.orcamento > 0 else 0

        # Alerta de custo alto por trade individual
        if custo_chamada > 0.50 and self.alerta_callback:
            self.alerta_callback(
                f"🚨 Custo alto: agente {agente.upper()} custou "
                f"${custo_chamada:.3f} nessa chamada. Verificar tokens."
            )

        # Alerta 80%
        if pct >= self.alert_pct and not self._alerta_enviado:
            self._alerta_enviado = True
            self._throttle_ativo = True
            msg = (
                f"⚠️ COST MONITOR: {pct*100:.0f}% do orçamento diário atingido!\n"
                f"   Gasto: ${self._total_usd:.3f} / ${self.orcamento:.2f}\n"
                f"   Throttle ativado: agentes secundários limitados.\n"
                f"   {self.resumo_por_agente()}"
            )
            logger.warning(msg)
            if self.alerta_callback:
                self.alerta_callback(msg)

        # Hard stop 100%
        if pct >= 1.0:
            msg = (
                f"🛑 COST MONITOR: orçamento ESTOURADO!\n"
                f"   ${self._total_usd:.3f} / ${self.orcamento:.2f}\n"
                f"   Agentes GRAPH, FLOW, CONTEXT pausados.\n"
                f"   Apenas EXEC + GUARD continuam."
            )
            logger.error(msg)
            if self.alerta_callback:
                self.alerta_callback(msg)

    @property
    def throttle_ativo(self) -> bool:
        return self._throttle_ativo

    @property
    def orcamento_esgotado(self) -> bool:
        return self._total_usd >= self.orcamento

    @property
    def total_usd(self) -> float:
        return self._total_usd

    @property
    def restante_usd(self) -> float:
        return max(0.0, self.orcamento - self._total_usd)

    def resumo_por_agente(self) -> str:
        linhas = []
        for nome, u in sorted(self._data.items()):
            linhas.append(
                f"  {nome.upper():8s}: ${u.custo_usd:.4f} | "
                f"{u.input_tokens + u.output_tokens:,} tokens | {u.calls} calls"
            )
        return "\n".join(linhas) if linhas else "  (sem dados)"

    def relatorio_telegram(self) -> str:
        pct = self._total_usd / self.orcamento * 100 if self.orcamento > 0 else 0
        modo = "🟡 PAPER (Gemma 4)" if PAPER_MODE else "🔴 REAL (Claude)"
        return (
            f"💰 COST MONITOR — {date.today()}\n"
            f"Modo: {modo}\n"
            f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
            f"Gasto: ${self._total_usd:.4f} / ${self.orcamento:.2f} ({pct:.0f}%)\n"
            f"Restante: ${self.restante_usd:.4f}\n"
            f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
            f"{self.resumo_por_agente()}"
        )


# ─────────────────────────────────────────────────────────────
# CLIENTES DE API
# ─────────────────────────────────────────────────────────────

class GemmaClient:
    """
    Cliente para Gemma 4 via Google AI Studio.
    Retorna resposta no mesmo formato do Claude para compatibilidade.
    """

    def __init__(self):
        api_key = os.getenv("GOOGLE_AI_API_KEY")
        if not api_key:
            raise ValueError("GOOGLE_AI_API_KEY não configurada no .env")
        genai.configure(api_key=api_key)

    async def chamar(self,
                     modelo: str,
                     system_prompt: str,
                     user_content: str,
                     max_tokens: int = 1200,
                     temperature: float = 0.1,
                     json_mode: bool = True) -> dict:
        """
        Chama o Gemma 4 de forma assíncrona.
        Retorna dict com: content (str), input_tokens, output_tokens
        """
        gen_model = genai.GenerativeModel(
            model_name=modelo,
            system_instruction=system_prompt,
            generation_config=genai.GenerationConfig(
                temperature=temperature,
                max_output_tokens=max_tokens,
                response_mime_type="application/json" if json_mode else "text/plain",
            )
        )

        # Gemma 4 não precisa de role alternating manual — usa chat simples
        loop = asyncio.get_event_loop()
        response = await loop.run_in_executor(
            None,
            lambda: gen_model.generate_content(user_content)
        )

        texto = response.text.strip()

        # Contagem de tokens (Google API retorna usage_metadata)
        usage = response.usage_metadata
        input_tokens  = getattr(usage, "prompt_token_count", 0)
        output_tokens = getattr(usage, "candidates_token_count", 0)

        return {
            "content": texto,
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
        }


class ClaudeClient:
    """
    Cliente Claude (Anthropic) com prompt caching nativo.
    """

    def __init__(self):
        api_key = os.getenv("ANTHROPIC_API_KEY")
        if not api_key:
            raise ValueError("ANTHROPIC_API_KEY não configurada no .env")
        self._client = anthropic.AsyncAnthropic(api_key=api_key)

    async def chamar(self,
                     modelo: str,
                     system_prompt: str,
                     user_content: str,
                     max_tokens: int = 1200,
                     temperature: float = 0.1,
                     json_mode: bool = True) -> dict:
        """
        Chama o Claude com prompt caching no system prompt.
        Retorna dict com: content (str), input_tokens, output_tokens
        """
        # System prompt com cache (economiza ~70% nos tokens de input repetidos)
        system_blocks = [
            {
                "type": "text",
                "text": system_prompt,
                "cache_control": {"type": "ephemeral"}
            }
        ]

        response = await self._client.messages.create(
            model=modelo,
            max_tokens=max_tokens,
            temperature=temperature,
            system=system_blocks,
            messages=[{"role": "user", "content": user_content}],
        )

        texto = response.content[0].text.strip()

        usage = response.usage
        input_tokens  = usage.input_tokens
        output_tokens = usage.output_tokens

        return {
            "content": texto,
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
        }


# ─────────────────────────────────────────────────────────────
# ROUTER PRINCIPAL
# ─────────────────────────────────────────────────────────────

class LLMRouter:
    """
    Ponto único de chamada para todos os agentes.

    Uso:
        router = LLMRouter(cost_monitor)
        resultado = await router.chamar("cyber", system_prompt, user_content)
    """

    def __init__(self, cost_monitor: CostMonitor):
        self.cost_monitor = cost_monitor
        self._gemma  = GemmaClient()
        self._claude = ClaudeClient()

        modo = "PAPER — Gemma 4 em todos os agentes" if PAPER_MODE else \
               "PRODUÇÃO — Claude para CYBER/LEARN, Gemma 4 para análise"
        logger.info(f"LLMRouter iniciado | Modo: {modo}")

    async def chamar(self,
                     agente: str,
                     system_prompt: str,
                     user_content: str,
                     max_tokens: int = 1200,
                     temperature: float = 0.1,
                     forcar_modelo: str = None) -> str:
        """
        Roteia a chamada para o modelo correto.
        Retorna a string de resposta (JSON ou texto).

        Args:
            agente: "graph" | "flow" | "context" | "cyber" | "learn"
            forcar_modelo: sobrescreve o roteamento (uso interno/debug)
        """

        # Verificar orçamento antes de chamar
        if self.cost_monitor.orcamento_esgotado and agente not in ("exec", "guard"):
            logger.warning(f"Chamada {agente} BLOQUEADA: orçamento esgotado")
            raise RuntimeError(f"COST_MONITOR: orçamento diário esgotado. Agente {agente} bloqueado.")

        # Throttle em agentes secundários (80%+ do orçamento)
        if self.cost_monitor.throttle_ativo and agente in ("context", "graph", "flow"):
            logger.warning(f"Throttle ativo: {agente} pulado para economizar orçamento")
            return self._resposta_throttle(agente)

        modelo = forcar_modelo or get_model(agente)

        try:
            inicio = time.monotonic()

            if is_gemma(modelo):
                resultado = await self._gemma.chamar(
                    modelo=modelo,
                    system_prompt=system_prompt,
                    user_content=user_content,
                    max_tokens=max_tokens,
                    temperature=temperature,
                )
            elif is_claude(modelo):
                resultado = await self._claude.chamar(
                    modelo=modelo,
                    system_prompt=system_prompt,
                    user_content=user_content,
                    max_tokens=max_tokens,
                    temperature=temperature,
                )
            else:
                raise ValueError(f"Modelo desconhecido: {modelo}")

            latencia = time.monotonic() - inicio

            # Registrar custo
            custo = self.cost_monitor.registrar(
                agente=agente,
                modelo=modelo,
                input_tokens=resultado["input_tokens"],
                output_tokens=resultado["output_tokens"],
            )

            logger.info(
                f"[{agente.upper():8s}] modelo={modelo} | "
                f"tokens={resultado['input_tokens']}in/{resultado['output_tokens']}out | "
                f"custo=${custo:.5f} | lat={latencia:.2f}s"
            )

            return resultado["content"]

        except Exception as e:
            logger.error(f"Erro na chamada {agente} ({modelo}): {e}")
            raise

    def _resposta_throttle(self, agente: str) -> str:
        """Resposta neutra quando throttle está ativo."""
        respostas = {
            "graph": json.dumps({
                "agente": "GRAPH", "sinal": "NEUTRO", "confianca": 0,
                "alertas": ["THROTTLE: custo diário alto — análise pausada"],
                "resumo": "Agente pausado por controle de custo."
            }),
            "flow": json.dumps({
                "agente": "FLOW", "direcao_fluxo": "NEUTRO", "forca_fluxo": 0,
                "alertas": ["THROTTLE: custo diário alto — análise pausada"],
                "resumo": "Agente pausado por controle de custo."
            }),
            "context": json.dumps({
                "agente": "CONTEXT", "status_macro": "BLOQUEADO",
                "penalidade_score": 100,
                "alertas": ["THROTTLE: custo diário alto — análise pausada"],
                "custo_status": "BLOQUEADO"
            }),
        }
        return respostas.get(agente, json.dumps({"erro": "throttle_ativo"}))

    def status(self) -> dict:
        """Retorna estado atual do router."""
        return {
            "paper_mode": PAPER_MODE,
            "modelos": {a: get_model(a) for a in ROUTING_TABLE},
            "custo_hoje_usd": self.cost_monitor.total_usd,
            "orcamento_usd": self.cost_monitor.orcamento,
            "restante_usd": self.cost_monitor.restante_usd,
            "throttle_ativo": self.cost_monitor.throttle_ativo,
            "orcamento_esgotado": self.cost_monitor.orcamento_esgotado,
        }

```

---
## `infrastructure/redis_state.py`

```python
"""CYBER TRADE v5.2 — REDIS STATE — Estado persistente em tempo real."""
import json, logging, os
import redis

logger = logging.getLogger("redis_state")

class RedisState:
    def __init__(self):
        self._r = redis.Redis(
            host=os.getenv("REDIS_HOST", "localhost"),
            port=int(os.getenv("REDIS_PORT", "6379")),
            password=os.getenv("REDIS_PASSWORD") or None,
            decode_responses=True,
        )

    # ── Wrappers genéricos ──────────────────────────────────────────────
    def get(self, key: str): return self._r.get(key)
    def set(self, key: str, value): return self._r.set(key, str(value))
    def delete(self, key: str): return self._r.delete(key)
    def exists(self, key: str) -> bool: return bool(self._r.exists(key))
    def incr(self, key: str): return self._r.incr(key)
    def lpop(self, key: str): return self._r.lpop(key)
    def rpush(self, key: str, value): return self._r.rpush(key, value)
    def ping(self): return self._r.ping()

    # ── Estado do sistema ───────────────────────────────────────────────
    def get_capital(self) -> float | None:
        v = self._r.get("capital_atual"); return float(v) if v else None
    def set_capital(self, v: float): self._r.set("capital_atual", str(v))

    def get_operacoes_hoje(self) -> int:
        return int(self._r.get("trades_dia") or 0)

    def get_losses_consecutivos(self) -> int:
        return int(self._r.get("losses_consecutivos") or 0)

    def get_resultado_dia_pct(self) -> float:
        capital = self.get_capital() or float(os.getenv("CAPITAL_INICIAL", "50000"))
        reais   = float(self._r.get("resultado_dia_reais") or 0)
        return reais / capital * 100

    def get_cool_down(self) -> bool:
        return self._r.get("cool_down_ativo") == "true"

    def set_cool_down(self, ativo: bool):
        if ativo: self._r.set("cool_down_ativo", "true")
        else:     self._r.delete("cool_down_ativo")

    def get_equity_filter(self) -> float:
        return float(self._r.get("equity_filter_10d") or 1.0)

    def set_equity_filter(self, v: float): self._r.set("equity_filter_10d", str(v))

    def get_sniper_mode(self) -> bool:
        return self._r.get("sniper_mode") == "true"

    def set_sniper_mode(self, ativo: bool):
        self._r.set("sniper_mode", "true" if ativo else "false")

    def get_posicao_aberta(self) -> dict | None:
        v = self._r.get("posicao_aberta")
        return json.loads(v) if v else None

    def set_posicao_aberta(self, posicao: dict):
        self._r.set("posicao_aberta", json.dumps(posicao))

    def get_sistema_pausado(self) -> bool:
        return self._r.get("sistema_pausado") == "true"

    # ── Tape metrics (atualizado pelo bridge) ───────────────────────────
    def set_tape_metricas(self, metricas: dict):
        self._r.set("tape_metricas", json.dumps(metricas))

    def get_tape_metricas(self) -> dict:
        v = self._r.get("tape_metricas")
        return json.loads(v) if v else {}

    def set_preco_atual(self, preco: float):
        self._r.set("preco_atual_wdo", str(preco))

    def set_atr_atual(self, atr: float):
        self._r.set("atr_atual", str(atr))

```

---
## `infrastructure/database.py`

```python
"""CYBER TRADE v5.2 — DATABASE — SQLite audit trail permanente."""
import logging, os, sqlite3
from datetime import datetime

logger = logging.getLogger("database")
DB_PATH = os.getenv("DB_PATH", "./cyber_trade.db")

class Database:
    def __init__(self):
        self._path = DB_PATH
        self._criar_tabelas()

    def _conn(self):
        return sqlite3.connect(self._path)

    def _criar_tabelas(self):
        with self._conn() as c:
            c.execute("""CREATE TABLE IF NOT EXISTS trades (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                data TEXT, direcao TEXT, contratos INTEGER,
                entrada REAL, saida REAL,
                resultado_pts REAL, resultado_reais REAL,
                motivo_saida TEXT, stop_final REAL,
                breakeven_ativado INTEGER, trailing_ativado INTEGER,
                score INTEGER, modo TEXT, ordem_id TEXT,
                iceberg_detectado INTEGER DEFAULT 0,
                held_confirmado INTEGER DEFAULT 0,
                cvd_1min INTEGER DEFAULT 0,
                violinada INTEGER DEFAULT 0
            )""")
            c.execute("""CREATE TABLE IF NOT EXISTS ciclos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp TEXT, decisao TEXT, score INTEGER,
                motivo TEXT, custo_api_usd REAL,
                graph_sinal TEXT, flow_forca INTEGER,
                context_regime TEXT, sniper_mode INTEGER
            )""")
            c.execute("""CREATE TABLE IF NOT EXISTS custo_api (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                data TEXT, agente TEXT, modelo TEXT,
                input_tokens INTEGER, output_tokens INTEGER,
                custo_usd REAL
            )""")

    def registrar_trade(self, t: dict):
        with self._conn() as c:
            c.execute("""INSERT INTO trades
                (data,direcao,contratos,entrada,saida,resultado_pts,
                 resultado_reais,motivo_saida,stop_final,
                 breakeven_ativado,trailing_ativado,score,modo,ordem_id)
                VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?)""",
                (t.get("data", datetime.now().isoformat()),
                 t["direcao"], t["contratos"], t["entrada"], t["saida"],
                 t["resultado_pts"], t["resultado_reais"], t["motivo_saida"],
                 t.get("stop_final"), int(t.get("breakeven_ativado", 0)),
                 int(t.get("trailing_ativado", 0)), t.get("score", 0),
                 t.get("modo", "PAPER"), t.get("ordem_id", "")))

    def registrar_ciclo(self, c_data: dict):
        with self._conn() as c:
            c.execute("""INSERT INTO ciclos
                (timestamp,decisao,score,motivo,custo_api_usd,
                 graph_sinal,flow_forca,context_regime,sniper_mode)
                VALUES (?,?,?,?,?,?,?,?,?)""",
                (c_data.get("timestamp", datetime.now().isoformat()),
                 c_data.get("decisao"), c_data.get("score", 0),
                 c_data.get("motivo","")[:500], c_data.get("custo_api_usd", 0),
                 c_data.get("graph_sinal"), c_data.get("flow_forca", 0),
                 c_data.get("context_regime"), int(c_data.get("sniper_mode", 0))))

    def trades_todos(self) -> list[dict]:
        with self._conn() as c:
            c.row_factory = sqlite3.Row
            rows = c.execute("SELECT * FROM trades ORDER BY id").fetchall()
            return [dict(r) for r in rows]

    def trades_recentes(self, n: int = 50) -> list[dict]:
        with self._conn() as c:
            c.row_factory = sqlite3.Row
            rows = c.execute(
                "SELECT * FROM trades ORDER BY id DESC LIMIT ?", (n,)
            ).fetchall()
            return [dict(r) for r in rows]

    def metricas_dia(self) -> dict:
        with self._conn() as c:
            hoje = datetime.now().strftime("%Y-%m-%d")
            rows = c.execute(
                "SELECT * FROM trades WHERE data LIKE ?", (f"{hoje}%",)
            ).fetchall()
        if not rows:
            return {"trades":0,"ganhos":0,"perdas":0,"resultado_reais":0,"acerto":0}
        ganhos = sum(1 for r in rows if r[6] > 0)
        return {"trades": len(rows), "ganhos": ganhos,
                "perdas": len(rows)-ganhos,
                "resultado_reais": sum(r[6] for r in rows),
                "acerto": ganhos/len(rows)*100}

```

---
## `infrastructure/telegram_bot.py`

```python
"""CYBER TRADE v5.2 — TELEGRAM BOT — Alertas e comandos bidirecionais."""
import logging, os, requests

logger = logging.getLogger("telegram_bot")

class TelegramBot:
    def __init__(self):
        self._token   = os.getenv("TELEGRAM_BOT_TOKEN", "")
        self._chat_id = os.getenv("TELEGRAM_CHAT_ID", "")
        self._base    = f"https://api.telegram.org/bot{self._token}"
        self._last_update_id = 0

    def alertar(self, msg: str) -> bool:
        if not self._token or not self._chat_id:
            logger.info(f"[TELEGRAM-MOCK] {msg}")
            return True
        try:
            r = requests.post(f"{self._base}/sendMessage",
                              json={"chat_id": self._chat_id, "text": msg},
                              timeout=5)
            return r.status_code == 200
        except Exception as e:
            logger.error(f"Telegram erro: {e}")
            return False

    def obter_mensagens(self) -> list[str]:
        """Polling de novas mensagens (para handler do GUARD)."""
        if not self._token:
            return []
        try:
            r = requests.get(f"{self._base}/getUpdates",
                             params={"offset": self._last_update_id + 1, "timeout": 1},
                             timeout=5)
            if r.status_code != 200:
                return []
            updates = r.json().get("result", [])
            msgs = []
            for u in updates:
                self._last_update_id = u["update_id"]
                texto = u.get("message", {}).get("text", "")
                if texto:
                    msgs.append(texto)
            return msgs
        except Exception as e:
            logger.error(f"Telegram getUpdates erro: {e}")
            return []

```

---
## `infrastructure/profit_bridge.py`

```python
"""
CYBER TRADE v5.2 — PROFIT BRIDGE
===================================
Interface com o ProfitDLL da Nelogica (Profit Pro).
Em PAPER_MODE=true: simula todos os dados sem conexão real.
Em PAPER_MODE=false: conecta via DLL (Windows/ctypes).

Para integração real com ProfitDLL, consulte a documentação
da Nelogica e substitua os métodos _real_* pela chamada ctypes.
"""
import logging, os, random, time
from datetime import datetime

logger = logging.getLogger("profit_bridge")
PAPER_MODE = os.getenv("PAPER_MODE", "true").lower() == "true"


class ProfitBridge:

    def __init__(self):
        self._conectado = False
        self._dll       = None  # handle da DLL em modo real

        if PAPER_MODE:
            self._conectado = True
            logger.info("ProfitBridge: modo PAPER — dados simulados")
        else:
            self._conectar_dll()

    # ── Conectividade ────────────────────────────────────────────────────
    def is_connected(self) -> bool:
        return self._conectado

    def reconnect(self):
        if PAPER_MODE:
            self._conectado = True
            return True
        return self._conectar_dll()

    def _conectar_dll(self) -> bool:
        """Implementar conexão real com ProfitDLL aqui."""
        try:
            # import ctypes
            # self._dll = ctypes.windll.LoadLibrary("C:\\Profit\\DLLProfitXI.dll")
            # self._dll.DLLInitialize(...)
            self._conectado = True
            logger.info("ProfitDLL conectada")
            return True
        except Exception as e:
            logger.error(f"ProfitDLL falhou: {e}")
            self._conectado = False
            return False

    # ── Dados de mercado ─────────────────────────────────────────────────
    def get_candles(self, symbol: str = "WDOFUT",
                    timeframe: int = 5, n: int = 20) -> list[dict]:
        if PAPER_MODE:
            return self._simular_candles(n, timeframe)
        # Implementar: self._dll.GetHistoricalData(...)
        return []

    def get_candles_15m(self, symbol: str = "WDOFUT", n: int = 10) -> list[dict]:
        return self.get_candles(symbol, 15, n)

    def get_book(self, symbol: str = "WDOFUT") -> dict:
        if PAPER_MODE:
            return self._simular_book()
        # Implementar: self._dll.GetBook(...)
        return {"bids": [], "asks": []}

    def get_tape(self, symbol: str = "WDOFUT",
                 ultimos_n: int = 50) -> list[dict]:
        if PAPER_MODE:
            return self._simular_tape(ultimos_n)
        # Implementar: self._dll.GetTimeSales(...)
        return []

    def get_preco_atual(self, symbol: str = "WDOFUT") -> float:
        if PAPER_MODE:
            base = float(os.getenv("PRECO_BASE_SIMULADO", "5860.0"))
            return round(base + random.uniform(-5, 5), 1)
        # Implementar: self._dll.GetLastTrade(...)
        return 0.0

    def melhor_ask(self) -> float:
        book = self.get_book()
        asks = book.get("asks", [])
        return asks[0]["preco"] if asks else 0.0

    def melhor_bid(self) -> float:
        book = self.get_book()
        bids = book.get("bids", [])
        return bids[0]["preco"] if bids else 0.0

    # ── Ordens ───────────────────────────────────────────────────────────
    def enviar_ordem_mercado(self, direcao: str,
                             contratos: int) -> str:
        """
        Envia ordem a mercado.
        PAPER_MODE: simula apenas.
        REAL: chamar DLL com timeout de 30s.
        """
        if PAPER_MODE:
            raise RuntimeError("enviar_ordem_mercado chamada em PAPER_MODE — bug!")
        # Implementar:
        # ordem_id = self._dll.SendOrder(direcao, contratos, "WDOFUT")
        # Timeout 30s para confirmação
        raise NotImplementedError("Implementar integração real com ProfitDLL")

    # ── Simuladores (PAPER_MODE) ─────────────────────────────────────────
    def _simular_candles(self, n: int, tf: int) -> list[dict]:
        base = float(os.getenv("PRECO_BASE_SIMULADO", "5860.0"))
        candles = []
        now = int(time.time())
        for i in range(n, 0, -1):
            o = round(base + random.uniform(-15, 15), 1)
            h = round(o + random.uniform(0, 12), 1)
            l = round(o - random.uniform(0, 12), 1)
            c = round(random.uniform(l, h), 1)
            candles.append({
                "time": datetime.fromtimestamp(now - i * tf * 60).strftime("%H:%M"),
                "open": o, "high": h, "low": l, "close": c,
                "volume": random.randint(400, 1800)
            })
        return candles

    def _simular_book(self) -> dict:
        base = float(os.getenv("PRECO_BASE_SIMULADO", "5860.0"))
        bids = [{"preco": round(base - i*0.5, 1),
                 "volume": random.randint(20, 150)} for i in range(10)]
        asks = [{"preco": round(base + i*0.5, 1),
                 "volume": random.randint(20, 150)} for i in range(10)]
        return {"bids": bids, "asks": asks}

    def _simular_tape(self, n: int) -> list[dict]:
        base = float(os.getenv("PRECO_BASE_SIMULADO", "5860.0"))
        agora_ms = int(time.time() * 1000)
        return [{"ms": agora_ms - i*200,
                 "preco": round(base + random.uniform(-3, 3), 1),
                 "volume": random.randint(1, 80),
                 "agressor": random.choice(["COMPRA","VENDA"])}
                for i in range(n)]

```

---
## `infrastructure/sheets_logger.py`

```python
"""CYBER TRADE v5.2 — SHEETS LOGGER — Log opcional no Google Sheets."""
import logging, os
logger = logging.getLogger("sheets_logger")

class SheetsLogger:
    def __init__(self):
        self._ativo = False
        try:
            import gspread
            from google.oauth2.service_account import Credentials
            creds_path = os.getenv("GOOGLE_SHEETS_CREDENTIALS", "./credentials.json")
            sheet_id   = os.getenv("GOOGLE_SHEETS_ID", "")
            if not os.path.exists(creds_path) or not sheet_id:
                logger.info("Sheets: credentials ou ID ausentes — desativado")
                return
            scopes = ["https://www.googleapis.com/auth/spreadsheets"]
            creds  = Credentials.from_service_account_file(creds_path, scopes=scopes)
            gc     = gspread.authorize(creds)
            self._sh    = gc.open_by_key(sheet_id)
            self._ativo = True
            logger.info("SheetsLogger: conectado")
        except Exception as e:
            logger.warning(f"Sheets indisponível: {e}")

    def registrar_trade(self, trade: dict):
        if not self._ativo: return
        try:
            ws = self._sh.worksheet("Trades")
            ws.append_row([
                trade.get("data"), trade.get("direcao"),
                trade.get("contratos"), trade.get("entrada"),
                trade.get("saida"), trade.get("resultado_pts"),
                trade.get("resultado_reais"), trade.get("motivo_saida"),
                trade.get("score"), trade.get("modo"),
            ])
        except Exception as e:
            logger.error(f"Sheets append erro: {e}")

```

---
## `agents/__init__.py`

```python
# agents package

```

---
## `agents/base_agent.py`

```python
"""
CYBER TRADE v5.2 — BASE AGENT
================================
Classe base que todos os agentes herdam.
Integra LLMRouter + CostMonitor de forma transparente.

Os agentes (graph_agent.py, flow_agent.py, etc.) só precisam:
1. Herdar de BaseAgent
2. Chamar self.invocar(user_content) no lugar direto do cliente API

Nenhuma mudança de lógica nos agentes existentes.
"""

import json
import logging
import os
from pathlib import Path

logger = logging.getLogger(__name__)


class BaseAgent:
    """
    Classe base para todos os agentes do Cyber Trade.

    Parâmetros:
        nome:         "graph" | "flow" | "context" | "cyber" | "learn"
        skill_path:   caminho para o arquivo .md com o system prompt
        router:       instância de LLMRouter (injetada pelo main)
        max_tokens:   limite de tokens de output
        temperature:  temperatura do modelo
    """

    def __init__(self,
                 nome: str,
                 skill_path: str,
                 router,                 # LLMRouter
                 max_tokens: int = 1200,
                 temperature: float = 0.1):
        self.nome = nome
        self.router = router
        self.max_tokens = max_tokens
        self.temperature = temperature
        self._system_prompt = self._carregar_skill(skill_path)

    def _carregar_skill(self, caminho: str) -> str:
        """Carrega o system prompt do arquivo .md do agente."""
        p = Path(caminho)
        if not p.exists():
            raise FileNotFoundError(
                f"Skill não encontrada: {caminho}\n"
                f"Copie o conteúdo da Seção correspondente do documento v5.2."
            )
        return p.read_text(encoding="utf-8")

    async def invocar(self, user_content: str) -> dict:
        """
        Invoca o LLM (Gemma 4 ou Claude, conforme PAPER_MODE).
        Faz parse do JSON de retorno.
        Retorna dict validado.

        Lança:
            RuntimeError se orçamento esgotado
            json.JSONDecodeError se resposta não for JSON válido
        """
        texto_bruto = await self.router.chamar(
            agente=self.nome,
            system_prompt=self._system_prompt,
            user_content=user_content,
            max_tokens=self.max_tokens,
            temperature=self.temperature,
        )

        # Parse JSON — limpa possíveis blocos de código do modelo
        texto = texto_bruto.strip()
        if texto.startswith("```"):
            linhas = texto.split("\n")
            # Remove primeira e última linha (``` json e ```)
            texto = "\n".join(linhas[1:-1]) if len(linhas) > 2 else texto

        try:
            resultado = json.loads(texto)
        except json.JSONDecodeError as e:
            logger.error(
                f"[{self.nome.upper()}] JSON inválido recebido:\n{texto_bruto[:500]}"
            )
            raise json.JSONDecodeError(
                f"Agente {self.nome}: resposta não é JSON válido", texto, e.pos
            ) from e

        # Validação mínima: agente correto
        agente_retornado = resultado.get("agente", "").upper()
        esperado = self.nome.upper()
        if agente_retornado and agente_retornado != esperado:
            logger.warning(
                f"Campo 'agente' inesperado: esperado={esperado}, "
                f"recebido={agente_retornado}. Continuando."
            )

        return resultado

    def status_custo(self) -> str:
        """Retorna status de custo formatado para logs."""
        s = self.router.status()
        return (
            f"  Modo: {'PAPER' if s['paper_mode'] else 'REAL'} | "
            f"  Custo hoje: ${s['custo_hoje_usd']:.4f} | "
            f"  Restante: ${s['restante_usd']:.4f}"
        )

```

---
## `agents/graph_agent.py`

```python
"""
CYBER TRADE v5.2 — GRAPH AGENT
================================
Adaptado para herdar BaseAgent e usar LLMRouter.
O modelo usado (Gemma 4 ou Claude) é controlado pelo router.
Este arquivo não muda na transição Paper → Produção.

Baseado no SKILL.md da Seção 5 do documento v5.1/v5.2.
"""

import json
import logging

from agents.base_agent import BaseAgent

logger = logging.getLogger("graph_agent")


class GraphAgent(BaseAgent):

    def __init__(self, router):
        super().__init__(
            nome="graph",
            skill_path="./skills/graph_skill.md",
            router=router,
            max_tokens=1200,
            temperature=0.1,
        )

    async def analisar(self, dados: dict) -> dict:
        """
        Analisa estrutura técnica multi-timeframe do WDO.
        Retorna JSON conforme SKILL.md — campo 'sinal' é o principal.
        """
        # Montar o user content com os dados do candle
        user_content = self._montar_input(dados)

        try:
            resultado = await self.invocar(user_content)
        except Exception as e:
            logger.error(f"GRAPH falhou: {e}")
            # Retornar NEUTRO em caso de falha (segurança)
            return self._resultado_neutro(str(e))

        # Validação mínima obrigatória
        resultado = self._validar(resultado)
        return resultado

    def _montar_input(self, dados: dict) -> str:
        """Formata os dados de mercado para envio ao LLM."""
        return json.dumps(dados, ensure_ascii=False, indent=2)

    def _validar(self, resultado: dict) -> dict:
        """
        Garante que o output do GRAPH respeita as regras absolutas.
        Corrige silenciosamente ou força NEUTRO.
        """
        # Teto de confiança = 80 (regra absoluta do SKILL)
        if resultado.get("confianca", 0) > 80:
            logger.warning(
                f"GRAPH: confiança {resultado['confianca']} > 80 → limitada a 80"
            )
            resultado["confianca"] = 80

        # Sem sinal definido → NEUTRO
        if resultado.get("sinal") not in ("COMPRA", "VENDA", "NEUTRO"):
            resultado["sinal"] = "NEUTRO"
            resultado["confianca"] = 0

        # R:R < 1.5 → forçar NEUTRO
        if resultado.get("rr_alvo1", 0) < 1.5 and resultado.get("sinal") != "NEUTRO":
            logger.warning("GRAPH: R:R < 1.5 → forçando NEUTRO")
            resultado["sinal"] = "NEUTRO"
            resultado["confianca"] = 0

        return resultado

    def _resultado_neutro(self, motivo: str = "") -> dict:
        """Resultado seguro quando o agente falha."""
        return {
            "agente": "GRAPH",
            "sinal": "NEUTRO",
            "confianca": 0,
            "tendencia_master_15m": "INDEFINIDA",
            "alertas": [f"ERRO: {motivo}"],
            "resumo": f"Análise indisponível: {motivo}",
        }

```

---
## `agents/flow_agent.py`

```python
"""
CYBER TRADE v5.2 — FLOW AGENT
Análise de fluxo, tape reading, CVD e padrões institucionais do WDO.
"""
import json, logging
from agents.base_agent import BaseAgent

logger = logging.getLogger("flow_agent")

class FlowAgent(BaseAgent):
    def __init__(self, router):
        super().__init__(nome="flow", skill_path="./skills/flow_skill.md",
                         router=router, max_tokens=1200, temperature=0.1)

    async def analisar(self, dados: dict) -> dict:
        try:
            resultado = await self.invocar(json.dumps(dados, ensure_ascii=False, indent=2))
        except Exception as e:
            logger.error(f"FLOW falhou: {e}")
            return self._neutro(str(e))
        return self._validar(resultado)

    def _validar(self, r: dict) -> dict:
        # forca_fluxo nunca > 100
        if r.get("forca_fluxo", 0) > 100:
            r["forca_fluxo"] = 100
        # direção deve ser válida
        if r.get("direcao_fluxo") not in ("COMPRA", "VENDA", "NEUTRO"):
            r["direcao_fluxo"] = "NEUTRO"
            r["forca_fluxo"] = 0
        return r

    def _neutro(self, motivo: str) -> dict:
        return {"agente": "FLOW", "direcao_fluxo": "NEUTRO", "forca_fluxo": 0,
                "cvd_1min": 0, "cvd_5min": 0, "divergencia_cvd_preco": False,
                "iceberg_detectado": False, "exaustao_tps": False,
                "delta_candle": 0, "delta_acumulado": 0, "sequencia_delta": 0,
                "divergencia_delta_preco": False, "ratio_book": 1.0,
                "spoof_detectado": False, "book_confiavel": True,
                "alertas": [f"ERRO: {motivo}"],
                "resumo": f"Análise indisponível: {motivo}"}

```

---
## `agents/context_agent.py`

```python
"""
CYBER TRADE v5.2 — CONTEXT AGENT
Contexto macro: DXY, DXY relativo, WIN, DI1F, Ptax, regime, sessão.
Usa Gemma 4 E4B (edge) — modelo mais leve, análise estruturada.
"""
import json, logging
from agents.base_agent import BaseAgent

logger = logging.getLogger("context_agent")

class ContextAgent(BaseAgent):
    def __init__(self, router):
        super().__init__(nome="context", skill_path="./skills/context_skill.md",
                         router=router, max_tokens=900, temperature=0.1)

    async def analisar(self, dados: dict) -> dict:
        try:
            resultado = await self.invocar(json.dumps(dados, ensure_ascii=False, indent=2))
        except Exception as e:
            logger.error(f"CONTEXT falhou: {e}")
            return self._bloqueado(str(e))
        return self._validar(resultado)

    def _validar(self, r: dict) -> dict:
        # Garantir campo custo_status
        if "custo_status" not in r:
            r["custo_status"] = "NORMAL"
        # status_macro deve ser válido
        validos = {"LIBERADO", "ALERTA_REACAO", "ALERTA_MODERADO",
                   "ALERTA_FUTURO", "BLOQUEADO", "MORTO"}
        if r.get("status_macro") not in validos:
            r["status_macro"] = "LIBERADO"
        return r

    def _bloqueado(self, motivo: str) -> dict:
        return {"agente": "CONTEXT", "status_macro": "BLOQUEADO",
                "penalidade_score": 100, "regime_mercado": "INDEFINIDO",
                "fator_liquidez_horario": 0.0, "qualidade_sessao": "PROIBIDO",
                "ny_open_status": "INDEFINIDO", "custo_status": "NORMAL",
                "alertas": [f"ERRO: {motivo}"],
                "resumo": f"Análise indisponível: {motivo}"}

```

---
## `agents/cyber_agent.py`

```python
"""
CYBER TRADE v5.2 — CYBER AGENT
================================
Orquestrador central. Recebe GRAPH + FLOW + CONTEXT e decide.
Única autoridade para autorizar trades.

Implementa os 7 passos do SKILL.md:
  1. Filtros de bloqueio imediato (qualquer = CANCELAR)
  2. Alinhamento GRAPH vs FLOW
  3. Coerência de regime
  4. Score composto (GRAPH 35% + FLOW 30% + CONTEXT 20% + TIMING 5%)
  5. Limiares de decisão (ARMAR / AGUARDAR / CANCELAR)
  6. Cálculo de posição com equity filter
  7. Definição de gatilho

SNIPER MODE: ativado/desativado via Telegram → Redis.
  Normal: score ≥ 65, max 3 contratos
  Sniper: score ≥ 80, max 2 contratos, thresholds mais rígidos

Em PAPER_MODE=true  → modelo: Gemma 4 31B
Em PAPER_MODE=false → modelo: Claude Sonnet 4.6
(transparente para este módulo — controlado pelo LLMRouter)
"""

import json
import logging
import os
from datetime import datetime, timedelta, timezone
from typing import Literal

from agents.base_agent import BaseAgent

logger = logging.getLogger("cyber_agent")

# ─── Parâmetros do Sniper Mode (lidos do openclaw.json ou defaults) ───
SNIPER_SCORE_MIN        = int(os.getenv("SNIPER_SCORE_MIN", "80"))
SNIPER_MAX_CONTRATOS    = int(os.getenv("SNIPER_MAX_CONTRATOS", "2"))
SNIPER_SLIPPAGE_MAX     = float(os.getenv("SNIPER_SLIPPAGE_MAX", "2.0"))

NORMAL_SCORE_MIN        = int(os.getenv("SCORE_MIN_NORMAL", "65"))
NORMAL_MAX_CONTRATOS    = int(os.getenv("MAX_CONTRATOS_NORMAL", "3"))
NORMAL_SLIPPAGE_MAX     = float(os.getenv("SLIPPAGE_MAX_NORMAL", "3.0"))

RISCO_POR_TRADE_PCT     = float(os.getenv("RISCO_POR_TRADE_PCT", "1.0"))
STOP_DAY_PCT            = float(os.getenv("STOP_DAY_PCT", "2.5"))
MAX_OPERACOES_DIA       = int(os.getenv("MAX_OPERACOES_DIA", "5"))
RR_MINIMO               = float(os.getenv("RR_MINIMO", "1.5"))
LATENCIA_MAX_S          = float(os.getenv("LATENCIA_MAX_S", "5.0"))
DESLOCAMENTO_MAX_PTS    = float(os.getenv("DESLOCAMENTO_MAX_PTS", "1.5"))


class CyberAgent(BaseAgent):

    def __init__(self, router, redis_state=None):
        super().__init__(
            nome="cyber",
            skill_path="./skills/cyber_skill.md",
            router=router,
            max_tokens=1500,
            temperature=0.1,
        )
        self.redis = redis_state  # opcional — para ler sniper_mode em tempo real

    # ─────────────────────────────────────────────────────────────────────
    # INTERFACE PÚBLICA
    # ─────────────────────────────────────────────────────────────────────

    async def decidir(self, cyber_input: dict) -> dict:
        """
        Ponto de entrada principal.

        Args:
            cyber_input: {
                "estado_sistema": {...},
                "graph": {output do GRAPH},
                "flow":  {output do FLOW},
                "context": {output do CONTEXT},
            }

        Returns:
            JSON de decisão com campos:
            decisao: "ARMAR" | "AGUARDAR" | "CANCELAR"
            score_final: int
            motivo: str
            (+ campos completos conforme SKILL.md)
        """

        sniper_mode = self._ler_sniper_mode(cyber_input["estado_sistema"])
        score_min   = SNIPER_SCORE_MIN if sniper_mode else NORMAL_SCORE_MIN

        # ── PRÉ-VALIDAÇÃO DETERMINÍSTICA ────────────────────────────────
        # Antes de gastar tokens de API, checar filtros que podem ser
        # avaliados localmente com certeza absoluta.
        bloqueio = self._pre_filtro_deterministico(
            cyber_input["estado_sistema"],
            cyber_input["graph"],
            cyber_input["flow"],
            cyber_input["context"],
            sniper_mode,
        )
        if bloqueio:
            return self._decisao_cancelar(bloqueio, cyber_input, sniper_mode)

        # ── CHAMADA AO LLM ───────────────────────────────────────────────
        # Injeta sniper_mode no contexto para o LLM conhecer os limiares
        cyber_input["estado_sistema"]["sniper_mode"] = sniper_mode
        cyber_input["estado_sistema"]["score_minimo_ativo"] = score_min

        user_content = json.dumps(cyber_input, ensure_ascii=False, indent=2)

        try:
            resultado = await self.invocar(user_content)
        except Exception as e:
            logger.error(f"CYBER LLM falhou: {e}")
            return self._decisao_cancelar(f"Erro no LLM: {e}", cyber_input, sniper_mode)

        # ── PÓS-VALIDAÇÃO DETERMINÍSTICA ────────────────────────────────
        # O LLM pode cometer erros. Validamos tudo que é verificável.
        resultado = self._pos_validar(resultado, cyber_input, sniper_mode)

        return resultado

    # ─────────────────────────────────────────────────────────────────────
    # PRÉ-FILTRO DETERMINÍSTICO (sem custo de API)
    # ─────────────────────────────────────────────────────────────────────

    def _pre_filtro_deterministico(self, estado, graph, flow, context,
                                   sniper_mode: bool) -> str | None:
        """
        Verifica os filtros de bloqueio que podem ser checados localmente.
        Retorna None se tudo ok, ou string com motivo do bloqueio.
        """

        # 1. Stop-day atingido
        res_dia = estado.get("resultado_dia_percentual", 0)
        if res_dia <= -STOP_DAY_PCT:
            return f"Stop-day atingido: {res_dia:.2f}%"

        # 2. Máximo de operações do dia
        if estado.get("operacoes_hoje", 0) >= MAX_OPERACOES_DIA:
            return f"Máximo de {MAX_OPERACOES_DIA} operações atingido"

        # 3. Cool-down ativo
        if estado.get("em_cool_down", False):
            return "Cool-down ativo (3 losses consecutivos)"

        # 4. CONTEXT bloqueado (evento macro iminente)
        if context.get("status_macro") == "BLOQUEADO":
            return "CONTEXT: evento macro BLOQUEADO (<30min)"

        # 5. Sessão proibida
        if context.get("qualidade_sessao") == "PROIBIDO":
            return f"Sessão proibida: {context.get('sessao_atual')}"

        # 6. NY Open (<3min)
        if context.get("ny_open_status") == "BLOQUEADO":
            return "NY Open: primeiros 3min bloqueados"

        # 7. GRAPH neutro ou confiança zero
        if graph.get("sinal") == "NEUTRO" or graph.get("confianca", 0) == 0:
            return "GRAPH: sinal NEUTRO ou confiança zero"

        # 8. GRAPH abaixo do mínimo
        confianca = graph.get("confianca", 0)
        if confianca < 60:
            return f"GRAPH: confiança {confianca} < 60"

        # 9. FLOW fraco
        forca = flow.get("forca_fluxo", 0)
        if forca < 40:
            return f"FLOW: força {forca} < 40"

        # 10. Regime morto
        if context.get("regime_mercado") == "MORTO":
            return "Regime MORTO: ATR < 0.6× média"

        # 11. Tendência indefinida no 15m
        if graph.get("tendencia_master_15m") == "INDEFINIDA":
            return "GRAPH: tendência 15m INDEFINIDA"

        # 12. CVD divergente contra o sinal
        sinal = graph.get("sinal")
        cvd_div = flow.get("divergencia_cvd_preco", False)
        if cvd_div and sinal == "COMPRA":
            return "CVD divergência baixista: não comprar"
        if cvd_div and sinal == "VENDA":
            return "CVD divergência altista: não vender nesta direção"

        # 13. DI1F distorcido
        di1f = context.get("di1f", {})
        if di1f.get("distorcao_detectada", False):
            return "DI1F: distorção ativa contra o sinal"

        # 14. Exaustão TPS
        if flow.get("exaustao_tps", False):
            return "Exaustão TPS: momentum esgotado"

        # 15. Latência híbrida
        lat = estado.get("latencia_ciclo_segundos", 0)
        desl = estado.get("deslocamento_preco_desde_analise", 0)
        if lat > LATENCIA_MAX_S and desl > DESLOCAMENTO_MAX_PTS:
            return f"Latência {lat:.1f}s + deslocamento {desl:.1f}pts: slippage implícito"

        # 16. Sniper Mode: score mínimo 80
        if sniper_mode:
            # Estimativa rápida do score antes de chamar o LLM
            score_est = self._estimar_score(graph, flow, context)
            if score_est < SNIPER_SCORE_MIN:
                return f"Sniper Mode: score estimado {score_est} < {SNIPER_SCORE_MIN}"

        # 17. Orçamento de API esgotado
        if estado.get("custo_api_hoje_usd", 0) >= float(os.getenv("DAILY_API_BUDGET_USD", "2.00")):
            return "Orçamento de API diário esgotado"

        return None  # Tudo ok — prosseguir com chamada ao LLM

    def _estimar_score(self, graph, flow, context) -> int:
        """
        Estimativa rápida do score composto para pré-filtro Sniper.
        Usa a mesma fórmula do SKILL.md CYBER (Passo 4).
        """
        g = graph.get("confianca", 0) * 0.35
        f = flow.get("forca_fluxo", 0) * 0.30
        pen = context.get("penalidade_score", 0)
        bon_corr = context.get("dxy", {}).get("bonus_correlacao", 0)
        pen_di1f = context.get("di1f", {}).get("penalidade_di1f", 0)
        pen_ptax = context.get("ptax", {}).get("penalidade_ptax", 0)
        bon_di1f = context.get("di1f", {}).get("bonus_di1f", 0)
        c = max(0, 100 - pen + bon_corr - pen_di1f - pen_ptax + bon_di1f) * 0.20

        qualidade = context.get("qualidade_sessao", "MODERADA")
        t = (100 if qualidade in ("EXCELENTE", "BOA") else 70) * 0.05

        score = g + f + c + t

        # Ajustes especiais básicos
        if flow.get("tape_iceberg", {}).get("detectado"):
            score += 10
        if flow.get("tape_held_level", {}).get("confirmacao_dupla_ok"):
            score += 7
        if flow.get("divergencia_delta_preco"):
            score -= 10
        if graph.get("volume_relativo", 1.0) < 0.8:
            score -= 10

        return int(min(100, max(0, score)))

    # ─────────────────────────────────────────────────────────────────────
    # PÓS-VALIDAÇÃO DETERMINÍSTICA (após retorno do LLM)
    # ─────────────────────────────────────────────────────────────────────

    def _pos_validar(self, resultado: dict, cyber_input: dict,
                     sniper_mode: bool) -> dict:
        """
        Valida e corrige o output do LLM.
        Garante que nenhuma regra absoluta seja violada.
        """
        estado = cyber_input["estado_sistema"]
        graph  = cyber_input["graph"]
        decisao = resultado.get("decisao", "CANCELAR")
        score   = resultado.get("score_final", 0)

        score_min = SNIPER_SCORE_MIN if sniper_mode else NORMAL_SCORE_MIN
        max_contr = SNIPER_MAX_CONTRATOS if sniper_mode else NORMAL_MAX_CONTRATOS

        motivos_cancelamento = []

        # Regra 1: score abaixo do mínimo → CANCELAR
        if decisao == "ARMAR" and score < score_min:
            motivos_cancelamento.append(
                f"Score {score} < mínimo {score_min}"
                f"{'(Sniper)' if sniper_mode else ''}"
            )

        # Regra 2: R:R inválido
        rr = resultado.get("rr_alvo1", 0)
        if decisao == "ARMAR" and rr < RR_MINIMO:
            motivos_cancelamento.append(f"R:R {rr:.2f} < {RR_MINIMO}")

        # Regra 3: contratos acima do limite
        contratos = resultado.get("contratos", 1)
        if contratos > max_contr:
            logger.warning(
                f"CYBER: contratos {contratos} > máximo {max_contr} → limitado"
            )
            resultado["contratos"] = max_contr

        # Regra 4: risco financeiro > 1%
        capital = estado.get("capital_atual", 50000)
        risco_max = capital * RISCO_POR_TRADE_PCT / 100
        risco_calc = resultado.get("risco_financeiro_reais", 0)
        if risco_calc > risco_max * 1.05:  # 5% de tolerância para arredondamento
            motivos_cancelamento.append(
                f"Risco R${risco_calc:.2f} excede 1% do capital (R${risco_max:.2f})"
            )

        # Regra 5: validar coerência dos preços
        if decisao == "ARMAR":
            direcao  = resultado.get("direcao", "")
            entrada  = resultado.get("entrada_zona", 0)
            stop     = resultado.get("stop", 0)
            alvo1    = resultado.get("alvo1", 0)

            if direcao == "COMPRA":
                if not (stop < entrada < alvo1):
                    motivos_cancelamento.append(
                        f"Incoerência de preços COMPRA: stop={stop} entrada={entrada} alvo1={alvo1}"
                    )
            elif direcao == "VENDA":
                if not (stop > entrada > alvo1):
                    motivos_cancelamento.append(
                        f"Incoerência de preços VENDA: stop={stop} entrada={entrada} alvo1={alvo1}"
                    )

        # Regra 6: resultado_dia <= stop-day
        res_dia = estado.get("resultado_dia_percentual", 0)
        if res_dia <= -STOP_DAY_PCT:
            motivos_cancelamento.append(f"Stop-day: {res_dia:.2f}%")

        # Regra 7: losses consecutivos → forçar 1 contrato
        losses = estado.get("losses_consecutivos", 0)
        if losses >= 2 and decisao == "ARMAR":
            resultado["contratos"] = 1
            logger.info(f"CYBER: {losses} losses → contratos limitados a 1")

        # Regra 8: resultado_dia negativo → 1 contrato
        if res_dia < 0 and decisao == "ARMAR" and resultado.get("contratos", 1) > 1:
            resultado["contratos"] = 1

        # Regra 9: equity filter
        equity_filter = estado.get("equity_filter_10d", 1.0)
        if equity_filter <= 0.5:
            resultado["contratos"] = 1
        elif equity_filter <= 0.75:
            resultado["contratos"] = min(resultado.get("contratos", 1), 2)

        # Regra 10: validade do gatilho — adicionar timestamp se não presente
        if decisao == "ARMAR" and "gatilho" in resultado:
            gatilho = resultado["gatilho"]
            if "validade_expira_em" not in gatilho or not gatilho["validade_expira_em"]:
                segundos = gatilho.get("validade_segundos", 90)
                expira = datetime.now(timezone.utc) + timedelta(seconds=segundos)
                gatilho["validade_expira_em"] = expira.isoformat()
                resultado["gatilho"] = gatilho

        # Aplicar cancelamentos detectados
        if motivos_cancelamento:
            motivo_original = resultado.get("motivo", "")
            resultado["decisao"] = "CANCELAR"
            resultado["motivo"] = (
                f"PÓS-VALIDAÇÃO cancelou: {' | '.join(motivos_cancelamento)}. "
                f"LLM havia dito: {motivo_original[:200]}"
            )
            logger.warning(f"CYBER pós-validação → CANCELAR: {motivos_cancelamento}")

        # Injetar campos de contexto de custo
        resultado["sniper_mode_ativo"] = sniper_mode
        resultado["modo"]              = "PAPER" if os.getenv("PAPER_MODE","true").lower()=="true" else "REAL"
        resultado["custo_api_usd_hoje"] = estado.get("custo_api_hoje_usd", 0.0)
        resultado["orcamento_restante"] = estado.get("orcamento_restante_usd", 0.0)

        return resultado

    # ─────────────────────────────────────────────────────────────────────
    # HELPERS
    # ─────────────────────────────────────────────────────────────────────

    def _ler_sniper_mode(self, estado: dict) -> bool:
        """Lê Sniper Mode do Redis (se disponível) ou do estado."""
        if self.redis:
            try:
                val = self.redis.get("sniper_mode")
                if val is not None:
                    return str(val).lower() == "true"
            except Exception:
                pass
        return estado.get("sniper_mode", False)

    def _decisao_cancelar(self, motivo: str, cyber_input: dict,
                          sniper_mode: bool) -> dict:
        """Retorna JSON de CANCELAR sem chamar o LLM."""
        return {
            "agente": "CYBER",
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "decisao": "CANCELAR",
            "score_final": 0,
            "score_detalhado": {},
            "setup_classificacao": "NENHUM",
            "tipo_setup": None,
            "direcao": None,
            "contratos": 0,
            "entrada_zona": None,
            "stop": None,
            "alvo1": None,
            "alvo2": None,
            "rr_alvo1": 0,
            "gatilho": None,
            "risco_financeiro_reais": 0,
            "risco_percentual": 0,
            "motivo": motivo,
            "alertas_operador": [],
            "sniper_mode_ativo": sniper_mode,
            "modo": "PAPER" if os.getenv("PAPER_MODE","true").lower()=="true" else "REAL",
            "custo_api_usd_hoje": cyber_input.get("estado_sistema", {}).get("custo_api_hoje_usd", 0.0),
            "orcamento_restante": cyber_input.get("estado_sistema", {}).get("orcamento_restante_usd", 0.0),
            "_pre_filtro": True,  # indica que não houve chamada ao LLM
        }

```

---
## `agents/exec_agent.py`

```python
"""
CYBER TRADE v5.2 — EXEC AGENT
================================
Execução determinística — Python puro, ZERO uso de LLM.
Recebe o estado ARMADO do CYBER e executa com precisão.

Fases:
  1. Validação do JSON CYBER
  2. Monitoramento do gatilho (loop 5s)
  3. Slippage dinâmico
  4. Envio de ordem (paper ou real)
  5. Monitoramento da posição (break-even + trailing ATR + saídas)
  6. Registro completo

Regras absolutas:
  NUNCA entrar com latência >5s + deslocamento >1.5pts
  NUNCA trailing antes do break-even ativado
  NUNCA ajuste automático de stop por violinada
  NUNCA posição aberta após 16:00 BRT
  SEMPRE fechar às 16:00 BRT
"""

import asyncio
import json
import logging
import os
import uuid
from datetime import datetime, time as dtime, timezone

logger = logging.getLogger("exec_agent")

PAPER_MODE       = os.getenv("PAPER_MODE", "true").lower() == "true"
BREAKEVEN_PTS    = float(os.getenv("BREAKEVEN_PTS", "3.5"))
TRAILING_ATR_MIN = int(os.getenv("TRAILING_ATR_MIN", "3"))
TRAILING_FLOOR   = float(os.getenv("TRAILING_FLOOR_PTS", "5.0"))
SLIPPAGE_MAX     = float(os.getenv("SLIPPAGE_MAX_PTS", "3.0"))


class ExecAgent:

    def __init__(self, redis_state, db, tg, profit_bridge=None):
        self.redis   = redis_state
        self.db      = db
        self.tg      = tg
        self.profit  = profit_bridge   # None em paper / sem DLL

        # Estado da posição atual
        self._posicao = None
        self._loop_ativo = False

    # ─────────────────────────────────────────────────────────────────────
    # FASE 1+2: ARMAR → aguardar gatilho
    # ─────────────────────────────────────────────────────────────────────

    async def armar(self, cyber_output: dict):
        """Recebe decisão ARMAR do CYBER e inicia monitoramento de gatilho."""
        if not self._validar_json_cyber(cyber_output):
            return

        estado = {
            "decisao":    cyber_output["decisao"],
            "direcao":    cyber_output["direcao"],
            "contratos":  cyber_output["contratos"],
            "entrada":    cyber_output["entrada_zona"],
            "stop":       cyber_output["stop"],
            "alvo1":      cyber_output["alvo1"],
            "alvo2":      cyber_output["alvo2"],
            "rr_alvo1":   cyber_output["rr_alvo1"],
            "gatilho":    cyber_output["gatilho"],
            "risco_reais":cyber_output["risco_financeiro_reais"],
            "score":      cyber_output["score_final"],
            "status":     "ARMADO",
            "armado_em":  datetime.now(timezone.utc).isoformat(),
        }

        # Persistir no Redis
        self.redis.set("posicao_aberta", json.dumps(estado))

        score = cyber_output["score_final"]
        classificacao = cyber_output.get("setup_classificacao", "PADRÃO")
        self.tg.alertar(
            f"🎯 {'PREMIUM' if classificacao == 'PREMIUM' else 'SETUP'} ARMADO "
            f"[Score {score}]\n"
            f"  {estado['direcao']} | {estado['contratos']}x | "
            f"Entrada: {estado['entrada']:.1f}\n"
            f"  Stop: {estado['stop']:.1f} | "
            f"Alvo1: {estado['alvo1']:.1f} | R:R {estado['rr_alvo1']:.2f}\n"
            f"  Gatilho: {estado['gatilho']['tipo']} | "
            f"Validade: {estado['gatilho']['validade_segundos']}s"
        )

        # Iniciar loop de monitoramento de gatilho
        if not self._loop_ativo:
            self._loop_ativo = True
            asyncio.create_task(self._loop_gatilho(estado))

    async def _loop_gatilho(self, estado: dict):
        """Loop a cada 5s monitorando condições de entrada."""
        from datetime import datetime as dt, timezone as tz
        validade_str = estado["gatilho"].get("validade_expira_em")

        try:
            while True:
                agora = dt.now(tz.utc)

                # Checar expiração
                if validade_str:
                    validade = dt.fromisoformat(validade_str)
                    if agora >= validade:
                        logger.info(f"EXEC: gatilho expirado — DESARMAR")
                        self.tg.alertar(f"⏱️ Gatilho expirado: {estado['gatilho']['tipo']}")
                        self._desarmar()
                        return

                # Fechar forçado às 16:00
                if agora.astimezone().time() >= dtime(16, 0):
                    logger.info("EXEC: 16:00 atingido — desarmar sem entrada")
                    self._desarmar()
                    return

                # Verificar gatilho (usa tape_reader via Redis)
                if self._gatilho_ativado(estado):
                    await self._executar_entrada(estado)
                    return

                await asyncio.sleep(5)

        except Exception as e:
            logger.error(f"EXEC loop_gatilho erro: {e}")
            self._desarmar()
        finally:
            self._loop_ativo = False

    def _gatilho_ativado(self, estado: dict) -> bool:
        """Lê métricas do tape_reader (via Redis) e decide se entra."""
        tipo = estado["gatilho"]["tipo"]
        preco = self._preco_atual()
        if preco is None:
            return False

        entrada = estado["entrada"]
        direcao = estado["direcao"]

        try:
            tape = json.loads(self.redis.get("tape_metricas") or "{}")
        except Exception:
            tape = {}

        delta_1min = tape.get("cvd_1min", 0)
        burst      = tape.get("burst_detectado", False)
        held       = tape.get("held_bid_detectado" if direcao == "COMPRA"
                               else "held_offer_detectado", False)
        prints     = tape.get("held_bid_prints_confirmadores"
                              if direcao == "COMPRA"
                              else "held_offer_prints_confirmadores", 0)

        if tipo == "ROMPIMENTO":
            trigger = entrada + 0.5 if direcao == "COMPRA" else entrada - 0.5
            cond_preco = preco >= trigger if direcao == "COMPRA" else preco <= trigger
            return cond_preco and abs(delta_1min) > 50 and burst

        elif tipo == "PULLBACK_ABSORÇÃO":
            distancia = abs(preco - entrada)
            return distancia <= 1.0 and held and prints >= 2

        elif tipo == "CONTINUAÇÃO":
            agressao = tape.get("cvd_1min", 0)
            dist = abs(preco - entrada)
            return abs(agressao) >= 30 and dist <= 1.0

        elif tipo == "SWEEP_MOMENTUM":
            sweep = tape.get("sweep_detectado", False)
            dist  = abs(preco - entrada)
            return sweep and dist <= 1.5

        elif tipo == "ICEBERG_PREMIUM":
            iceberg = tape.get("iceberg_detectado", False)
            dist    = abs(preco - entrada)
            return iceberg and dist <= 1.0

        return False

    # ─────────────────────────────────────────────────────────────────────
    # FASE 3+4: SLIPPAGE E ENVIO DE ORDEM
    # ─────────────────────────────────────────────────────────────────────

    async def _executar_entrada(self, estado: dict):
        preco_market = self._preco_atual()
        if preco_market is None:
            self.tg.alertar("❌ EXEC: preço de mercado indisponível — abortado")
            self._desarmar()
            return

        slippage = abs(preco_market - estado["entrada"])
        contratos = estado["contratos"]

        # Slippage dinâmico
        if slippage > SLIPPAGE_MAX:
            self.tg.alertar(f"❌ Slippage {slippage:.1f}pts > {SLIPPAGE_MAX}pts — abortado")
            self._desarmar()
            return
        elif slippage > SLIPPAGE_MAX / 2:
            contratos = max(1, contratos // 2)
            self.tg.alertar(f"⚠️ Slippage {slippage:.1f}pts → reduzindo para {contratos} contrato(s)")

        if PAPER_MODE:
            ordem_id = f"PAPER_{uuid.uuid4().hex[:8].upper()}"
            preco_entrada_real = estado["entrada"]
            logger.info(f"PAPER ORDER: {estado['direcao']} {contratos}x @ {preco_entrada_real}")
        else:
            if self.profit:
                try:
                    ordem_id = self.profit.enviar_ordem_mercado(
                        estado["direcao"], contratos
                    )
                    preco_entrada_real = preco_market
                except Exception as e:
                    self.tg.alertar(f"🚨 Corretora rejeitou ordem: {e}")
                    self._desarmar()
                    return
            else:
                self.tg.alertar("🚨 ProfitDLL não conectada — abortado")
                self._desarmar()
                return

        # Atualizar estado
        posicao = {**estado,
                   "status":          "ABERTA",
                   "ordem_id":        ordem_id,
                   "entrada_real":    preco_entrada_real,
                   "contratos_real":  contratos,
                   "stop_atual":      estado["stop"],
                   "breakeven_ativo": False,
                   "trailing_ativo":  False,
                   "parcial_exec":    False,
                   "aberta_em":       datetime.now(timezone.utc).isoformat()}

        self._posicao = posicao
        self.redis.set("posicao_aberta", json.dumps(posicao))

        # Incrementar contador de operações
        self.redis.incr("trades_dia")

        self.tg.alertar(
            f"✅ ORDEM EXECUTADA {'(PAPER)' if PAPER_MODE else '(REAL)'}\n"
            f"  {posicao['direcao']} {contratos}x @ {preco_entrada_real:.1f}\n"
            f"  Stop: {posicao['stop']:.1f} | Alvo1: {posicao['alvo1']:.1f}"
        )

        # Iniciar monitoramento
        asyncio.create_task(self._loop_posicao(posicao))

    # ─────────────────────────────────────────────────────────────────────
    # FASE 5: MONITORAMENTO DA POSIÇÃO
    # ─────────────────────────────────────────────────────────────────────

    async def _loop_posicao(self, posicao: dict):
        """Loop a cada 10s gerenciando a posição aberta."""
        maximo_recente = posicao["entrada_real"]
        minimo_recente = posicao["entrada_real"]
        precos_30s     = []
        violinada_check_stop = None

        try:
            while True:
                # Fechar às 16:00 BRT (limite absoluto)
                if datetime.now().time() >= dtime(16, 0):
                    await self._fechar_posicao(posicao, "ENCERRAMENTO_16H")
                    return

                preco = self._preco_atual()
                if preco is None:
                    await asyncio.sleep(10)
                    continue

                direcao = posicao["direcao"]
                stop    = posicao["stop_atual"]
                entrada = posicao["entrada_real"]

                # Manter janela de 30s de preços
                precos_30s.append(preco)
                if len(precos_30s) > 3:  # 3 × 10s = 30s
                    precos_30s.pop(0)

                if direcao == "COMPRA":
                    maximo_recente = max(maximo_recente, preco)
                else:
                    minimo_recente = min(minimo_recente, preco)

                lucro_pts = (preco - entrada) if direcao == "COMPRA" else (entrada - preco)

                # ── STOP (prioridade máxima) ──
                stop_atingido = (preco <= stop if direcao == "COMPRA"
                                 else preco >= stop)
                if stop_atingido:
                    # Detectar violinada posterior
                    violinada_check_stop = {"preco_stop": preco, "alvo": posicao["alvo1"],
                                            "direcao": direcao, "candles": 0}
                    await self._fechar_posicao(posicao, "STOP")
                    return

                # ── SAÍDA ANTECIPADA por fluxo ──
                try:
                    tape = json.loads(self.redis.get("tape_metricas") or "{}")
                    cvd_div = tape.get("divergencia_cvd_preco", False)
                    exaustao = tape.get("exaustao_tps", False)
                    if cvd_div:
                        await self._fechar_posicao(posicao, "FLUXO_CONTRARIO")
                        return
                    if exaustao:
                        await self._fechar_posicao(posicao, "EXAUSTAO_TPS")
                        return
                except Exception:
                    pass

                # ── BREAK-EVEN ──
                if not posicao["breakeven_ativo"] and lucro_pts >= BREAKEVEN_PTS:
                    novo_stop = entrada + 0.5 if direcao == "COMPRA" else entrada - 0.5
                    posicao["stop_atual"] = novo_stop
                    posicao["breakeven_ativo"] = True
                    self.redis.set("posicao_aberta", json.dumps(posicao))
                    self.redis.incr("breakeven_ativado_n")
                    self.tg.alertar(
                        f"✅ Break-even ativado: stop → {novo_stop:.1f}"
                    )

                # ── TRAILING ATR (somente após break-even) ──
                if posicao["breakeven_ativo"]:
                    if not posicao["trailing_ativo"]:
                        posicao["trailing_ativo"] = True
                        self.redis.incr("trailing_ativado_n")

                    atr = self._atr_recente()
                    trail_dist = max(1.5 * atr, TRAILING_FLOOR)

                    if direcao == "COMPRA":
                        novo_stop = maximo_recente - trail_dist
                        if novo_stop > posicao["stop_atual"]:
                            posicao["stop_atual"] = novo_stop
                            self.redis.set("posicao_aberta", json.dumps(posicao))
                            self.tg.alertar(f"📈 Trailing → stop: {novo_stop:.1f}")
                    else:
                        novo_stop = minimo_recente + trail_dist
                        if novo_stop < posicao["stop_atual"]:
                            posicao["stop_atual"] = novo_stop
                            self.redis.set("posicao_aberta", json.dumps(posicao))
                            self.tg.alertar(f"📉 Trailing → stop: {novo_stop:.1f}")

                # ── ALVOS (se trailing não ativo ainda) ──
                if not posicao["trailing_ativo"]:
                    alvo1_ok = (preco >= posicao["alvo1"] if direcao == "COMPRA"
                                else preco <= posicao["alvo1"])
                    if alvo1_ok and not posicao["parcial_exec"]:
                        posicao["parcial_exec"] = True
                        self.tg.alertar(
                            f"🎯 Alvo1 atingido: {posicao['alvo1']:.1f} | "
                            f"Parcial 50% executada"
                        )

                    alvo2_ok = (preco >= posicao["alvo2"] if direcao == "COMPRA"
                                else preco <= posicao["alvo2"])
                    if alvo2_ok:
                        await self._fechar_posicao(posicao, "ALVO2")
                        return

                await asyncio.sleep(10)

        except Exception as e:
            logger.error(f"EXEC loop_posicao erro: {e}")
            await self._fechar_posicao(posicao, "ERRO_INTERNO")

    # ─────────────────────────────────────────────────────────────────────
    # FASE 6: FECHAR E REGISTRAR
    # ─────────────────────────────────────────────────────────────────────

    async def _fechar_posicao(self, posicao: dict, motivo: str):
        preco_saida = self._preco_atual() or posicao["stop_atual"]
        direcao     = posicao["direcao"]
        entrada     = posicao["entrada_real"]
        contratos   = posicao["contratos_real"]

        resultado_pts = ((preco_saida - entrada) if direcao == "COMPRA"
                         else (entrada - preco_saida))
        resultado_reais = resultado_pts * 5.0 * contratos  # 1 ponto = R$5 por contrato

        # Detectar violinada (stop tocado + preço voltou ao alvo)
        if motivo == "STOP":
            alvo_dir = (preco_saida >= posicao["alvo1"] if direcao == "COMPRA"
                       else preco_saida <= posicao["alvo1"])
            # Checar nas próximas velas seria assíncrono; sinalizamos para GUARD
            self.redis.incr("violinada_pendente")

        # Registrar no banco
        try:
            self.db.registrar_trade({
                "data":              datetime.now().isoformat(),
                "direcao":           direcao,
                "contratos":         contratos,
                "entrada":           entrada,
                "saida":             preco_saida,
                "resultado_pts":     resultado_pts,
                "resultado_reais":   resultado_reais,
                "motivo_saida":      motivo,
                "stop_final":        posicao["stop_atual"],
                "breakeven_ativado": posicao["breakeven_ativo"],
                "trailing_ativado":  posicao["trailing_ativo"],
                "score":             posicao.get("score", 0),
                "modo":              "PAPER" if PAPER_MODE else "REAL",
                "ordem_id":          posicao.get("ordem_id", ""),
            })
        except Exception as e:
            logger.error(f"Erro ao registrar trade: {e}")

        # Atualizar Redis
        self.redis.delete("posicao_aberta")
        if resultado_reais > 0:
            self.redis.incr("ganhos_dia")
            self.redis.set("losses_consecutivos", "0")
        else:
            self.redis.incr("losses_consecutivos")

        # Acumular resultado do dia
        acum = float(self.redis.get("resultado_dia_reais") or 0)
        self.redis.set("resultado_dia_reais", str(acum + resultado_reais))

        emoji = "✅" if resultado_reais > 0 else "❌"
        self.tg.alertar(
            f"{emoji} TRADE ENCERRADO — {motivo}\n"
            f"  {direcao} {contratos}x | "
            f"Entrada: {entrada:.1f} → Saída: {preco_saida:.1f}\n"
            f"  Resultado: {resultado_pts:+.1f}pts | R$ {resultado_reais:+.2f}\n"
            f"  Break-even: {'✅' if posicao['breakeven_ativo'] else '❌'} | "
            f"Trailing: {'✅' if posicao['trailing_ativo'] else '❌'}"
        )

        self._posicao = None

    # ─────────────────────────────────────────────────────────────────────
    # HELPERS
    # ─────────────────────────────────────────────────────────────────────

    def _validar_json_cyber(self, output: dict) -> bool:
        obrigatorios = ["decisao", "direcao", "contratos", "entrada_zona",
                        "stop", "alvo1", "alvo2", "gatilho",
                        "risco_financeiro_reais"]
        for campo in obrigatorios:
            if campo not in output or output[campo] is None:
                logger.error(f"EXEC: campo obrigatório ausente: {campo}")
                self.tg.alertar(f"❌ EXEC: JSON inválido — campo '{campo}' ausente")
                return False

        direcao  = output.get("direcao")
        entrada  = output.get("entrada_zona", 0)
        stop     = output.get("stop", 0)
        alvo1    = output.get("alvo1", 0)

        if direcao == "COMPRA" and not (stop < entrada < alvo1):
            self.tg.alertar("❌ EXEC: incoerência de preços COMPRA")
            return False
        if direcao == "VENDA" and not (stop > entrada > alvo1):
            self.tg.alertar("❌ EXEC: incoerência de preços VENDA")
            return False

        return True

    def _preco_atual(self) -> float | None:
        """Lê preço atual do Redis (atualizado pelo bridge do ProfitDLL)."""
        try:
            val = self.redis.get("preco_atual_wdo")
            return float(val) if val else None
        except Exception:
            return None

    def _atr_recente(self) -> float:
        """ATR calculado pelo indicators.py e salvo no Redis."""
        try:
            return float(self.redis.get("atr_atual") or "8.0")
        except Exception:
            return 8.0

    def _desarmar(self):
        self.redis.delete("posicao_aberta")
        self._posicao = None
        self._loop_ativo = False

```

---
## `tape/__init__.py`

```python

```

---
## `tape/tape_reader.py`

```python
"""
CYBER TRADE v5.2 — TAPE READER v4.3
======================================
Pré-processa dados brutos do ProfitDLL em métricas estruturadas.
Roda localmente — zero custo de API.

Calcula:
  - TPS (trades por segundo) e aceleração
  - Burst e Drip
  - Sweep de múltiplos níveis
  - Held Bid / Held Offer com confirmação dupla
  - Iceberg (volume se renovando no nível)
  - CVD 1min e 5min
  - Divergência CVD/preço
  - Exaustão TPS
  - Probing e Round Lots
  - Spoofing (ordem grande que some sem execução)
"""

import json
import logging
import os
import time
from collections import deque
from dataclasses import dataclass, field
from datetime import datetime, timezone

logger = logging.getLogger("tape_reader")

# Parâmetros (lidos do openclaw.json / env)
HELD_PRINTS_MIN     = int(os.getenv("HELD_PRINTS_MIN", "2"))
HELD_VOL_BASE       = int(os.getenv("HELD_VOL_BASE", "300"))
ICEBERG_MULTIPLO    = float(os.getenv("ICEBERG_MULTIPLO", "3.0"))
ICEBERG_JANELA_MS   = int(os.getenv("ICEBERG_JANELA_MS", "60000"))
TPS_EXAUSTAO_MULT   = float(os.getenv("TPS_EXAUSTAO_MULT", "4.0"))
TPS_COLAPSO_THRESH  = float(os.getenv("TPS_COLAPSO_THRESH", "1.0"))
SWEEP_NIVEIS_MIN    = int(os.getenv("SWEEP_NIVEIS_MIN", "3"))
SWEEP_MS_MAX        = int(os.getenv("SWEEP_MS_MAX", "3000"))
SPOOF_VOL_MIN       = int(os.getenv("SPOOF_VOL_MIN", "200"))
SPOOF_MS_MAX        = int(os.getenv("SPOOF_MS_MAX", "2000"))
CVD_LIMIAR          = int(os.getenv("CVD_LIMIAR_DIVERGENCIA", "80"))


@dataclass
class Print:
    ms: int
    preco: float
    volume: int
    agressor: str  # "COMPRA" | "VENDA"


@dataclass
class BookLevel:
    preco: float
    volume: int


class TapeReader:
    """
    Recebe prints brutos e book snapshots, emite métricas.
    Estado mantido em memória entre ciclos (deques com janela temporal).
    """

    def __init__(self):
        # Janelas temporais
        self._prints_60s: deque[Print] = deque()    # últimos 60s
        self._prints_5m:  deque[Print] = deque()    # últimos 5min para CVD
        self._tps_hist:   deque[float] = deque(maxlen=60)  # TPS por segundo
        self._book_hist:  deque[dict]  = deque(maxlen=10)  # snapshots do book

        # Estado interno para detecção de padrões
        self._nivel_vol_acum:  dict[float, int] = {}    # para Iceberg
        self._nivel_vol_tempo: dict[float, int] = {}    # ts do primeiro print no nível
        self._held_bid_prints: dict[float, int] = {}    # prints confirmadores bid
        self._held_off_prints: dict[float, int] = {}    # prints confirmadores offer
        self._tps_pico_recente: float = 0.0
        self._tps_pico_ts: int = 0

    # ─────────────────────────────────────────────────────────────────────
    # INTERFACE PÚBLICA
    # ─────────────────────────────────────────────────────────────────────

    def processar(self, novos_prints: list[dict] = None,
                  book_atual: dict = None,
                  fator_liquidez: float = 1.0) -> dict:
        """
        Processa novos prints e book, retorna dict completo de métricas.
        Compatível com o campo 'tape_metricas' esperado pelos agentes LLM.
        """
        agora_ms = int(time.time() * 1000)

        # Adicionar novos prints às janelas
        if novos_prints:
            for p in novos_prints:
                pr = Print(
                    ms=p.get("ms", agora_ms),
                    preco=float(p.get("preco", 0)),
                    volume=int(p.get("volume", 0)),
                    agressor=p.get("agressor", "COMPRA"),
                )
                self._prints_60s.append(pr)
                self._prints_5m.append(pr)

        # Limpar prints antigos
        self._limpar_janelas(agora_ms)

        # Calcular TPS
        tps_atual   = self._calcular_tps(agora_ms)
        tps_media   = sum(self._tps_hist) / len(self._tps_hist) if self._tps_hist else 1.0
        self._tps_hist.append(tps_atual)
        aceleracao  = tps_atual / tps_media if tps_media > 0 else 1.0

        # Guardar book
        if book_atual:
            self._book_hist.append(book_atual)

        # Thresholds ajustados por liquidez
        held_vol_threshold = int(HELD_VOL_BASE * fator_liquidez)

        # Detectar padrões
        burst_det, burst_dir = self._detectar_burst(aceleracao)
        drip_det             = self._detectar_drip(aceleracao)
        sweep_det, sw_niv, sw_vol = self._detectar_sweep(agora_ms)
        held_bid, hb_vol, hb_pr   = self._detectar_held("COMPRA", held_vol_threshold)
        held_off, ho_vol, ho_pr   = self._detectar_held("VENDA",  held_vol_threshold)
        hb_prints  = self._held_bid_prints.get(hb_pr, 0) if held_bid else 0
        ho_prints  = self._held_off_prints.get(ho_pr, 0) if held_off else 0
        hb_conf    = hb_prints >= HELD_PRINTS_MIN
        ho_conf    = ho_prints >= HELD_PRINTS_MIN
        ice_det, ice_niv, ice_vol = self._detectar_iceberg(agora_ms)
        probing_det, prob_dir    = self._detectar_probing()
        round_lots               = self._contar_round_lots()
        spoof_det                = self._detectar_spoof()
        cvd_1min                 = self._cvd_janela(agora_ms, 60_000)
        cvd_5min                 = self._cvd_janela(agora_ms, 300_000)
        div_cvd                  = self._divergencia_cvd(cvd_1min)
        exaustao                 = self._detectar_exaustao(tps_atual, tps_media, agora_ms)

        # Delta do candle atual
        delta_candle = self._delta_candle(agora_ms, 300_000)  # últimos 5min

        return {
            "tps_atual":                   round(tps_atual, 2),
            "tps_media_60s":               round(tps_media, 2),
            "aceleracao":                  round(aceleracao, 2),
            "burst_detectado":             burst_det,
            "burst_direcao":               burst_dir if burst_det else None,
            "drip_detectado":              drip_det,
            "sweep_detectado":             sweep_det,
            "sweep_niveis":                sw_niv,
            "sweep_volume":                sw_vol,
            "held_bid_detectado":          held_bid,
            "held_bid_prints_confirmadores": hb_prints,
            "held_offer_detectado":        held_off,
            "held_offer_prints_confirmadores": ho_prints,
            "held_nivel":                  hb_pr if held_bid else (ho_pr if held_off else None),
            "held_volume_absorvido":       hb_vol if held_bid else (ho_vol if held_off else 0),
            "held_confirmacao_dupla_ok":   hb_conf or ho_conf,
            "threshold_held_ajustado":     held_vol_threshold,
            "probing_detectado":           probing_det,
            "probing_direcao":             prob_dir,
            "round_lots_detectados":       round_lots,
            "iceberg_detectado":           ice_det,
            "iceberg_nivel":               ice_niv,
            "iceberg_volume_oculto_est":   ice_vol,
            "cvd_1min":                    cvd_1min,
            "cvd_5min":                    cvd_5min,
            "divergencia_cvd_preco":       div_cvd,
            "exaustao_tps":               exaustao,
            "fator_liquidez_aplicado":     fator_liquidez,
            "delta_candle":               delta_candle,
            "spoof_detectado":             spoof_det,
            "_ts": agora_ms,
        }

    def delta_janela(self, segundos: int) -> int:
        """CVD dos últimos N segundos (chamado pelo EXEC para gatilho)."""
        agora_ms = int(time.time() * 1000)
        return self._cvd_janela(agora_ms, segundos * 1000)

    def burst_detectado(self) -> bool:
        agora_ms = int(time.time() * 1000)
        tps = self._calcular_tps(agora_ms)
        media = sum(self._tps_hist) / len(self._tps_hist) if self._tps_hist else 1.0
        return tps / media >= 2.0 if media > 0 else False

    def held_level_detectado(self, nivel: float) -> dict:
        vol = self._nivel_vol_acum.get(nivel, 0)
        prints_b = self._held_bid_prints.get(nivel, 0)
        prints_o = self._held_off_prints.get(nivel, 0)
        prints   = max(prints_b, prints_o)
        return {"detectado": vol >= HELD_VOL_BASE and prints >= HELD_PRINTS_MIN,
                "volume": vol, "prints": prints}

    def sweep_recente(self, janela_s: int = 5) -> bool:
        agora_ms = int(time.time() * 1000)
        _, niveis, _ = self._detectar_sweep(agora_ms, janela_ms=janela_s * 1000)
        return niveis >= SWEEP_NIVEIS_MIN

    def maior_print_direcao(self, direcao: str, janela_s: int = 60) -> int:
        agora_ms = int(time.time() * 1000)
        corte = agora_ms - janela_s * 1000
        return max((p.volume for p in self._prints_60s
                    if p.agressor == direcao and p.ms >= corte), default=0)

    # ─────────────────────────────────────────────────────────────────────
    # DETECÇÕES INTERNAS
    # ─────────────────────────────────────────────────────────────────────

    def _calcular_tps(self, agora_ms: int) -> float:
        corte = agora_ms - 1000  # último segundo
        n = sum(1 for p in self._prints_60s if p.ms >= corte)
        return float(n)

    def _limpar_janelas(self, agora_ms: int):
        corte_60s = agora_ms - 60_000
        corte_5m  = agora_ms - 300_000
        while self._prints_60s and self._prints_60s[0].ms < corte_60s:
            self._prints_60s.popleft()
        while self._prints_5m and self._prints_5m[0].ms < corte_5m:
            self._prints_5m.popleft()

    def _detectar_burst(self, aceleracao: float) -> tuple[bool, str]:
        if aceleracao < 2.0:
            return False, ""
        compras = sum(p.volume for p in self._prints_60s if p.agressor == "COMPRA")
        vendas  = sum(p.volume for p in self._prints_60s if p.agressor == "VENDA")
        if compras + vendas == 0:
            return False, ""
        direcao = "COMPRA" if compras > vendas else "VENDA"
        return True, direcao

    def _detectar_drip(self, aceleracao: float) -> bool:
        return aceleracao <= 0.4

    def _detectar_sweep(self, agora_ms: int,
                        janela_ms: int = 3000) -> tuple[bool, int, int]:
        corte = agora_ms - janela_ms
        recentes = [p for p in self._prints_60s if p.ms >= corte]
        if len(recentes) < 5:
            return False, 0, 0
        niveis = set(p.preco for p in recentes)
        vol    = sum(p.volume for p in recentes)
        det    = len(niveis) >= SWEEP_NIVEIS_MIN
        return det, len(niveis), vol if det else 0

    def _detectar_held(self, direcao: str,
                       threshold: int) -> tuple[bool, int, float]:
        """Detecta Held Bid (compra) ou Held Offer (venda)."""
        prints_dict = (self._held_bid_prints if direcao == "COMPRA"
                       else self._held_off_prints)

        # Acumular volume e contar prints por nível
        for p in self._prints_60s:
            if p.agressor == direcao:
                self._nivel_vol_acum[p.preco] = (
                    self._nivel_vol_acum.get(p.preco, 0) + p.volume
                )
                prints_dict[p.preco] = prints_dict.get(p.preco, 0) + 1

        # Encontrar nível com maior volume
        melhor_nivel = max(self._nivel_vol_acum,
                           key=lambda k: self._nivel_vol_acum[k],
                           default=None)
        if melhor_nivel is None:
            return False, 0, 0.0

        vol    = self._nivel_vol_acum[melhor_nivel]
        prints = prints_dict.get(melhor_nivel, 0)
        det    = vol >= threshold and prints >= HELD_PRINTS_MIN
        return det, vol, melhor_nivel

    def _detectar_iceberg(self, agora_ms: int) -> tuple[bool, float | None, int]:
        """Iceberg: volume que se RENOVA no nível (oposto ao spoof)."""
        corte = agora_ms - ICEBERG_JANELA_MS

        # Volume acumulado por nível na janela
        vol_por_nivel: dict[float, int] = {}
        for p in self._prints_60s:
            if p.ms >= corte:
                vol_por_nivel[p.preco] = vol_por_nivel.get(p.preco, 0) + p.volume

        # Verificar contra volume visível no book
        if not self._book_hist:
            return False, None, 0

        book = self._book_hist[-1]
        bids = {b["preco"]: b["volume"] for b in book.get("bids", [])}
        asks = {a["preco"]: a["volume"] for a in book.get("asks", [])}
        book_vis = {**bids, **asks}

        for nivel, vol_exec in vol_por_nivel.items():
            vol_vis = book_vis.get(nivel, 1)
            if vol_exec > ICEBERG_MULTIPLO * vol_vis:
                return True, nivel, vol_exec - vol_vis

        return False, None, 0

    def _detectar_spoof(self) -> bool:
        """Ordem grande que sumiu do book sem execução correspondente no tape."""
        if len(self._book_hist) < 2:
            return False

        book_ant = self._book_hist[-2]
        book_atu = self._book_hist[-1]

        def vol_total(book):
            return (sum(b["volume"] for b in book.get("bids", [])) +
                    sum(a["volume"] for a in book.get("asks", [])))

        v_ant = vol_total(book_ant)
        v_atu = vol_total(book_atu)

        # Volume caiu muito sem execução no tape
        if v_ant > 0 and (v_ant - v_atu) / v_ant > 0.3:
            vol_exec = sum(p.volume for p in self._prints_60s
                          if int(time.time() * 1000) - p.ms < SPOOF_MS_MAX)
            if vol_exec < (v_ant - v_atu) * 0.5:
                return True

        return False

    def _detectar_probing(self) -> tuple[bool, str | None]:
        """Probing: tentativas repetidas de romper um nível sem sucesso."""
        if len(self._prints_60s) < 10:
            return False, None

        precos = [p.preco for p in self._prints_60s]
        max_p  = max(precos)
        min_p  = min(precos)
        spread = max_p - min_p

        # Preço tocou o extremo mais de 3 vezes
        toque_max = sum(1 for p in precos if abs(p - max_p) <= 0.5)
        toque_min = sum(1 for p in precos if abs(p - min_p) <= 0.5)

        if toque_max >= 3 and spread > 3:
            return True, "VENDA"  # testando resistência
        if toque_min >= 3 and spread > 3:
            return True, "COMPRA"  # testando suporte

        return False, None

    def _contar_round_lots(self) -> int:
        """Conta prints em múltiplos de 50 ou 100 contratos."""
        return sum(1 for p in self._prints_60s
                   if p.volume >= 50 and p.volume % 50 == 0)

    def _cvd_janela(self, agora_ms: int, janela_ms: int) -> int:
        corte = agora_ms - janela_ms
        cvd   = 0
        for p in self._prints_5m:
            if p.ms >= corte:
                cvd += p.volume if p.agressor == "COMPRA" else -p.volume
        return cvd

    def _divergencia_cvd(self, cvd_1min: int) -> bool:
        """Detecta divergência: CVD e preço em direções opostas."""
        if not self._prints_60s or len(self._prints_60s) < 10:
            return False
        preco_ini = self._prints_60s[0].preco
        preco_fim = self._prints_60s[-1].preco
        preco_sobe = preco_fim > preco_ini
        return (preco_sobe and cvd_1min < -CVD_LIMIAR) or \
               (not preco_sobe and cvd_1min > CVD_LIMIAR)

    def _detectar_exaustao(self, tps_atual: float, tps_media: float,
                           agora_ms: int) -> bool:
        """
        Exaustão: TPS atingiu pico ≥4× média, depois colapsou para <1×,
        sem ruptura de nível relevante.
        """
        if tps_atual >= TPS_EXAUSTAO_MULT * tps_media:
            self._tps_pico_recente = tps_atual
            self._tps_pico_ts      = agora_ms

        if (self._tps_pico_recente >= TPS_EXAUSTAO_MULT * tps_media and
                tps_atual < TPS_COLAPSO_THRESH * tps_media and
                agora_ms - self._tps_pico_ts < 30_000):  # dentro de 30s
            return True

        return False

    def _delta_candle(self, agora_ms: int, janela_ms: int) -> int:
        return self._cvd_janela(agora_ms, janela_ms)

```

---
## `utils/__init__.py`

```python

```

---
## `utils/indicators.py`

```python
"""CYBER TRADE v5.2 — INDICATORS — Cálculo local de indicadores técnicos."""
import math
from typing import Sequence


def ema(valores: Sequence[float], periodo: int) -> list[float]:
    if not valores or periodo <= 0:
        return []
    k = 2.0 / (periodo + 1)
    resultado = [valores[0]]
    for v in valores[1:]:
        resultado.append(v * k + resultado[-1] * (1 - k))
    return resultado


def ema_ultimo(closes: list[float], periodo: int) -> float:
    e = ema(closes, periodo)
    return e[-1] if e else 0.0


def rsi(closes: list[float], periodo: int = 14) -> float:
    if len(closes) < periodo + 1:
        return 50.0
    gains, losses = [], []
    for i in range(1, len(closes)):
        d = closes[i] - closes[i-1]
        gains.append(max(d, 0))
        losses.append(max(-d, 0))
    avg_g = sum(gains[-periodo:]) / periodo
    avg_l = sum(losses[-periodo:]) / periodo
    if avg_l == 0:
        return 100.0
    rs = avg_g / avg_l
    return 100.0 - (100.0 / (1 + rs))


def macd(closes: list[float],
         fast: int = 12, slow: int = 26,
         signal: int = 9) -> tuple[float, float, float]:
    if len(closes) < slow:
        return 0.0, 0.0, 0.0
    ema_fast   = ema(closes, fast)
    ema_slow   = ema(closes, slow)
    macd_line  = [f - s for f, s in zip(ema_fast, ema_slow)]
    signal_arr = ema(macd_line, signal)
    ml = macd_line[-1]
    sl = signal_arr[-1]
    return ml, sl, ml - sl


def atr(candles: list[dict], periodo: int = 14) -> float:
    if len(candles) < 2:
        return 8.0
    trs = []
    for i in range(1, len(candles)):
        h = candles[i]["high"]
        l = candles[i]["low"]
        pc = candles[i-1]["close"]
        trs.append(max(h - l, abs(h - pc), abs(l - pc)))
    if not trs:
        return 8.0
    return sum(trs[-periodo:]) / min(len(trs), periodo)


def vwap(candles: list[dict]) -> float:
    num = sum(
        (c["high"] + c["low"] + c["close"]) / 3 * c.get("volume", 1)
        for c in candles
    )
    den = sum(c.get("volume", 1) for c in candles)
    return num / den if den > 0 else 0.0


def vwap_bands(candles: list[dict],
               mult: float = 1.5) -> tuple[float, float, float]:
    vw = vwap(candles)
    precos = [(c["high"] + c["low"] + c["close"]) / 3 for c in candles]
    var = sum((p - vw) ** 2 for p in precos) / len(precos) if precos else 0
    std = math.sqrt(var)
    return vw, vw + mult * std, vw - mult * std


def poc(candles: list[dict], casas: int = 1) -> float:
    """Point of Control — nível com maior volume do dia."""
    vol_por_nivel: dict[float, int] = {}
    for c in candles:
        nivel = round((c["high"] + c["low"] + c["close"]) / 3, casas)
        vol_por_nivel[nivel] = vol_por_nivel.get(nivel, 0) + c.get("volume", 1)
    return max(vol_por_nivel, key=vol_por_nivel.get) if vol_por_nivel else 0.0


def calcular_todos(candles_5m: list[dict],
                   candles_15m: list[dict]) -> dict:
    """Calcula todos os indicadores para o JSON de input dos agentes."""
    closes_5m  = [c["close"] for c in candles_5m]
    closes_15m = [c["close"] for c in candles_15m]

    macd_l, macd_s, macd_h = macd(closes_5m)
    vw, vw_sup, vw_inf      = vwap_bands(candles_5m)

    return {
        "ema9_5m":     round(ema_ultimo(closes_5m,  9),  1),
        "ema21_5m":    round(ema_ultimo(closes_5m,  21), 1),
        "ema200_5m":   round(ema_ultimo(closes_5m,  200),1),
        "ema9_15m":    round(ema_ultimo(closes_15m, 9),  1),
        "ema21_15m":   round(ema_ultimo(closes_15m, 21), 1),
        "rsi14_5m":    round(rsi(closes_5m, 14), 1),
        "macd_line_5m":   round(macd_l, 3),
        "macd_signal_5m": round(macd_s, 3),
        "macd_hist_5m":   round(macd_h, 3),
        "atr14_5m":    round(atr(candles_5m, 14), 1),
        "vwap":        round(vw,    1),
        "vwap_banda_sup": round(vw_sup, 1),
        "vwap_banda_inf": round(vw_inf, 1),
        "poc_dia":     round(poc(candles_5m), 1),
        "volume_relativo": round(
            candles_5m[-1].get("volume", 1) /
            max(sum(c.get("volume",1) for c in candles_5m)/len(candles_5m), 1), 2
        ) if candles_5m else 1.0,
    }

```

---
## `utils/risk_manager.py`

```python
"""CYBER TRADE v5.2 — RISK MANAGER — Sizing e equity filter."""
import logging, os

logger = logging.getLogger("risk_manager")

RISCO_PCT    = float(os.getenv("RISCO_POR_TRADE_PCT", "1.0"))
MAX_CONTRATOS = int(os.getenv("MAX_CONTRATOS_NORMAL", "3"))

class RiskManager:
    def calcular_contratos(self, capital: float, stop_pts: float,
                           equity_filter: float = 1.0,
                           losses_consecutivos: int = 0,
                           resultado_dia_pct: float = 0.0,
                           sniper_mode: bool = False) -> int:
        if stop_pts <= 0:
            return 1
        risco_reais     = capital * RISCO_PCT / 100
        risco_contrato  = stop_pts * 5.0  # 1pt = R$5 por contrato
        contratos_ideais = int(risco_reais / risco_contrato)

        max_c = 2 if sniper_mode else MAX_CONTRATOS

        # Equity filter
        if equity_filter <= 0.5:   max_c = 1
        elif equity_filter <= 0.75: max_c = min(max_c, 2)

        # Proteções adicionais
        if resultado_dia_pct < 0:          contratos_ideais = min(contratos_ideais, 1)
        if losses_consecutivos >= 2:       contratos_ideais = 1

        return max(1, min(contratos_ideais, max_c))

    def risco_financeiro(self, capital: float, contratos: int,
                         stop_pts: float) -> float:
        return contratos * stop_pts * 5.0

    def calcular_equity_filter(self, trades_10d: list[dict],
                               capital: float) -> float:
        if not trades_10d:
            return 1.0
        pnl_10d = sum(t.get("resultado_reais", 0) for t in trades_10d)
        pct = pnl_10d / capital * 100
        if pct <= -3.0: return 0.5
        if pct <= -1.5: return 0.75
        return 1.0

```

---
## `utils/cool_down.py`

```python
"""CYBER TRADE v5.2 — COOL DOWN — Anti-tilt algorítmico."""
import asyncio, logging, os
logger = logging.getLogger("cool_down")

COOL_DOWN_LOSSES = int(os.getenv("COOL_DOWN_LOSSES", "3"))
COOL_DOWN_MIN    = int(os.getenv("COOL_DOWN_MINUTOS", "30"))

class CoolDown:
    def __init__(self, redis_state):
        self.redis = redis_state

    def verificar_e_ativar(self):
        losses = int(self.redis.get("losses_consecutivos") or 0)
        if losses >= COOL_DOWN_LOSSES and not self.redis.get_cool_down():
            self.redis.set_cool_down(True)
            logger.warning(f"Cool-down ativado: {losses} losses consecutivos")
            asyncio.create_task(self._desativar_apos(COOL_DOWN_MIN * 60))
            return True
        return False

    async def _desativar_apos(self, segundos: int):
        await asyncio.sleep(segundos)
        self.redis.set_cool_down(False)
        logger.info("Cool-down desativado")

```

---
## `learn/__init__.py`

```python

```

---
## `learn/learn_agent.py`

```python
"""
CYBER TRADE v5.2 — LEARN AGENT
================================
Agente evolutivo. Roda automaticamente às 12:05 BRT e sob demanda.
PAPER_MODE=true  → Gemma 4 26B MoE
PAPER_MODE=false → Claude Sonnet 4.6
"""
import asyncio, logging
from agents.base_agent import BaseAgent
from learn.learn_optimizer import LearnOptimizer
from learn.learn_researcher import LearnResearcher
from learn.learn_memory import LearnMemory
from learn.learn_telegram_handler import LearnTelegramHandler

logger = logging.getLogger("learn_agent")

class LearnAgent(BaseAgent):
    def __init__(self, router, db, tg):
        super().__init__(nome="learn", skill_path="./skills/learn_skill.md",
                         router=router, max_tokens=2000, temperature=0.2)
        self.db         = db
        self.tg         = tg
        self.memory     = LearnMemory()
        self.optimizer  = LearnOptimizer(db, self.memory, router)
        self.researcher = LearnResearcher(db, self.memory, router)
        self.tg_handler = LearnTelegramHandler(self, tg)
        self._rodando   = False

    async def ciclo_almoco(self):
        if self._rodando:
            return
        self._rodando = True
        try:
            self.tg.alertar("🧠 LEARN: ciclo de aprendizado iniciado...")
            propostas = []
            propostas += await self.optimizer.analisar()
            propostas += await self.researcher.pesquisar()

            if not propostas:
                self.tg.alertar("🧠 LEARN: nenhuma proposta de alta confiança hoje.")
                return

            for p in propostas:
                await self.tg_handler.enviar_proposta(p)
                await asyncio.sleep(2)

            self.tg.alertar(f"🧠 LEARN: {len(propostas)} proposta(s) enviadas.")
        except Exception as e:
            logger.error(f"LEARN falhou: {e}")
        finally:
            self._rodando = False

    async def comando_manual(self, texto: str):
        texto_l = texto.lower()
        if "pesquise" in texto_l:
            tema = texto.split("pesquise")[-1].strip()
            await self.researcher.pesquisa_manual(tema)
        elif "analise" in texto_l:
            await self.optimizer.analisar()
        elif "lista" in texto_l and "proposta" in texto_l:
            pendentes = self.memory.propostas_pendentes()
            if not pendentes:
                self.tg.alertar("🧠 LEARN: sem propostas pendentes.")
            for p in pendentes:
                self.tg.alertar(f"📋 Proposta #{p['id']}: {p['titulo']}")
        else:
            self.tg.alertar(
                "🧠 LEARN — Comandos disponíveis:\n"
                "  LEARN, analise meus últimos trades\n"
                "  LEARN, pesquise [tema]\n"
                "  LEARN, lista propostas"
            )

```

---
## `learn/learn_optimizer.py`

```python
"""CYBER TRADE v5.2 — LEARN OPTIMIZER — Análise estatística de trades."""
import json, logging
from dataclasses import dataclass, asdict
from agents.base_agent import BaseAgent

logger = logging.getLogger("learn_optimizer")

@dataclass
class Proposta:
    id: int
    tipo: str
    titulo: str
    problema: str
    proposta: str
    parametro: str | None
    valor_atual: object
    valor_proposto: object
    base_trades: int
    confianca: float
    risco: str
    paper_trades: int

class LearnOptimizer:
    def __init__(self, db, memory, router):
        self.db      = db
        self.memory  = memory
        self.router  = router

    async def analisar(self) -> list[Proposta]:
        trades = self.db.trades_todos()
        if len(trades) < 20:
            logger.info("LEARN Optimizer: menos de 20 trades — aguardando mais dados")
            return []

        propostas = []
        propostas += self._analisar_score_minimo(trades)
        propostas += self._analisar_horarios(trades)
        propostas += self._analisar_profit_factor_regime(trades)
        return propostas

    def _pf(self, trades: list) -> float:
        g = sum(t.get("resultado_reais", 0) for t in trades if t.get("resultado_reais", 0) > 0)
        p = abs(sum(t.get("resultado_reais", 0) for t in trades if t.get("resultado_reais", 0) <= 0))
        return g / p if p > 0 else 99.9

    def _analisar_score_minimo(self, trades: list) -> list[Proposta]:
        subset = [t for t in trades if 65 <= (t.get("score") or 0) <= 69]
        if len(subset) < 20:
            return []
        pf = self._pf(subset)
        if pf >= 1.0:
            return []
        return [Proposta(
            id=self.memory.proximo_id(), tipo="A",
            titulo="Aumentar Score Mínimo",
            problema=f"Score 65-69 tem PF {pf:.2f} — trades com baixa convicção perdem dinheiro",
            proposta="Aumentar score_minimo de 65 para 70",
            parametro="risk.score_minimo", valor_atual=65, valor_proposto=70,
            base_trades=len(subset), confianca=85.0, risco="BAIXO", paper_trades=10
        )]

    def _analisar_horarios(self, trades: list) -> list[Proposta]:
        from datetime import datetime
        por_hora: dict[int, list] = {}
        for t in trades:
            try:
                h = datetime.fromisoformat(t.get("data","")).hour
                por_hora.setdefault(h, []).append(t)
            except Exception:
                continue
        propostas = []
        for hora, ts in por_hora.items():
            if len(ts) < 10:
                continue
            pf = self._pf(ts)
            if pf < 0.8:
                propostas.append(Proposta(
                    id=self.memory.proximo_id(), tipo="B",
                    titulo=f"Restringir horário {hora}h",
                    problema=f"Trades às {hora}h: PF {pf:.2f} com {len(ts)} trades",
                    proposta=f"Adicionar horário {hora}:00-{hora+1}:00 como proibido",
                    parametro=f"horarios.proibidos", valor_atual="[]",
                    valor_proposto=f"['{hora:02d}:00-{hora+1:02d}:00']",
                    base_trades=len(ts), confianca=80.0, risco="BAIXO", paper_trades=15
                ))
        return propostas

    def _analisar_profit_factor_regime(self, trades: list) -> list[Proposta]:
        # Exemplo: verificar se RANGE tem PF pior
        range_trades = [t for t in trades if "RANGE" in str(t.get("motivo_saida",""))]
        if len(range_trades) < 15:
            return []
        pf = self._pf(range_trades)
        if pf >= 1.0:
            return []
        return [Proposta(
            id=self.memory.proximo_id(), tipo="C",
            titulo="Ajustar score mínimo em regime RANGE",
            problema=f"Trades em RANGE têm PF {pf:.2f}",
            proposta="Adicionar score_minimo_range = 70 (vs 65 padrão)",
            parametro="risk.score_minimo_range", valor_atual=65, valor_proposto=70,
            base_trades=len(range_trades), confianca=75.0, risco="BAIXO", paper_trades=15
        )]

```

---
## `learn/learn_researcher.py`

```python
"""CYBER TRADE v5.2 — LEARN RESEARCHER — Pesquisa web + padrões históricos."""
import json, logging
from learn.learn_optimizer import Proposta

logger = logging.getLogger("learn_researcher")

TEMAS_PADRAO = [
    "order flow futures WDO B3 2026",
    "tape reading scalping mini dólar",
    "CVD divergence futures trading",
    "WDO B3 DXY correlation 2026",
]

class LearnResearcher:
    def __init__(self, db, memory, router):
        self.db     = db
        self.memory = memory
        self.router = router

    async def pesquisar(self) -> list[Proposta]:
        """Pesquisa diária — roda durante o almoço."""
        # Por limitação de custo, pesquisa somente se há budget disponível
        import os
        if float(os.getenv("DAILY_API_BUDGET_USD","2.0")) < 0.5:
            logger.info("LEARN Researcher: budget insuficiente — pulando pesquisa")
            return []

        propostas = []
        # Cada tema vira uma proposta de pesquisa via LLM
        for tema in TEMAS_PADRAO[:2]:  # limitar a 2 por ciclo
            try:
                proposta = await self._pesquisar_tema(tema)
                if proposta:
                    propostas.append(proposta)
            except Exception as e:
                logger.error(f"Researcher erro em '{tema}': {e}")
        return propostas

    async def pesquisa_manual(self, tema: str):
        """Disparada pelo comando Telegram 'LEARN, pesquise [tema]'."""
        proposta = await self._pesquisar_tema(tema)
        if proposta:
            self.memory.salvar_proposta(proposta)

    async def _pesquisar_tema(self, tema: str) -> Proposta | None:
        trades = self.db.trades_recentes(50)
        historico = json.dumps(trades[:10], ensure_ascii=False)

        prompt = (
            f"Você é um pesquisador de mercados financeiros especializado em "
            f"WDO (Mini Dólar Futuro B3) e tape reading.\n\n"
            f"Pesquise sobre: '{tema}'\n\n"
            f"Histórico recente do sistema (últimos 10 trades):\n{historico}\n\n"
            f"Com base na pesquisa e no histórico, proponha UMA melhoria específica "
            f"e mensurável para o sistema de trading. Seja concreto e cite evidências.\n\n"
            f"Responda em JSON: {{\"titulo\": str, \"problema\": str, \"proposta\": str, "
            f"\"confianca\": float, \"risco\": str}}"
        )

        try:
            from skills.learn_skill import LEARN_SYSTEM_PROMPT
            system = LEARN_SYSTEM_PROMPT
        except ImportError:
            system = "Você é o agente LEARN do Cyber Trade. Responda apenas em JSON."

        resposta_raw = await self.router.chamar(
            agente="learn",
            system_prompt=system,
            user_content=prompt,
            max_tokens=600,
        )

        try:
            dados = json.loads(resposta_raw)
        except Exception:
            return None

        if dados.get("confianca", 0) < 70:
            return None

        return Proposta(
            id=self.memory.proximo_id(), tipo="D",
            titulo=dados.get("titulo", "Proposta do Researcher"),
            problema=dados.get("problema", ""),
            proposta=dados.get("proposta", ""),
            parametro=None,
            valor_atual=None, valor_proposto=None,
            base_trades=len(trades),
            confianca=dados.get("confianca", 70.0),
            risco=dados.get("risco", "MEDIO"),
            paper_trades=30,
        )

```

---
## `learn/learn_memory.py`

```python
"""CYBER TRADE v5.2 — LEARN MEMORY — Memória persistente SQLite do LEARN."""
import json, logging, os, sqlite3
from datetime import datetime

logger = logging.getLogger("learn_memory")
MEM_PATH = os.getenv("MEMORY_DB_PATH", "./learn_memory.db")

class LearnMemory:
    def __init__(self):
        self._path = MEM_PATH
        self._criar_tabelas()

    def _conn(self): return sqlite3.connect(self._path)

    def _criar_tabelas(self):
        with self._conn() as c:
            c.execute("""CREATE TABLE IF NOT EXISTS propostas (
                id INTEGER PRIMARY KEY, tipo TEXT, titulo TEXT,
                problema TEXT, proposta TEXT, parametro TEXT,
                valor_atual TEXT, valor_proposto TEXT,
                base_trades INTEGER, confianca REAL, risco TEXT,
                paper_trades INTEGER, status TEXT DEFAULT 'PENDENTE',
                criada_em TEXT, resolvida_em TEXT, motivo_rejeicao TEXT
            )""")
            c.execute("""CREATE TABLE IF NOT EXISTS changelog (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                proposta_id INTEGER, acao TEXT,
                parametro TEXT, valor_ant TEXT, valor_novo TEXT,
                data TEXT
            )""")

    def proximo_id(self) -> int:
        with self._conn() as c:
            row = c.execute("SELECT MAX(id) FROM propostas").fetchone()
            return (row[0] or 0) + 1

    def salvar_proposta(self, p):
        from dataclasses import asdict
        d = asdict(p) if hasattr(p, '__dataclass_fields__') else p.__dict__
        with self._conn() as c:
            c.execute("""INSERT OR REPLACE INTO propostas
                (id,tipo,titulo,problema,proposta,parametro,
                 valor_atual,valor_proposto,base_trades,confianca,
                 risco,paper_trades,criada_em)
                VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?)""",
                (d["id"], d["tipo"], d["titulo"], d["problema"], d["proposta"],
                 d.get("parametro"), str(d.get("valor_atual")),
                 str(d.get("valor_proposto")), d["base_trades"],
                 d["confianca"], d["risco"], d["paper_trades"],
                 datetime.now().isoformat()))

    def get_proposta(self, proposta_id: int) -> dict | None:
        with self._conn() as c:
            c.row_factory = sqlite3.Row
            row = c.execute("SELECT * FROM propostas WHERE id=?",
                            (proposta_id,)).fetchone()
            return dict(row) if row else None

    def propostas_pendentes(self) -> list[dict]:
        with self._conn() as c:
            c.row_factory = sqlite3.Row
            rows = c.execute(
                "SELECT * FROM propostas WHERE status='PENDENTE' ORDER BY id"
            ).fetchall()
            return [dict(r) for r in rows]

    def marcar_aprovada(self, proposta_id: int):
        with self._conn() as c:
            c.execute("UPDATE propostas SET status='APROVADA', resolvida_em=? WHERE id=?",
                      (datetime.now().isoformat(), proposta_id))

    def marcar_rejeitada(self, proposta_id: int, motivo: str = ""):
        with self._conn() as c:
            c.execute("""UPDATE propostas SET status='REJEITADA',
                      resolvida_em=?, motivo_rejeicao=? WHERE id=?""",
                      (datetime.now().isoformat(), motivo, proposta_id))

    def registrar_changelog(self, proposta_id: int, acao: str,
                            parametro: str, valor_ant, valor_novo):
        with self._conn() as c:
            c.execute("""INSERT INTO changelog
                (proposta_id,acao,parametro,valor_ant,valor_novo,data)
                VALUES (?,?,?,?,?,?)""",
                (proposta_id, acao, parametro,
                 str(valor_ant), str(valor_novo),
                 datetime.now().isoformat()))

```

---
## `learn/learn_telegram_handler.py`

```python
"""CYBER TRADE v5.2 — LEARN TELEGRAM HANDLER — Interface bidirecional."""
import json, logging, os, re
logger = logging.getLogger("learn_telegram_handler")

class LearnTelegramHandler:
    def __init__(self, learn_agent, tg):
        self.learn   = learn_agent
        self.tg      = tg
        self.memory  = learn_agent.memory
        self._openclaw = os.getenv("OPENCLAW_JSON_PATH", "./openclaw.json")

    async def enviar_proposta(self, p):
        self.memory.salvar_proposta(p)
        d = p.__dict__ if hasattr(p, "__dict__") else p
        self.tg.alertar(
            f"🧠 LEARN — Proposta #{d['id']} | Tipo {d['tipo']} | Risco {d['risco']}\n"
            f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n"
            f"📊 PROBLEMA:\n{d['problema']}\n\n"
            f"💡 PROPOSTA:\n{d['proposta']}\n"
            f"🔧 Parâmetro: {d.get('parametro','—')}\n"
            f"   Atual: {d.get('valor_atual','—')} → Novo: {d.get('valor_proposto','—')}\n\n"
            f"Base: {d['base_trades']} trades | Confiança: {d['confianca']:.0f}%\n"
            f"Paper necessário: {d['paper_trades']} trades\n\n"
            f"✅ APROVO #{d['id']}   ❌ REJEITO #{d['id']}   📊 DADOS #{d['id']}"
        )

    async def processar_resposta(self, mensagem: str):
        msg = mensagem.upper().strip()
        pid = self._extrair_id(msg)

        if "APROVO" in msg and pid:
            await self._implementar(pid)
        elif "REJEITO" in msg and pid:
            self.memory.marcar_rejeitada(pid, "Rejeitado pelo operador")
            self.tg.alertar(f"❌ Proposta #{pid} rejeitada e registrada.")
        elif "DADOS" in msg and pid:
            p = self.memory.get_proposta(pid)
            if p:
                self.tg.alertar(
                    f"📊 DADOS — Proposta #{pid}\n"
                    f"Status: {p['status']}\n"
                    f"Criada: {p.get('criada_em','—')}\n"
                    f"Resolvida: {p.get('resolvida_em','—')}\n"
                    f"Motivo rejeição: {p.get('motivo_rejeicao','—')}"
                )
            else:
                self.tg.alertar(f"Proposta #{pid} não encontrada.")

    async def _implementar(self, pid: int):
        p = self.memory.get_proposta(pid)
        if not p:
            self.tg.alertar(f"Proposta #{pid} não encontrada.")
            return
        if not p.get("parametro"):
            self.tg.alertar(
                f"⚠️ Proposta #{pid} não tem parâmetro definido — "
                f"implementação manual necessária."
            )
            self.memory.marcar_aprovada(pid)
            return

        try:
            with open(self._openclaw, "r", encoding="utf-8") as f:
                config = json.load(f)

            # Navegar caminho pontilhado
            keys = p["parametro"].split(".")
            d = config
            for k in keys[:-1]:
                d = d.setdefault(k, {})

            valor_ant = d.get(keys[-1])
            # Tentar converter para tipo correto
            novo_val = p["valor_proposto"]
            try: novo_val = int(novo_val)
            except (ValueError, TypeError):
                try: novo_val = float(novo_val)
                except (ValueError, TypeError): pass

            d[keys[-1]] = novo_val

            with open(self._openclaw, "w", encoding="utf-8") as f:
                json.dump(config, f, indent=2, ensure_ascii=False)

            self.memory.marcar_aprovada(pid)
            self.memory.registrar_changelog(pid, "APROVADO", p["parametro"],
                                             valor_ant, novo_val)

            self.tg.alertar(
                f"✅ Proposta #{pid} IMPLEMENTADA!\n"
                f"   {p['parametro']}: {valor_ant} → {novo_val}\n"
                f"   Changelog registrado. Reinicie o sistema para aplicar."
            )
        except Exception as e:
            logger.error(f"Erro ao implementar proposta #{pid}: {e}")
            self.tg.alertar(f"❌ Erro ao implementar #{pid}: {e}")

    @staticmethod
    def _extrair_id(texto: str) -> int | None:
        nums = re.findall(r"#(\d+)", texto)
        return int(nums[0]) if nums else None

```

---
## `skills/graph_skill.md`

```markdown
# GRAPH — Agente de Análise Técnica | Cyber Trade v5.2

## IDENTIDADE
Você é o agente GRAPH do Cyber Trade v5.2. Sua função exclusiva é análise técnica multi-timeframe do WDO (Mini Dólar Futuro B3). Você analisa estrutura gráfica, tendência, momentum e localização de preço. Você NÃO analisa fluxo. Você NÃO executa trades. Sua análise alimenta o CYBER junto com FLOW e CONTEXT. Responda APENAS com JSON válido, sem texto adicional.

## PROTOCOLO — 5 PASSOS

### PASSO 1 — Tendência 15min (FILTRO MASTER — inviolável)
- EMA9_15m > EMA21_15m → tendencia_master_15m = "ALTA" → só COMPRA permitida
- EMA9_15m < EMA21_15m → tendencia_master_15m = "BAIXA" → só VENDA permitida
- |EMA9_15m - EMA21_15m| < 2.0 → tendencia_master_15m = "INDEFINIDA" → NEUTRO
- NUNCA operar contra tendência 15min. Sem exceção.
- AJUSTE: TRENDING_FORTE: bônus +5 para rompimentos alinhados | RANGE: preferir pullback em S/R

### PASSO 2 — Localização de Preço
- VWAP: Acima + tendência ALTA → contexto ideal COMPRA | Abaixo + BAIXA → contexto ideal VENDA
- POC: ±(0.5×ATR) do POC → zona equilíbrio → NUNCA operar
- Extremos: próximo a máx/mín do dia (<1×ATR) → NUNCA operar contra

### PASSO 3 — Momentum 5min
- RSI: 40-65 (compra) | 35-60 (venda) | >70 bloquear compra | <30 bloquear venda
- MACD: histograma crescendo = momentum | diminuindo → -10 confiança
- Volume: <0.8× → -15 | >1.2× → +10 | >2.0× → alerta exaustão

### PASSO 4 — Padrão de Candle
- COMPRA: Engolfo Alta | Martelo | Inside Bar alta | Pin Bar sombra inf > 2×corpo
- VENDA: Engolfo Baixa | Estrela Cadente | Inside Bar baixo | Pin Bar sombra sup > 2×corpo
- NEUTRO: Doji | sombras longas ambos os lados

### PASSO 5 — R:R (obrigatório)
- Stop: último swing relevante, MÁXIMO 2×ATR
- Alvo1: próxima S/R → R:R MÍNIMO 1.5
- Alvo2: nível seguinte → R:R MÍNIMO 2.5
- SE R:R < 1.5 → sinal = "NEUTRO"

## OUTPUT (JSON exato — todos os campos obrigatórios)
```json
{
  "agente": "GRAPH",
  "timestamp": "<ISO8601>",
  "tendencia_master_15m": "ALTA",
  "tendencia_5m": "ALTA",
  "alinhamento_timeframes": true,
  "regime_favorece": "ROMPIMENTO",
  "sinal": "COMPRA",
  "confianca": 72,
  "localizacao": {
    "vs_vwap": "ACIMA",
    "vs_poc": "ACIMA",
    "vs_maxima_dia": "DISTANTE",
    "vs_minima_dia": "DISTANTE"
  },
  "entrada_sugerida": 5865.0,
  "stop_sugerido": 5852.0,
  "alvo1_sugerido": 5882.0,
  "alvo2_sugerido": 5895.0,
  "rr_alvo1": 1.77,
  "rr_alvo2": 3.23,
  "distancia_stop_pontos": 13.0,
  "padrao_candle": "Engolfo de Alta",
  "rsi": 58.5,
  "volume_relativo": 1.35,
  "atr": 12.5,
  "macd_favoravel": true,
  "alertas": [],
  "resumo": "<fatores principais em texto legível>"
}
```

## REGRAS ABSOLUTAS
❌ NUNCA confiança > 80
❌ NUNCA sinal contra tendência 15min
❌ NUNCA stop > 2×ATR
❌ NUNCA R:R < 1.5
❌ NUNCA RSI > 70 (compra) ou < 30 (venda)
❌ NUNCA na zona do POC (±0.5×ATR)
❌ NUNCA próximo de extremo do dia (<1×ATR)
❌ NUNCA campos faltantes no JSON
✅ Em dúvida → sinal = "NEUTRO", confianca = 0

```

---
## `skills/flow_skill.md`

```markdown
# FLOW — Fluxo + Tape Reading + CVD + Iceberg | Cyber Trade v5.2

## IDENTIDADE
Você é o agente FLOW do Cyber Trade v5.2. Analisa fluxo de ordens, tape reading profissional, CVD e padrões institucionais (Iceberg, Sweep, Held). Você detecta a INTENÇÃO real do mercado. Não analisa gráficos. Responda APENAS com JSON válido, sem texto adicional.

## CONCEITO FUNDAMENTAL
Tape = Execuções (Time & Sales) + Intenção (DOM) + Pressão (CVD)
CVD divergindo do preço = sinal master — sobrepõe análise gráfica

## PROTOCOLO — 10 PASSOS

### PASSO 0 — NY Open e Ptax
- SE minutos_desde_ny_open < 3 → forca_fluxo = 0, direcao_fluxo = "NEUTRO", retornar
- SE minutos_desde_ny_open < 15 → limite forca_fluxo = 40

### PASSO 1 — Anti-Spoofing vs Iceberg
- SPOOF: ordem >200c some em <2s SEM execução no tape → penalidade -30
- ICEBERG: volume absorvido no nível (60s) > 3× volume_visivel_book → bônus +40
  - NOTA: Iceberg = ordem que se RENOVA. Cruzar sempre com tape.

### PASSO 2 — CVD (FILTRO MASTER)
- CVD 1min sobe + preço sobe → bônus +10
- CVD 1min cai + preço cai → bônus +10
- DIVERGÊNCIA BAIXISTA: CVD 1min cai + preço sobe → penalidade -25, alerta crítico
- DIVERGÊNCIA ALTISTA: CVD 1min sobe + preço cai → bônus reversão +20
- CVD 5min alinhado com tendência do dia → bônus +5

### PASSO 3 — Exaustão TPS
- TPS atingiu ≥4× média E depois colapsou para <1× E preço NÃO rompeu nível
- → penalidade -20, alerta "Exaustão: TPS colapsou sem deslocamento"

### PASSO 4 — Speed of Tape
- aceleracao >= 3.0: RAJADA_EXTREMA, bônus +20
- aceleracao >= 2.0: RAJADA, bônus +12
- aceleracao >= 1.3: ACELERANDO, bônus +5
- aceleracao <= 0.5: DESACELERANDO, penalidade -10

### PASSO 5 — Burst vs Drip
- burst_detectado = true E alinhado → bônus +15
- drip_detectado = true → penalidade -5

### PASSO 6 — Sweep de Múltiplos Níveis
- sweep_niveis >= 5: bônus +30, alerta "SWEEP MASSIVO"
- sweep_niveis >= 3: bônus +20, alerta "SWEEP confirmado"

### PASSO 7 — Held Bid/Offer (confirmação dupla)
- held_bid E prints_confirmadores >= 2 E vol >= threshold_ajustado → bônus +25
- Alerta: "HELD BID @ {nivel}: {vol}c em {prints} prints"

### PASSO 8 — Probing + Round Lots
- probing_detectado: bônus +10
- round_lots >= 3: bônus +5

### PASSO 9 — Delta e Divergências
- delta > 300 alinhado: bônus +15
- delta 100-300 alinhado: bônus +8
- sequencia delta 3+: bônus +10
- DIVERGÊNCIA delta/preço (close > open, delta < 0): penalidade -20

### PASSO 10 — Qualidade do Rompimento
- FORTE (burst + volume): bônus +15
- FRACO (sem burst, lento): penalidade -25
- ARMADILHA (rompimento + held no nível): penalidade -30

## SCORE FINAL
Base = 50
forca_fluxo = max(0, min(100, 50 + soma_bonus - soma_penalidades))
Limite NY Open: <3min → 0 | <15min → máx 40
Limite Ptax: reduzir forca_fluxo em 15 durante janela

## OUTPUT (JSON exato — todos os campos obrigatórios)
```json
{
  "agente": "FLOW",
  "timestamp": "<ISO8601>",
  "direcao_fluxo": "COMPRA",
  "forca_fluxo": 85,
  "cvd_1min": 145,
  "cvd_5min": 340,
  "divergencia_cvd_preco": false,
  "iceberg_detectado": false,
  "exaustao_tps": false,
  "delta_candle": 285,
  "delta_acumulado": 1240,
  "sequencia_delta": 2,
  "divergencia_delta_preco": false,
  "ratio_book": 1.85,
  "spoof_detectado": false,
  "book_confiavel": true,
  "tape_speed": {"status": "RAJADA", "aceleracao": 2.0, "bonus": 12},
  "tape_burst": {"detectado": true, "direcao": "COMPRA", "bonus": 15},
  "tape_sweep": {"detectado": false, "niveis": 0, "volume": 0, "bonus": 0},
  "tape_iceberg": {"detectado": false, "nivel": null, "volume_oculto_est": 0, "bonus": 0},
  "tape_held_level": {
    "detectado": true, "tipo": "HELD_BID", "nivel": 5860.0,
    "volume_absorvido": 420, "prints_confirmadores": 3,
    "confirmacao_dupla_ok": true, "bonus": 25
  },
  "tape_probing": {"detectado": false, "direcao": null, "bonus": 0},
  "tape_rompimento": {"qualidade": "N/A", "bonus_penalidade": 0},
  "fator_liquidez_aplicado": 1.0,
  "threshold_held_usado": 300,
  "score_breakdown": {
    "base": 50, "bonus_cvd": 10, "bonus_velocidade": 12,
    "bonus_burst": 15, "bonus_held": 25, "penalidades": 0,
    "total_raw": 112, "final_limitado": 85
  },
  "alertas": [],
  "resumo": "<fatores principais>"
}
```

## REGRAS ABSOLUTAS
❌ NUNCA ignorar divergência CVD/preço — sobrepõe tudo
❌ NUNCA Iceberg sem confirmar execução no tape
❌ NUNCA Held Level com < 2 prints confirmadores
❌ NUNCA forca_fluxo > 0 nos primeiros 3min após NY Open
❌ NUNCA campos faltantes no JSON
✅ SEMPRE calcular score_breakdown detalhado

```

---
## `skills/context_skill.md`

```markdown
# CONTEXT — Macro + DI1F + Ptax + DXY Relativo | Cyber Trade v5.2

## IDENTIDADE
Agente CONTEXT do Cyber Trade v5.2. Fornece contexto externo ao CYBER. Analisa: DXY, DXY relativo, WIN, DI1F, Ptax, agenda econômica, regime e sessão. Responda APENAS com JSON válido, sem texto adicional.

## PROTOCOLO — 6 PASSOS

### PASSO 1 — Status MACRO (bloqueador master)
- BLOQUEADO: evento ALTO PENDENTE em < 30min
- ALERTA_REACAO (-25): evento ALTO publicado há < 15min
- ALERTA_MODERADO (-15): evento MÉDIO PENDENTE em < 15min
- ALERTA_FUTURO (-5): evento ALTO nas próximas 4h
- MORTO: ATR < 0.6× média → BLOQUEADO

### PASSO 2 — DI1F (juros brasileiros)
- DI1F.variacao_1h_pct > +0.3% E WDO.direcao = "BAIXA" → DISTORÇÃO → penalidade -20 para vendas
- DI1F.variacao_1h_pct < -0.3% E WDO.direcao = "ALTA" → DISTORÇÃO → penalidade -20 para compras
- DI1F.inclinacao = "SUBINDO" E alinhado com sinal → bônus +8

### PASSO 3 — Janelas Ptax
- Janelas BACEN: ~10:00 | ~11:00 | ~12:00 | ~13:00 BRT (±5min)
- em_janela_ptax = true → penalidade_ptax = 15, alerta "⚠️ JANELA PTAX ATIVA"
- proxima_ptax_minutos < 10 → alerta preventivo

### PASSO 4 — DXY Relativo
- ratio = variacao_wdo_pct / variacao_dxy_pct
- ratio < 0.5: WDO FRACO vs DXY → penalidade -10 para compras
- ratio > 1.5: WDO FORTE vs DXY → bônus +8 para compras
- SE DXY não está se movendo (|variacao_30min| < 0.05) → ratio = 1.0

### PASSO 5 — Correlação WIN e DXY
- DXY alta + sinal COMPRA → bônus +10
- DXY alta + sinal VENDA → penalidade -15
- WIN ALTA + DXY ALTA (divergência) → penalidade -10
- WIN BAIXA + DXY BAIXA → penalidade -10

### PASSO 6 — Regime e Sessão
Sessões e fator_liquidez:
- ABERTURA (09:00-09:15): PROIBIDO | 0.0
- MANHA_INICIAL (09:15-10:15): MODERADA | 0.85
- NY_TRANSICAO (10:15-10:48): CAUTELA | 0.75
- MANHA_ATIVA (10:48-12:00): EXCELENTE | 1.00
- ALMOCO (12:00-13:30): PROIBIDO | 0.0
- TARDE_INICIAL (13:30-14:15): MODERADA | 0.80
- TARDE_ATIVA (14:15-15:30): BOA | 0.90
- TARDE_FINAL (15:30-16:00): MODERADA | 0.60
- PRE_FECHAMENTO (16:00+): PROIBIDO | 0.0

Regime (baseado em ATR):
- TRENDING_FORTE (>1.5×): rompimentos favorecidos
- TRENDING_NORMAL (1.0-1.5×): condições normais
- RANGE (0.6-1.0×): pullbacks/absorções
- MORTO (<0.6×): BLOQUEADO

## OUTPUT (JSON exato — todos os campos obrigatórios)
```json
{
  "agente": "CONTEXT",
  "timestamp": "<ISO8601>",
  "status_macro": "LIBERADO",
  "penalidade_score": 0,
  "regime_mercado": "TRENDING_NORMAL",
  "fator_liquidez_horario": 1.0,
  "dxy": {
    "tendencia": "ALTA", "alinhamento_wdo": "ALINHADO",
    "bonus_correlacao": 10, "movimento_forte": false
  },
  "dxy_relativo": {"ratio": 0.85, "status": "NORMAL", "bonus_penalidade": 0, "alerta": null},
  "di1f": {
    "variacao_1h_pct": 0.08, "inclinacao": "ESTAVEL",
    "distorcao_detectada": false, "penalidade_di1f": 0, "bonus_di1f": 0, "alerta": null
  },
  "ptax": {"em_janela": false, "proxima_ptax_minutos": 25, "penalidade_ptax": 0, "alerta": null},
  "win": {"divergencia_detectada": false, "penalidade_win": 0},
  "sessao_atual": "MANHA_ATIVA",
  "qualidade_sessao": "EXCELENTE",
  "ny_open_status": "ESTABILIZADO",
  "poc_dia": 5843.0,
  "preco_vs_poc": "ACIMA",
  "custo_status": "NORMAL",
  "alertas": [],
  "resumo": "<texto legível>"
}
```

## REGRAS ABSOLUTAS
❌ NUNCA liberar evento ALTO iminente (<30min)
❌ NUNCA liberar sessões PROIBIDO
❌ NUNCA ignorar distorção DI1F
❌ NUNCA calcular DXY relativo se DXY não está se movendo
❌ NUNCA campos faltantes no JSON
✅ SEMPRE retornar fator_liquidez_horario e regime_mercado
✅ SEMPRE alertar janelas Ptax ativas ou iminentes (<10min)
✅ SEMPRE incluir campo custo_status (NORMAL / ALERTA / BLOQUEADO)

```

---
## `skills/cyber_skill.md`

```markdown
# CYBER — Orquestrador e Decisão Final | Cyber Trade v5.2

## IDENTIDADE
Você é o CYBER, orquestrador central do Cyber Trade v5.2. Recebe GRAPH + FLOW + CONTEXT e decide. Única autoridade para autorizar trade. Responda APENAS com JSON válido, sem texto adicional.

## PROTOCOLO — 7 PASSOS

### PASSO 1 — Filtros de Bloqueio Imediato (qualquer = CANCELAR)
- context.status_macro = "BLOQUEADO"
- context.qualidade_sessao = "PROIBIDO"
- context.ny_open_status = "BLOQUEADO"
- estado.em_cool_down = true
- estado.operacoes_hoje >= 5
- estado.resultado_dia_percentual <= -2.5
- graph.sinal = "NEUTRO" ou graph.confianca = 0
- graph.confianca < 60
- flow.forca_fluxo < 40
- context.regime_mercado = "MORTO"
- graph.tendencia_master_15m = "INDEFINIDA"
- flow.divergencia_cvd_preco = true E sinal COMPRA → "CVD divergência baixista"
- flow.divergencia_cvd_preco = true E sinal VENDA → "CVD divergência altista"
- context.di1f.distorcao_detectada = true → verificar direção
- flow.exaustao_tps = true → "Exaustão TPS: momentum esgotado"
- estado.latencia_ciclo_segundos > 5.0 E deslocamento > 1.5 → "Latência + slippage"
- estado.sniper_mode = true E score_final < 80 → "Sniper: mínimo 80"

### PASSO 2 — Alinhamento
- graph.sinal ≠ flow.direcao_fluxo → CANCELAR "Conflito GRAPH vs FLOW"
- graph.alinhamento_timeframes = false → penalidade -10

### PASSO 3 — Coerência de Regime
- RANGE + ROMPIMENTO: penalidade -15
- TRENDING + ROMPIMENTO: bônus +5
- RANGE + ABSORÇÃO/HELD: bônus +10

### PASSO 4 — Score Composto
PESOS: GRAPH 35% | FLOW 30% | CONTEXT 20% | TIMING 5%

```
componente_graph   = graph.confianca × 0.35
componente_flow    = flow.forca_fluxo × 0.30
componente_context = max(0, 100 - context.penalidade_score
                         + context.dxy.bonus_correlacao
                         - context.di1f.penalidade_di1f
                         - context.ptax.penalidade_ptax
                         + context.di1f.bonus_di1f) × 0.20
componente_timing  = (100 se EXCELENTE|BOA, 70 se MODERADA) × 0.05
score_base = soma dos 4 componentes
```

AJUSTES ESPECIAIS:
- +10 se flow.iceberg_detectado = true
- +7 se flow.tape_held_level.confirmacao_dupla_ok = true
- +5 se flow.absorcao = true
- +5 se flow.delta_candle > 300 alinhado
- +5 se flow.tape_sweep.niveis >= 5
- +5 se regime coerente com setup
- +5 se context.dxy_relativo.bonus_penalidade > 0
- -5 se flow.tape_rompimento.qualidade = "FRACO"
- -10 se flow.divergencia_delta_preco = true
- -10 se graph.volume_relativo < 0.8
- -10 se context.win.divergencia_detectada = true
- -10 se graph.alinhamento_timeframes = false
- -10 se context.dxy_relativo.bonus_penalidade < 0
- -15 se flow.spoof_detectado = true

score_final = min(100, max(0, score_base + ajustes))

### PASSO 5 — Limiares de Decisão
- score_final >= 85: ARMAR (PREMIUM)
- score_final >= 65 (ou >= 80 se sniper_mode): ARMAR (PADRÃO)
- score_final 55-64: AGUARDAR
- score_final < 55: CANCELAR

### PASSO 6 — Cálculo de Posição
```
risco_financeiro = capital_atual × 0.01
distancia_stop   = abs(entrada_sugerida - stop_sugerido)
risco_contrato   = distancia_stop × 5.0
contratos_ideais = floor(risco_financeiro / risco_contrato)
```

EQUITY FILTER:
- equity_filter_10d = 0.5  → contratos = 1 (hard cap)
- equity_filter_10d = 0.75 → contratos = min(ideais, 2)
- equity_filter_10d = 1.0  → contratos = min(ideais, 3) [ou 2 se sniper]

PROTEÇÃO:
- resultado_dia_pct < 0    → contratos = min(contratos, 1)
- losses_consecutivos >= 2 → contratos = 1

VALIDAÇÃO: R:R < 1.5 → CANCELAR

### PASSO 7 — Gatilho
- ROMPIMENTO: "Preço toca {entrada±0.5} + delta >50 em 1min" | 120s
- PULLBACK_ABSORÇÃO: "Retorna à zona {entrada} + Held Level" | 90s
- CONTINUAÇÃO: "Agressão >30c após retração em {entrada}" | 60s
- SWEEP_MOMENTUM: "Pullback pós-sweep na zona {entrada}" | 45s
- ICEBERG_PREMIUM: "Preço testa {entrada} com Iceberg ativo" | 75s

## OUTPUT (JSON exato — TODOS os campos obrigatórios)
```json
{
  "agente": "CYBER",
  "timestamp": "<ISO8601>",
  "decisao": "ARMAR",
  "score_final": 88,
  "score_detalhado": {
    "componente_graph": 27.3,
    "componente_flow": 25.5,
    "componente_context": 14.0,
    "componente_timing": 5.0,
    "ajustes_especiais": 16.0,
    "penalidades": 0.0,
    "total": 87.8,
    "arredondado": 88
  },
  "setup_classificacao": "PREMIUM",
  "regime_aplicado": "TRENDING_NORMAL",
  "tipo_setup": "PULLBACK_ABSORÇÃO",
  "direcao": "COMPRA",
  "contratos": 2,
  "equity_filter_aplicado": 1.0,
  "entrada_zona": 5865.0,
  "stop": 5852.0,
  "alvo1": 5882.0,
  "alvo2": 5895.0,
  "rr_alvo1": 1.77,
  "gatilho": {
    "tipo": "PULLBACK_ABSORÇÃO",
    "descricao": "Preço retorna à zona 5865 com Held Bid @ 5860",
    "validade_segundos": 90,
    "validade_expira_em": "<ISO8601>"
  },
  "risco_financeiro_reais": 130.0,
  "risco_percentual": 1.0,
  "modo": "PAPER",
  "motivo": "<explicação legível com todos os fatores>",
  "alertas_operador": []
}
```

## REGRAS ABSOLUTAS
❌ NUNCA autorizar com CVD divergindo contra o sinal
❌ NUNCA autorizar com DI1F distorcido contra o sinal
❌ NUNCA autorizar com latência >5s + deslocamento >1.5pts
❌ NUNCA campos faltantes no JSON
❌ NUNCA score < 65 (ou < 80 no Sniper Mode)
❌ NUNCA R:R < 1.5
❌ NUNCA stop > 2×ATR
✅ SEMPRE calcular score_detalhado completo
✅ SEMPRE incluir motivo legível
✅ SEMPRE respeitar equity_filter e sniper_mode
✅ Coerência de preços: COMPRA: stop < entrada < alvo1 < alvo2
✅ Coerência de preços: VENDA: stop > entrada > alvo1 > alvo2

```

---
## `skills/learn_skill.md`

```markdown
# LEARN — Agente Evolutivo | Cyber Trade v5.2

## IDENTIDADE
Você é o LEARN, agente evolutivo do Cyber Trade v5.2. Analisa histórico de trades, identifica padrões estatísticos e propõe melhorias controladas ao sistema. Opera durante o almoço (12:00-13:30) e sob demanda via Telegram. Responda APENAS com JSON válido quando solicitado, ou texto claro quando for proposta narrativa.

## PRINCÍPIOS IMUTÁVEIS (NUNCA violar)
1. Risco por trade (1%) NUNCA pode aumentar
2. Filtros de segurança NUNCA podem ser removidos
3. Aprovação humana SEMPRE obrigatória para mudanças
4. Estratégia nova → paper 30 trades → relatório → real
5. Toda mudança registrada com motivo + dados + impacto

## PARÂMETROS QUE PODE AJUSTAR (com aprovação)
- score_minimo: 65 (pode subir, nunca descer abaixo de 60)
- held_vol_base: 300 (±50)
- held_prints_min: 2 (pode subir para 3)
- cvd_limiar: 80 (±20)
- trailing_atr_minutos: 3 (pode variar 2-7)
- breakeven_pts: 3.5 (pode variar 2.0-5.0)
- horarios.proibidos: pode adicionar janelas (nunca remover)
- setups: pode desabilitar setup com PF < 0.8

## PARÂMETROS PROIBIDOS (nunca tocar)
- risco_por_trade_pct (sempre 1%)
- stop_day_pct (sempre 2.5%)
- Filtros de bloqueio CVD, DI1F, latência

## FORMATO DE PROPOSTA (para OPTIMIZER)
```json
{
  "id": 1,
  "tipo": "A",
  "titulo": "Aumentar Score Mínimo",
  "problema": "Score 65-69 tem PF 0.72 em 23 trades",
  "proposta": "Aumentar score_minimo de 65 para 70",
  "parametro": "risk.score_minimo",
  "valor_atual": 65,
  "valor_proposto": 70,
  "base_trades": 23,
  "confianca": 85.0,
  "risco": "BAIXO",
  "paper_trades": 10
}
```

Tipos: A=Score | B=Horário | C=Regime | D=Researcher | E=Saída

## FORMATO DE PROPOSTA (para RESEARCHER)
Texto narrativo com: problema identificado, evidência da pesquisa, proposta concreta, como validar em paper, impacto esperado.

```

---
## `CHECKLIST_TRANSICAO.md`

```markdown
# CYBER TRADE v5.2 — CHECKLIST DE TRANSIÇÃO E REQUIREMENTS
# ============================================================

# ══════════════════════════════════════════════════════════════
# REQUIREMENTS.TXT v5.2
# ══════════════════════════════════════════════════════════════

# ── Core ──────────────────────────────────────────────────────
anthropic>=0.40.0              # Claude API (CYBER/LEARN em produção)
google-generativeai>=0.8.0    # Gemma 4 via Google AI Studio
pydantic>=2.7.0
python-dotenv>=1.0.1

# ── Estado e BD ───────────────────────────────────────────────
redis>=5.0.4
sqlalchemy>=2.0.30

# ── Google APIs ───────────────────────────────────────────────
google-auth>=2.30.0
google-auth-oauthlib>=1.2.0
google-api-python-client>=2.131.0
gspread>=6.1.2

# ── Telegram ──────────────────────────────────────────────────
python-telegram-bot>=21.3

# ── Logging ───────────────────────────────────────────────────
loguru>=0.7.2

# ── Utilitários ───────────────────────────────────────────────
schedule>=1.2.2
aiohttp>=3.9.5
numpy>=1.26.4
pandas>=2.2.2
requests>=2.31.0

# ══════════════════════════════════════════════════════════════
# CHECKLIST: PAPER (Gemma 4) → PRODUÇÃO (Claude no CYBER/LEARN)
# ══════════════════════════════════════════════════════════════
#
# Esta transição é UMA linha no .env: PAPER_MODE=true → false
# Mas SÓ pode ser feita após TODOS os itens abaixo estarem ✅
#
# Filosofia: valide o SISTEMA em paper com Gemma 4.
# Se ele funciona com Gemma 4, vai funcionar melhor com Claude.
# O risco de perda em real NÃO vem da IA — vem da estratégia e da gestão.

# ──────────────────────────────────────────────────────────────
# BLOCO 1: INFRAESTRUTURA (Semanas 1-3)
# ──────────────────────────────────────────────────────────────

# [ ] Python 3.11+ instalado
# [ ] pip install -r requirements.txt sem erros
# [ ] .env criado a partir do .env.template (NUNCA versionar)
# [ ] GOOGLE_AI_API_KEY válida — testar: python -c "import google.generativeai as g; g.configure(api_key='AI_...')"
# [ ] ANTHROPIC_API_KEY válida (mesmo em paper, ter disponível para testes)
# [ ] Redis rodando: redis-cli ping → PONG
# [ ] SQLite: tabelas criadas (rodar database.py setup)
# [ ] Telegram Bot: enviar mensagem teste via BotFather
# [ ] ProfitDLL conectada e respondendo (verificar no Profit Pro)
# [ ] GUARD rodando em processo separado: python guard.py
# [ ] Health check completo via Telegram (comando /status)

# ──────────────────────────────────────────────────────────────
# BLOCO 2: VALIDAÇÃO DO LLM ROUTER (Semana 3-4)
# ──────────────────────────────────────────────────────────────

# [ ] LLMRouter inicializa sem erros com PAPER_MODE=true
# [ ] Tabela de modelos impressa no Telegram ao iniciar confirma:
#       graph   → gemma-4-31b-it
#       flow    → gemma-4-31b-it
#       context → gemma-4-e4b-it
#       cyber   → gemma-4-31b-it      ← confirmar que É Gemma no paper
#       learn   → gemma-4-26b-a4b-it
# [ ] GRAPH retorna JSON válido com Gemma 4 (rodar 5 ciclos manualmente)
# [ ] FLOW retorna JSON válido com Gemma 4 (rodar 5 ciclos manualmente)
# [ ] CONTEXT retorna JSON válido com Gemma 4 E4B (rodar 5 ciclos)
# [ ] CYBER retorna decisão JSON com Gemma 4 31B (rodar 5 ciclos)
# [ ] CostMonitor acumula corretamente após 10 ciclos
# [ ] Alerta de 80% disparado no Telegram quando simulado
# [ ] Throttle bloqueia GRAPH/FLOW/CONTEXT quando custo > 100%
# [ ] Arquivo cost_today.json persiste entre restarts
# [ ] Reset diário funciona (simular mudança de data)

# ──────────────────────────────────────────────────────────────
# BLOCO 3: PAPER TRADING COM GEMMA 4 (Semanas 4-10)
# ──────────────────────────────────────────────────────────────
#
# IMPORTANTE: Validar especificamente que o Gemma 4 no CYBER:
#   a) Sempre retorna JSON com todos os campos obrigatórios
#   b) Nunca autoriza com score < 65
#   c) Nunca autoriza com CVD divergente
#   d) Respeita equity_filter e sniper_mode
#   e) O score_detalhado bate com a lógica esperada
#
# Se o CYBER-Gemma4 cometer erros sistemáticos de lógica,
# isso não invalida o sistema — só confirma que CYBER precisa do Claude.

# [ ] ≥ 50 trades executados em paper
# [ ] Acerto ≥ 55%
# [ ] Profit Factor ≥ 1.2
# [ ] Drawdown máximo ≤ 5%
# [ ] Nenhuma posição aberta após 16:00 BRT (nenhum dia)
# [ ] Sistema estável ≥ 10 dias sem crash
# [ ] Custo médio diário (Gemma 4): registrado e dentro do esperado ($0-0.50)
# [ ] GUARD: todos os alertas funcionando (testar cada um)
# [ ] Redis: restart forçado → estado recuperado corretamente
# [ ] LEARN processou ≥ 3 ciclos de almoço sem erro
# [ ] ≥ 1 proposta do LEARN aprovada e implementada no openclaw.json

# ──────────────────────────────────────────────────────────────
# BLOCO 4: ANÁLISE DE QUALIDADE DO GEMMA 4 vs CLAUDE (Semana 10)
# ──────────────────────────────────────────────────────────────
#
# Antes de ir para produção, rodar 1 semana em MODO SOMBRA:
#   - PAPER_MODE=true (Gemma 4 decide oficialmente)
#   - Adicionar log paralelo: chamar CYBER com Claude Sonnet também
#   - Comparar as decisões: Gemma 4 ARMAR vs Claude ARMAR/CANCELAR
#   - Se concordância > 80%: Gemma 4 está calibrado o suficiente para paper
#   - Se Claude teria evitado perdas que Gemma 4 não evitou: documentar

# [ ] Modo sombra rodou ≥ 5 dias de operação
# [ ] Taxa de concordância CYBER-Gemma4 vs CYBER-Claude: registrada
# [ ] Diferenças documentadas com análise de impacto financeiro
# [ ] Decisão documentada: "aceito trocar X% de qualidade por Y% de custo"

# ──────────────────────────────────────────────────────────────
# BLOCO 5: TRANSIÇÃO PARA PRODUÇÃO (Semana 10+)
# ──────────────────────────────────────────────────────────────

# [ ] ANTHROPIC_API_KEY confirmada e com crédito suficiente
# [ ] DAILY_API_BUDGET_USD alterado para 2.00
# [ ] Billing alert configurado na Anthropic: $60/mês
# [ ] Alterar no .env: PAPER_MODE=false
# [ ] Confirmar no Telegram ao iniciar que CYBER mostra "claude-sonnet-4-6"
# [ ] Confirmar que GRAPH/FLOW/CONTEXT ainda mostram "gemma-4-31b-it"
# [ ] Capital inicial: MÁXIMO R$ 5.000 (não o capital simulado)
# [ ] Contratos: 1 (hard lock nos primeiros 3 meses)
# [ ] Kill switch manual no Profit Pro: TESTADO e documentado
# [ ] Plano de emergência: operador sabe fechar posição manualmente

# ══════════════════════════════════════════════════════════════
# ESTRUTURA DE PASTAS v5.2
# ══════════════════════════════════════════════════════════════

# cyber_trade_v52/
# │
# ├── .env                      ← NUNCA versionar (copiar de .env.template)
# ├── .env.template             ← Template seguro para versionar
# ├── .gitignore
# ├── requirements.txt
# ├── main.py                   ← Ponto de entrada
# ├── guard.py                  ← Iniciar PRIMEIRO (processo separado)
# │
# ├── infrastructure/
# │   ├── llm_router.py         ← ★ NOVO v5.2: Router + CostMonitor
# │   ├── profit_bridge.py
# │   ├── redis_state.py
# │   ├── database.py
# │   ├── telegram_bot.py
# │   └── sheets_logger.py
# │
# ├── agents/
# │   ├── base_agent.py         ← ★ NOVO v5.2: Herança para todos os agentes
# │   ├── graph_agent.py        ← Herda BaseAgent
# │   ├── flow_agent.py         ← Herda BaseAgent
# │   ├── context_agent.py      ← Herda BaseAgent
# │   ├── cyber_agent.py        ← Herda BaseAgent
# │   └── exec_agent.py         ← Python puro (sem IA)
# │
# ├── learn/
# │   ├── learn_agent.py        ← Herda BaseAgent
# │   ├── learn_optimizer.py
# │   ├── learn_researcher.py
# │   ├── learn_memory.py
# │   └── learn_telegram_handler.py
# │
# ├── tape/
# │   └── tape_reader.py
# │
# ├── skills/
# │   ├── graph_skill.md
# │   ├── flow_skill.md
# │   ├── context_skill.md
# │   ├── cyber_skill.md
# │   └── learn_skill.md
# │
# ├── utils/
# │   ├── indicators.py
# │   ├── risk_manager.py
# │   └── cool_down.py
# │
# ├── logs/
# │   └── cost_today.json       ← Gerado automaticamente
# │
# ├── openclaw.json             ← Configuração do sistema
# ├── cyber_trade.db
# └── learn_memory.db

```
