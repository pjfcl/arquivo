# Arquivo: Silo de Grãos (v0 – v4.0)

**Estado:** Arquivado (desenvolvimento interrompido em 2026)  
**Protocolo:** P.A.R.T.E. — Registo Auto-Etnográfico  
**Período de utilização:** ~2 anos (até dezembro de 2026)

---

## 1. Objetivo e Utilização

O **Silo de Grãos** nasceu como uma interface minimalista *mobile-first* para materializar o papel do *"Utilizador como Sensor"*. Durante cerca de dois anos (2025 e 2026), serviu como contentor temporário client-side (`localStorage`) para captar observações rápidas em estado bruto — na cozinha, no terreno ou no fluxo do quotidiano teórico — antes da sua destilação analítica.

A ferramenta estruturava as notas com carimbo temporal (e, a partir da v3.10, geolocalização) e automatizava a exportação de relatórios compatíveis com os comandos `g:` (grão individual) e `ini:` (colheita total) para processamento posterior.

---

## 2. Motivo da Interrupção

O desenvolvimento do **Silo de Grãos** na sua forma de aplicação HTML estática de navegador foi interrompido por **progressão arquitetural**: o fluxo de trabalho evoluiu para uma **base de dados de notas de campo alojada em servidor privado (`atanor`)**, onde as observações passaram a ser guardadas de forma soberana e durável em ficheiros Markdown (`.md`) com frontmatter YAML, geridas através de scripts CGI (Chez Scheme) e integradas diretamente no ecossistema de investigação e arquivo pessoal.

---

## 3. Estrutura do Arquivo

- `index.html` — Portal navegável do arquivo (histórico, caracterização técnica e inspeção de cada versão).
- `MANIFEST.json` — Metadados estruturados das versões, tamanhos e hashes SHA-256.
- `SHA256SUMS` — Somas de verificação de integridade dos ficheiros HTML originais.
- `versoes/` — Todas as versões preservadas do código HTML (`v0` a `v4.0`), prontas para execução isolada ou inspeção.
- `curadoria/curadoria-original.html` — Ficha curatorial original preservada como documento histórico.

> **Aviso sobre `localStorage`:** Todas as versões partilham a mesma chave `silo_graos` no `localStorage`. Ao abrir versões antigas no mesmo domínio/origem onde existam dados da v4.0, faça primeiro um *Backup JSON*.
