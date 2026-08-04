# Artefato: Histórias de Usuário (User Stories)

### Justificativa de Escolha

O uso de Histórias de Usuário reflete as declarações colhidas diretamente das entrevistas e facilita o detalhamento progressivo com Critérios de Aceite para orientar o time de desenvolvimento.

---

### US01 — Visualização de Eventos

- **Como** participante,
- **Quero** acessar um catálogo centralizado de eventos,
- **Para** escolher as atividades do meu interesse.

**Critérios de Aceite:**

- Exibir informações de data, horário, modalidade (paga/gratuita) e disponibilidade de vagas.
- Indicar status: "Vagas Abertas", "Esgotado" ou "Lista de Espera".

---

### US02 — Inscrição e Lista de Espera

- **Como** participante,
- **Quero** ser incluído na lista de espera caso o evento esteja esgotado,
- **Para** obter uma vaga no caso de desistências.

**Critérios de Aceite:**

- O botão de inscrição deve alterar dinamicamente para "Entrar na Lista de Espera" quando as vagas zerarem.
- Notificar o próximo usuário da fila por e-mail assim que ocorrer um cancelamento.

---

### US03 — Acompanhamento em Tempo Real

- **Como** organizador,
- **Quero** visualizar a lista e quantidade de inscritos em tempo real,
- **Para** realizar o controle operacional e de lotação.

**Critérios de Aceite:**

- Apresentar _dashboard_ com métricas atualizadas sem recarregamento manual da página.
- Diferenciar participantes com inscrições confirmadas daqueles com pagamento pendente.
