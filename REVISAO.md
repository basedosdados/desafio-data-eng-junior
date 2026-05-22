# Guia de revisão — Desafio Engenheiro(a) de Dados Júnior

Checklist para a equipe avaliar as entregas do [desafio](README.md). Use uma cópia deste arquivo por candidato (ou um issue/PR com este conteúdo) e preencha conforme a revisão.

- **Candidato(a):**
- **Repositório:**
- **Revisor(a):**
- **Data da revisão:**
- **Tempo de execução até reproduzir localmente:**

---

## 0. Reprodutibilidade (gate)

Se qualquer item aqui falhar, **pare a revisão** e devolva pedindo ajustes — não dá para avaliar o que não roda.

- [ ] README da solução tem instruções claras de setup (deps, variáveis de ambiente, credenciais).
- [ ] Subo o ambiente sem editar código (Docker Compose, `uv sync`, `make`, etc.).
- [ ] Consigo apontar para um bucket (GCS ou MinIO/S3) sem hack manual.
- [ ] O flow Prefect 3 roda fim-a-fim em uma execução local.
- [ ] `.env.example` (ou equivalente) presente; **nenhuma credencial commitada**.

**Veredito reprodutibilidade:** ☐ passa ☐ devolver

---

## 1. Aderência ao Manual de estilo

Referência: <https://basedosdados.org/docs/style_data>.

- [ ] **Dataset** segue `<pais>_<orgao>_<nome>` (esperado: `br_mma_unidades_conservacao` ou variante justificada).
- [ ] **Nome da tabela** em snake_case, sem plural desnecessário, sem prefixo de dataset.
- [ ] **Colunas** em snake_case, sem acentos, sem abreviações ambíguas.
- [ ] **Tipos** corretos no warehouse (`DATE` para data, `INT64`/`FLOAT64` para numéricos, `STRING` para texto/códigos com zeros à esquerda).
- [ ] **`id_municipio`** presente, com 7 dígitos (IBGE), derivada de junção com `br_bd_diretorios_brasil.municipio`.
- [ ] Estratégia documentada para UCs **multi-município** e UCs **marinhas / sem município**.
- [ ] Diretório do dbt segue `models/<dataset>/<dataset>__<tabela>.sql`.
- [ ] `schema.yml` com `description` em cada coluna (não vazias, não copy-paste do nome).

**Notas:**

---

## 2. Fluxo da BD (dev → gate → prod)

Referência: [Fluxo de dados e infraestrutura](https://basedosdados.github.io/manual-equipe-dados/onboarding/fluxo-de-dados-e-infraestrutura/).

- [ ] Existe separação **dev vs prod** (dois projetos BQ, dois schemas, ou equivalente).
- [ ] Dados tratados sobem para o bucket **antes** da materialização dbt.
- [ ] Tabela externa em `<dataset>_staging` apontando para o bucket.
- [ ] `dbt run` + `dbt test` em **target=dev** rodam antes da promoção.
- [ ] **Falha em teste dbt aborta** a promoção para prod (gate de qualidade real, não cosmético).
- [ ] `dbt run` em **target=prod** só roda se o gate passou.

**Notas:**

---

## 3. Pipeline (Prefect 3)

- [ ] Flow encadeia: extração → tratamento → upload → `dbt run` → `dbt test` → promoção.
- [ ] Schedule configurado (e demonstrável).
- [ ] Rodar a pipeline **duas vezes seguidas** não corrompe a tabela (sem duplicar linhas, sem quebrar).
- [ ] Simular uma mudança na fonte (linha alterada/nova) é refletido na tabela final na próxima execução.
- [ ] Estratégia de atualização (overwrite / incremental / snapshot / merge) **documentada e justificada** no README da solução.
- [ ] Erros tratados em pontos sensíveis (download, parsing, upload) — sem `except: pass` mudo.

**Notas:**

---

## 4. Testes dbt

- [ ] **`unique`** na coluna de ID da unidade de conservação.
- [ ] **`not_null`** na coluna de ID da unidade de conservação.
- [ ] **`not_null`** em `id_municipio` (estratégia para UCs marinhas / sem município documentada).
- [ ] **`relationships`** entre `id_municipio` e `br_bd_diretorios_brasil.municipio`.
- [ ] Testes rodam dentro do flow Prefect (não só localmente).
- [ ] Diferencial: `accepted_values` em categorias de UC / esfera administrativa.
- [ ] Diferencial: testes em ranges de área / datas.

**Notas:**

---

## 5. Qualidade do código

- [ ] Estrutura de pastas legível (extração, transformação, dbt, flow separados).
- [ ] Sem código morto / comentários grandes de "rascunho" / arquivos órfãos.
- [ ] Funções com responsabilidade clara, sem god-functions de 200 linhas.
- [ ] Lint / formatação configurados (ruff, black, etc.) e o repo passa.
- [ ] Type hints usados onde fazem diferença.
- [ ] Dependências fixadas (`uv.lock` / `poetry.lock` / `requirements.txt` com versões).
- [ ] Commits seguindo Conventional Commits.

**Notas:**

---

## 6. Documentação

- [ ] README da solução cobre: setup, execução, decisões de arquitetura, limitações conhecidas.
- [ ] Decisões não-óbvias têm justificativa (escolha de incremental vs overwrite, granularidade da tabela, tratamento de UCs marinhas, etc.).
- [ ] `schema.yml` documenta o que cada coluna **significa**, não só seu tipo.

**Notas:**

---

## 7. Diferenciais (somam, não são obrigatórios)

- [ ] CI no GitHub Actions (lint + `dbt parse` + testes).
- [ ] Testes unitários do código Python de tratamento.
- [ ] Logs estruturados / observabilidade do flow.
- [ ] Atualização de metadados externa (JSON/YAML com `max_date`, cobertura temporal — emulando `update_django_metadata`).
- [ ] Particionamento / clustering pensados para o tamanho da tabela.

**Notas:**

---

## Resumo da avaliação

| Dimensão | Peso sugerido | Nota (0–5) |
| --- | --- | --- |
| Aderência ao manual de estilo | alto | |
| Fidelidade ao fluxo da BD | alto | |
| Pipeline robusta e atualizável | alto | |
| Testes dbt | médio | |
| Qualidade do código | médio | |
| Documentação | médio | |
| Diferenciais | baixo (bônus) | |

**Pontos fortes:**

**Pontos a melhorar:**

**Recomendação final:** ☐ avançar ☐ avançar com ressalvas ☐ não avançar

**Justificativa (2-3 frases):**

---

## Perguntas para a entrevista (se avançar)

Pontos abertos que valem explorar na conversa — o objetivo é entender o raciocínio, não pegar o candidato:

- Por que escolheu essa estratégia de atualização? Como ela se comporta se a fonte triplicar de tamanho?
- Como você representaria UCs marinhas se `id_municipio` é obrigatória?
- O que aconteceria se um teste `unique` começasse a falhar em produção amanhã? Como o flow se comporta?
- Se essa pipeline virasse 50 pipelines parecidas, o que você abstrairia?
- O que você faria diferente com mais tempo?
