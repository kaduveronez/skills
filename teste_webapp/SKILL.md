---
name: teste-webapp
description: "Testa aplicações web locais com Playwright em Python: verifica o frontend, debuga a UI, captura screenshots e lê logs do navegador, com o padrão reconhecimento-depois-ação, a partir da skill webapp-testing da Anthropic."
---

# Teste de Web App com Playwright

## Quando usar

- Use esta skill quando o usuário pedir para testar uma aplicação web local com Playwright — verificar o funcionamento do frontend, debugar o comportamento da UI, capturar screenshots do navegador ou ver os logs do navegador.
- Use esta skill quando o usuário pedir para interagir com um app web local e confirmar que algo funciona de verdade, em vez de só ler o código.

## O método

Escreva scripts nativos de Playwright em Python.

**Scripts ajudantes disponíveis** (no diretório da skill original):

- `scripts/with_server.py` — gerencia o ciclo de vida do servidor (suporta vários servidores).

**Rode os scripts com `--help` primeiro** para ver o uso. Não leia o fonte até tentar rodar o script e descobrir que uma solução personalizada é absolutamente necessária — os scripts podem ser grandes e poluir a janela de contexto. Eles existem para serem chamados direto, como caixas-pretas, não para serem ingeridos.

## Árvore de decisão

```
Tarefa do usuário → É HTML estático?
    ├─ Sim → Leia o HTML direto para identificar os seletores
    │         ├─ Sucesso → Escreva o script Playwright com esses seletores
    │         └─ Falha/Incompleto → Trate como dinâmico (abaixo)
    │
    └─ Não (app dinâmico) → O servidor já está rodando?
        ├─ Não → Rode: python scripts/with_server.py --help
        │        Depois use o ajudante + escreva um script Playwright simplificado
        │
        └─ Sim → Reconhecimento-depois-ação:
            1. Navegue e espere networkidle
            2. Tire screenshot ou inspecione o DOM
            3. Identifique os seletores a partir do estado renderizado
            4. Execute as ações com os seletores descobertos
```

## Usando o with_server.py

**Um servidor:**

```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python sua_automacao.py
```

**Vários servidores (ex.: backend + frontend):**

```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python sua_automacao.py
```

O script de automação inclui só a lógica do Playwright — os servidores são gerenciados automaticamente:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)  # Sempre headless
    page = browser.new_page()
    page.goto('http://localhost:5173')  # Servidor já rodando e pronto
    page.wait_for_load_state('networkidle')  # CRÍTICO: esperar o JS executar
    # ... sua lógica de automação
    browser.close()
```

## Padrão reconhecimento-depois-ação

1. **Inspecione o DOM renderizado:** screenshot de página inteira, conteúdo da página, lista de botões.
2. **Identifique os seletores** a partir dos resultados da inspeção.
3. **Execute as ações** com os seletores descobertos.

## Erro comum

- ❌ **Não** inspecione o DOM antes de esperar `networkidle` em apps dinâmicos.
- ✅ **Espere** `page.wait_for_load_state('networkidle')` antes da inspeção.

## Boas práticas

- **Use os scripts prontos como caixas-pretas** — antes de escrever uma solução própria, veja se um dos scripts em `scripts/` resolve o fluxo. Eles lidam com fluxos comuns e complexos sem bagunçar a janela de contexto. Use `--help` e invoque direto.
- Use `sync_playwright()` para scripts síncronos.
- Sempre feche o navegador ao terminar.
- Use seletores descritivos: `text=`, `role=`, seletores CSS ou IDs.
- Adicione esperas adequadas: `page.wait_for_selector()` ou `page.wait_for_timeout()`.

## Arquivos de referência da skill original

- `examples/` — exemplos dos padrões comuns: descoberta de elementos (`element_discovery.py`), automação de HTML estático (`static_html_automation.py`) e captura de logs do console (`console_logging.py`).

## Skills relacionadas

- `web_design_guidelines` — auditoria de interface contra as Web Interface Guidelines (acessibilidade, usabilidade, boas práticas).

## Fonte

Skill `webapp-testing` de `anthropics/skills` — https://github.com/anthropics/skills/tree/main/skills/webapp-testing (licença Apache 2.0, arquivo LICENSE.txt no repositório). Esta skill é uma síntese da SKILL.md original; os scripts (`scripts/`) e exemplos (`examples/`) estão no repositório fonte.
