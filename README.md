# Exercício 3.1 — Service Blueprint AS-IS de um Serviço Público

**Aluno:** Edvard Rodrigo Sousa Correa
**Disciplina:** IDP-TD 2026
**Serviço escolhido:** Primeiro passaporte comum para brasileiro adulto no Brasil, pelo portal e pelos postos da Polícia Federal

---

O [mapa do exercício 2.1](https://github.com/edvardcorrea/exercicio-21/blob/main/C_mapa_atores.md) destacou a dificuldade de agendar após pagar. Neste exercício, o foco é o serviço atual. As melhorias propostas na entrevista anterior ficam fora da descrição da operação.

**Leitura rápida** — [Blueprint em cinco camadas](C_blueprint_asis.md) · [Diagrama com os caminhos de recuperação](D_diagrama_asis.md)

Pesquisa, revisões e entrevista conduzidas no Codex. As duas auditorias foram realizadas pelo Gemini. A entrevista seguiu o método grill-me, com uma pergunta por rodada.

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt usado para iniciar a deep research que subsidia o blueprint AS-IS

### Parte B — Deep research adversarial (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa original do assistente 1 (como o serviço opera hoje)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria da v1 pelo assistente 2
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão do assistente 1 após audit_v1
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria (sobre a v2) pelo assistente 2
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final do assistente 1 após audit_v2

### Parte C — Service Blueprint AS-IS via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcript integral da sessão `/grill-me`
- [C_blueprint_asis.md](C_blueprint_asis.md) — Service Blueprint **AS-IS** elaborado conceitualmente (camadas + linhas + fail points)

### Parte D — Diagrama
- [D_diagrama_asis.md](D_diagrama_asis.md) — diagrama da jornada a partir dos itens da Parte C (mermaid)

---

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `3.1`)

Para validar localmente:

```bash
autograde validar 3.1
```
