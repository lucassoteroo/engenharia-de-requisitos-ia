# Sistema de Gestão de Eventos (Eventus) — Engenharia de Requisitos

Repositório destinado à documentação e especificação dos requisitos do Sistema de Gestão de Eventos da empresa Eventus, elaborado utilizando suporte de Inteligência Artificial Generativa.

## Estrutura do Repositório

- `analise/`: Contém o levantamento detalhado de requisitos funcionais, não funcionais, regras de negócio e pontos pendentes de definição.
- `especificacao/`: Contém os artefatos selecionados para a modelagem detalhada das soluções (Histórias de Usuário e Casos de Uso).

## Reflexão sobre o Uso da Inteligência Artificial (GenAI)

**Ferramenta Utilizada:**

- Gemini.

**Apoio nas Etapas da Atividade:**
A IA atuou como um acelerador analítico no processamento das transcrições de entrevistas e no cenário do projeto. O modelo ajudou a decupar o texto corrido, categorizando os dados rapidamente em Requisitos Funcionais, Requisitos Não Funcionais e Regras de Negócio. Além disso, a IA desempenhou um papel investigativo, apontando lacunas, ambiguidades e fluxos não previstos (como conflitos de horário e regras de expiração de pagamento) que precisam ser esclarecidos com os _stakeholders_.

**Sugestões Aceitas:**

- Adoção de **Histórias de Usuário (User Stories)** para compor o backlog de desenvolvimento.
- Utilização de **Casos de Uso (UML)** para mapeamento estrutural.

**Sugestões Descartadas ou Modificadas:**

- **Documento de Visão:** A sugestão inicial de criar um Documento de Visão tradicional foi descartada. A justificativa é que o contexto do projeto e o problema a ser resolvido já estavam muito bem delimitados no material de elicitação, tornando este artefato redundante e burocrático para esta etapa.
- **Matriz de Rastreabilidade Complexa:** Descartada para evitar _overhead_ documental prematuro. Optou-se por focar na agilidade das histórias de usuário.

**Justificativa dos Artefatos Escolhidos:**
As **Histórias de Usuário** foram consideradas o artefato mais adequado pois traduzem perfeitamente o formato da elicitação (baseado em necessidades expressas pelos usuários nas entrevistas), garantindo que o desenvolvimento seja guiado pelo valor entregue a cada _stakeholder_.
Já os **Casos de Uso** foram selecionados para complementar as histórias, pois fornecem uma visão sistêmica clara e definem rigorosamente as interações e fronteiras de cada ator (Participante, Organizador, Financeiro) com o sistema, o que é vital para fluxos sensíveis como pagamentos e cancelamentos.
