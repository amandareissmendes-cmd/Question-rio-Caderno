# Questionário do Caderno de Dinâmicas: o que falta vocês responderem

Responda aqui mesmo, embaixo de cada pergunta, com as suas palavras. Pode ser curto. "Não sei
explicar ainda" também vale como resposta. Depois eu passo tudo para as fichas em `docs/caderno/`.

Este arquivo fica fora do Git.

---

## PARTE DA AMANDA

### A. Ficha 2: radar de domínio técnico (`docs/caderno/ficha-02-radar.md`)

Dê uma nota de 0 a 3 para cada tema e diga por quê, em 1 ou 2 frases.

| Nota | Significa |
|---|---|
| 0 | Não consigo explicar |
| 1 | Explico com ajuda |
| 2 | Uso no projeto |
| 3 | Uso no projeto e justifico, citando autor e evidência |

**A1. Método e processo.** O projeto usa o modelo híbrido: marcos e plano (I1, I2, I3, defesa),
quadro Kanban e releases. Está em `docs/gestao/modelo-de-desenvolvimento.md`.
Você conseguiria explicar por que é híbrido, e não só ágil ou só plano?
- Nota: 2
- Por quê: Consigo explicar o modelo híbrido, que combina planejamento e prazos definidos com práticas ágeis, como o Kanban.

**A2. Requisitos e rastreabilidade.** Histórias de usuário com prioridade MoSCoW e a matriz que
liga requisito, código e teste.
Você conseguiria mostrar como um requisito chega até o teste que o protege?
- Nota: 2
- Por quê: Consigo explicar a priorização dos requisitos pelo MoSCoW e a relação entre requisitos, código e testes.

**A3. Projeto e arquitetura.** React + Flask + IA em 2 etapas (ADR-001 e ADR-002). Você decidiu o
encaixe da máquina (issue #42).
Você conseguiria explicar como as partes do sistema conversam?
- Nota: 0
- Por quê: Ainda não tenho domínio suficiente sobre a arquitetura do sistema e o funcionamento da IA.

**A4. Implementação e Git.** Branches `develop` e `main`, commits, PRs. Você já tem commits e abriu
o PR #59.
Você sabe explicar o caminho de uma mudança até a `main`?
- Nota: 1
- Por quê: Entendo o funcionamento das branches, commits e pull requests e já utilizei essas ferramentas no projeto.

**A5. Qualidade e testes.** pytest, Vitest, pipeline no GitHub Actions, defeitos como issues (#61 a
#65).
Você sabe explicar o que um teste automático protege e onde ele roda?
- Nota: 2
- Por quê: Entendo a função dos testes automatizados e das heurísticas de Nielsen na qualidade do software.

**A6. Ambiente e integração contínua.** `requirements.txt`, `Dockerfile` (seu commit), pipeline.
Você sabe explicar para que serve o Docker no projeto?
- Nota: 0
- Por quê: Não sei.

**A7. Síntese**
- Em que tema você se sente mais segura? Que prova você mostraria?
- Qual tema você precisa estudar mais até 07/12?
- O que você vai fazer para melhorar nesse tema, e até quando?

---Tema em que me sinto mais segura: qualidade e testes, principalmente as heurísticas de Nielsen. Posso apresentar a avaliação de usabilidade do site, após documentá-la.

Tema que preciso estudar mais: projeto e arquitetura.

Plano de melhoria: revisar o funcionamento e a comunicação entre os componentes do sistema até 06/12.

### B. Ficha 9: acordo da dupla (`docs/caderno/ficha-09-acordo.md`)

**B1. Tarefas.** Marque com X as que você vai fazer e apague as que não vai:
- [ ] Testar o site, no computador e no celular, e registrar defeitos como issues (#25)
- [ ] Avaliar as heurísticas de Nielsen (#46)
- [ ] Parte dos slides (#32). Qual parte?
- [ ] Ensaios da apresentação (#34)
- [ ] Estudo do projeto inteiro para a arguição (#33)
- [ ] Outra:

**B2. Como vocês vão se acompanhar?** Por exemplo: chamada rápida, mensagem, revisar o PR um do
outro. Quando?

**B3. Onde ficam as decisões?** A proposta é: mudanças grandes no A10, decisões de tarefa como
comentário na issue. Concorda? Quer mudar algo?

**B4. Se algo atrasar ou der errado**, o que vocês fazem? Por exemplo: avisar no mesmo dia, cortar
o que for menos importante, avisar o professor.

---

### C. Ficha 4: teste de retomada (`docs/caderno/ficha-04-sustentacao.md`)

**C1.** Você topa fazer o teste de "outra pessoa assume o projeto"? É seguir o README do zero,
num computador limpo ou numa pasta nova, e anotar onde travou. Se sim, quando?

---

## PARTE DO RONALD

### D. Ficha 2: radar dele (`docs/caderno/ficha-02-radar.md`)

Já há uma proposta, tirada das evidências do repositório. Ele confere cada nota e corrige o que não
achar justo:

| Tema | Proposta | Confirma ou muda? |
|---|---|---|
| Método e processo | 2 | |
| Requisitos e rastreabilidade | 3 | |
| Projeto e arquitetura | 3 | |
| Implementação e Git | 2 | |
| Qualidade e testes | 2 | |
| Ambiente e integração contínua | 2 | |

**D1. Síntese:** concorda que o ponto mais forte é requisitos e rastreabilidade e que o
prioritário é publicar e versionar? Se não, qual é?

### E. Ficha 5: leitura orientada (`docs/caderno/ficha-05-leitura.md`)

**E1.** Leia a ficha. Ela liga o ADR-002 (IA em 2 etapas) a Sommerville, cap. 6. Reescreva com as
suas palavras, em 2 ou 3 frases, o campo **"Conceito com minhas palavras"**: o que é projetar a
arquitetura antes de escolher a técnica, e como isso aparece na decisão da IA em 2 etapas.

### F. Ficha 9: acordo (`docs/caderno/ficha-09-acordo.md`)

**F1.** Confirma as tarefas dele: publicação (#28), release (#29), retomada (#30), indicadores
(#31) e Caderno?

**F2.** Responde B2, B3 e B4 junto com a Amanda.

---

## DECISÕES DOS DOIS

**G1. Hospedagem (Ficha 8):** pagar 1 mês do PRO do Hugging Face (US$ 9) ou rodar no PC do Ronald
com um link `https` pelo Cloudflare, ligado só nos testes e na defesa?

**G2. Neon (#52):** cortar? O site funciona com o SQLite.

**G3. Simulador:** manter "em vouchers gastos no próprio local" ou trocar por "em vouchers para
gastar no próprio local"?

**G4. Datas (Ficha 10):** confirmam publicar até 29/11 e fazer a release até 04/12?
