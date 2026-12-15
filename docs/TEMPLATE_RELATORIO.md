# Relatório de Entrega — Missão Chapéu Preto vs. Chapéu Azul

## Identificação

- **Nome completo:** Gustavo Duarte Lepesteur da Costa
- **Trilha escolhida (marque com `x`):** `[ ]` Trilha 1 (Offline)  |  `[ ]` Trilha 2 (Docker Local)  |  `[x]` Trilha 3 (Docker + CI)
- **Link da execução verde no GitHub Actions** *(preencher apenas na Trilha 3; nas Trilhas 1 e 2, mantenha `N/A`)*: [Execução 49452489721 aprovada](https://github.com/guxta87/ada-observabilidade/actions/runs/49452489721)

---

## 1. Rodada 1 — O Vazamento Silencioso (Logs & Privacidade)

1. **O que você observou no Loki ao executar o Ataque 1 antes da correção?**
   No Loki, consultei os registros do pagamento de teste pelo trace_id `0b9b6c1f64a0d75a449753d58d54aa7e`. No canal `app`, o CPF e o token fictícios estavam legíveis no corpo JSON. O registro de auditoria usava o mesmo identificador.

2. **Qual alteração foi aplicada em `observability/otel-collector-config.yaml`?**
   Conectei o processador `transform/scrub_pii` entre `memory_limiter` e `batch` no pipeline de logs. As regras já existiam, mas os registros não passavam por elas. Agora o Collector mascara o corpo e os atributos operacionais antes de exportá-los ao Loki.

3. **Após a correção, o `trace_id` e o canal de auditoria (`channel="audit"`) permaneceram preservados?**
   Sim. No novo pagamento, o Loki retornou `cpf` e `api_token` como `***`. Tanto o registro operacional quanto o de auditoria conservaram o identificador `e887cb8878d90fd1b0ddc0fad6f594cb`. O canal `audit` registrou a ação `payment_request_dispatched` com resultado `recorded`. A mudança vale para novos eventos.

4. **Qual risco regulatório (LGPD / PCI-DSS Req. 10) essa correção evitou?**
   Quem consulta logs para investigar uma falha poderia copiar dados pessoais ou reutilizar uma credencial exposta. Mascarar esses campos reduz a exposição e manter a correlação permite reconstruir o evento para auditoria. Isso apoia os controles de privacidade e rastreabilidade estudados no projeto.

---

## 2. Rodada 2 — O Pulo do Portão (Tracing Distribuído & Alerta Imediato)

1. **Consulta TraceQL com prova negativa usada no Tempo para isolar o deploy sem SAST:**
   ```traceql
   { name = "security.sast_scan" } !~ { resource.service.name = "esteira-cicd" && name = "deploy.production" }
   ```

2. **`trace_id` infrator localizado na execução do Ataque 2:**
   `77e3f46aab9c6183c0eba04376749781`. O Tempo encontrou o deploy sem a etapa irmã `security.sast_scan`. A execução normal `2561b970d2365f3bd97d3a3b5e90f797` continha essa etapa e ficou fora do resultado.

3. **Quais valores foram corrigidos em `observability/alert-rules.yml` e por que alertas de compliance usam `for: 0m`?**
   O limiar passou de `> 50` para `> 0` e a espera de `60m` para `0m`. Um único deploy sem SAST já exige investigação. O alerta passou de `inactive` para `firing` após a coleta e a avaliação da regra. A janela de cinco minutos mede o aumento do contador. Um deploy normal posterior não apaga o desvio dessa janela.

---

## 3. Rodada 3 — O Artefato Sem Etiqueta de Origem (Supply Chain & SBOM)

1. **Qual alteração foi aplicada em `politicas/sbom_policy.rego` e qual mensagem apareceu ao repetir o Ataque 3?**
   Com `require_sbom := false`, o pacote sem inventário chegou ao deploy (`7a7f5c23404e58ce197aafd1cf430e3d`). Ativei `require_sbom := true`. Na repetição (`ee8e832160ca60a0ebd49acdd9a59feb`), o OPA retornou “BLOQUEIO DE COMPLIANCE: Artefato rejeitado por ausência de SBOM válido.” e a aplicação registrou `blocked: true` sem executar `deploy.production`.

2. **Por que exigir um SBOM ("tabela nutricional" do software) antes do deploy reduz riscos na cadeia de suprimentos?**
   O SBOM identifica os componentes e suas versões. Se surgir uma vulnerabilidade em uma biblioteca, o inventário ajuda a localizar as entregas afetadas. A regra deste laboratório verifica a presença declarada do SBOM. A completude e a autenticidade do documento exigem verificações adicionais.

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
