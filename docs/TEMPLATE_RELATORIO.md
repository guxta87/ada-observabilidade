# Relatório de Entrega — Missão Chapéu Preto vs. Chapéu Azul

## Identificação

- **Nome completo:** Gustavo Duarte Lepesteur da Costa
- **Trilha escolhida (marque com `x`):** `[ ]` Trilha 1 (Offline)  |  `[ ]` Trilha 2 (Docker Local)  |  `[x]` Trilha 3 (Docker + CI)
- **Link da execução verde no GitHub Actions** *(preencher apenas na Trilha 3; nas Trilhas 1 e 2, mantenha `N/A`)*: [Execução 49452489721 aprovada](https://github.com/guxta87/ada-observabilidade/actions/runs/49452489721)

---

## 1. Rodada 1 — O Vazamento Silencioso (Logs & Privacidade)

1. **O que você observou no Loki ao executar o Ataque 1 antes da correção?**
   Logo no primeiro teste, dava para ler o CPF e o `api_token` no log do canal `app`. Os dados eram fictícios, mas apareciam por inteiro. Pelo `trace_id` `0b9b6c1f64a0d75a449753d58d54aa7e`, também dava para encontrar o mesmo pagamento no canal de auditoria.

2. **Qual alteração foi aplicada em `observability/otel-collector-config.yaml`?**
   O `transform/scrub_pii` já estava no arquivo. O que faltava era incluir esse processador no caminho que os logs percorrem até chegar ao Loki. Ele ficou entre o `memory_limiter` e o `batch` no pipeline de logs.

3. **Após a correção, o `trace_id` e o canal de auditoria (`channel="audit"`) permaneceram preservados?**
   Sim. No segundo pagamento, o CPF e o token apareceram como `***` no canal `app`. Os dois canais continuaram com o mesmo `trace_id` para esse pagamento (`e887cb8878d90fd1b0ddc0fad6f594cb`). No canal `audit`, a ação `payment_request_dispatched` ficou registrada com o resultado `recorded`.

4. **Qual risco regulatório (LGPD / PCI-DSS Req. 10) essa correção evitou?**
   Antes, bastava abrir o log para investigar um erro e já dava para ver o CPF de alguém e até copiar o token da API. Com a correção, dá para acompanhar o pagamento pelo `trace_id` sem expor esses dados. Isso ajuda a proteger os dados pessoais e mantém o histórico necessário para a auditoria.

---

## 2. Rodada 2 — O Pulo do Portão (Tracing Distribuído & Alerta Imediato)

1. **Consulta TraceQL com prova negativa usada no Tempo para isolar o deploy sem SAST:**
   ```traceql
   { name = "security.sast_scan" } !~ { resource.service.name = "esteira-cicd" && name = "deploy.production" }
   ```

2. **`trace_id` infrator localizado na execução do Ataque 2:**
   `77e3f46aab9c6183c0eba04376749781`. Esse foi o deploy que pulou o SAST. A consulta no Tempo deixou de fora a execução normal (`2561b970d2365f3bd97d3a3b5e90f797`), porque nela a etapa `security.sast_scan` foi executada.

3. **Quais valores foram corrigidos em `observability/alert-rules.yml` e por que alertas de compliance usam `for: 0m`?**
   A regra passou de `> 50` para `> 0` e de `for: 60m` para `for: 0m`. Um único deploy sem SAST já é motivo para investigar. Por isso, assim que o Prometheus detecta o desvio, o alerta pode disparar sem esperar mais uma hora. No teste, ele passou de `inactive` para `firing`. Mesmo que o próximo deploy saia certo, o anterior ainda conta na janela de cinco minutos.

---

## 3. Rodada 3 — O Artefato Sem Etiqueta de Origem (Supply Chain & SBOM)

1. **Qual alteração foi aplicada em `politicas/sbom_policy.rego` e qual mensagem apareceu ao repetir o Ataque 3?**
   No primeiro teste (`7a7f5c23404e58ce197aafd1cf430e3d`), o pacote passou mesmo sem SBOM. A única mudança na política foi trocar `require_sbom := false` por `require_sbom := true`. Ao repetir o teste (`ee8e832160ca60a0ebd49acdd9a59feb`), apareceu a mensagem “BLOQUEIO DE COMPLIANCE: Artefato rejeitado por ausência de SBOM válido.” A resposta veio com `blocked: true` e a esteira parou antes de `deploy.production`.

2. **Por que exigir um SBOM ("tabela nutricional" do software) antes do deploy reduz riscos na cadeia de suprimentos?**
   O SBOM é uma lista das bibliotecas e de outros componentes usados no pacote, com as versões de cada um. Se amanhã descobrirem uma falha em uma versão de uma biblioteca, dá para consultar essa lista e descobrir quais pacotes precisam de revisão. Neste laboratório, o OPA só verifica se a esteira informou que o SBOM existe. Conferir se a lista está completa seria outro passo.

---

## 4. Tabela de Mapeamento Regulatório e Dossiê

| Controle Técnico Implementado | Norma / Regulação Associada | Evidência Gerada na Sua Entrega |
| :--- | :--- | :--- |
| Mascaramento de CPF e chave de API no Collector | LGPD e PCI-DSS Req. 10 | Comparação dos dois pagamentos no Loki, seção 1. CPF e token mascarados com correlação preservada. |
| Detecção de pulo de etapa (`!~`) e alerta imediato (`for: 0m`) | Resolução CMN 4.893 e ISO/IEC 27001 | Consulta TraceQL e identificador do deploy na seção 2. Estado do alerta no dossiê. |
| Bloqueio automático de artefato sem SBOM em Rego v1 | Supply Chain / CMN 4.893 / ISO/IEC 27001 | Decisões do OPA antes e depois da mudança, seção 3. O segundo pacote não chegou ao deploy. |
| Consolidação em `dist/dossie_compliance.json` + `dist/MANIFEST.sha256` | Cadeia de Custódia e Auditoria Contínua | Quatro hashes SHA-256 conferidos pelo selfcheck, cobrindo o dossiê e os três arquivos de controle. |

---

## 5. Checklist Final Antes de Enviar o `.zip`

- `[x]` `observability/otel-collector-config.yaml` corrigido
- `[x]` `observability/alert-rules.yml` corrigido
- `[x]` `politicas/sbom_policy.rego` corrigido
- `[x]` `dist/dossie_compliance.json` e `dist/MANIFEST.sha256` gerados por `python politicas/gerar_dossie.py`
- `[x]` `python selfcheck.py --trilha 3` executado com sucesso e `resumo_entrega.txt` incluído
