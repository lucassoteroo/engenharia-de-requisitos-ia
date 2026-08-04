# Artefato: Casos de Uso (UML)

### Justificativa de Escolha

Permite mapear claramente as fronteiras do sistema e como cada ator (Participante, Organizador, Financeiro, Palestrante) interage com os módulos principais.

---

### Caso de Uso 01: Efetuar Inscrição no Evento

- **Ator Principal:** Participante
- **Atores Secundários:** Sistema Financeiro, Notificador de E-mail
- **Pré-condição:** Participante autenticado e com evento selecionado.
- **Fluxo Principal:**
  1. O participante solicita inscrição no evento selecionado.
  2. O sistema verifica a disponibilidade de vagas.
  3. O sistema redireciona para a etapa de pagamento (se pago) ou confirma a inscrição (se gratuito).
  4. O sistema gera a confirmação e envia o comprovante de inscrição por e-mail.
- **Fluxos Alternativos:**
  - **2a. Evento sem Vagas:** O sistema oferece a opção de entrar na lista de espera.
  - **3a. Pagamento Pendente:** O sistema marca a vaga como provisória aguardando o processamento da Equipe Financeira.
