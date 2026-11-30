---
id: "45025266673047"
titulo: "Evento S-2501 do eSocial não é gerado após o cadastro do processo trabalhista: entenda o motivo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45025266673047-Evento-S-2501-do-eSocial-n%C3%A3o-%C3%A9-gerado-ap%C3%B3s-o-cadastro-do-processo-trabalhista-entenda-o-motivo"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-27T18:48:35Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento S-2501 do eSocial não é gerado após o cadastro do processo trabalhista: entenda o motivo

Por que o evento S-2501 não é gerado após o cadastro de um processo trabalhista?

O cadastro do processo trabalhista não gera o **S-2501** por si só. O evento **S-2501** informa os valores de **contribuições previdenciárias (INSS)** e de **Imposto de Renda Retido na Fonte (IRRF)** decorrentes de decisões ou acordos firmados em processos trabalhistas. Ele só é exigido quando o processo tem valores sujeitos a essas incidências. As informações do processo, dos vínculos e das bases de FGTS são declaradas no evento **S-2500**.

### Diferença entre os eventos S-2500 e S-2501

O S-2500 declara os dados do processo. O S-2501 informa as contribuições e o IRRF.

- **S-2500 (Processo Trabalhista):** informa os dados do processo trabalhista, os vínculos e as bases de FGTS. É o evento relacionado ao cadastro do processo na tela **"Processo Trabalhista"** (Pessoal+ » Rotinas Folha » Processo Trabalhista).
- **S-2501 (Informações de Contribuições Previdenciárias e IRRF decorrentes de Processo Trabalhista):** complementa o S-2500 e informa os valores de **INSS** e **IRRF** decorrentes da decisão ou do acordo.

### Quando o evento S-2501 é obrigatório

O envio é obrigatório apenas quando há valores sujeitos a INSS ou IRRF.

O envio do S-2501 é **obrigatório quando houver valores sujeitos à incidência de INSS e/ou IRRF** decorrentes do processo trabalhista, observadas as regras de obrigatoriedade do eSocial. Se o processo cadastrado não tem valores com essas incidências, o S-2501 não é exigido e, portanto, não é gerado.

### Verbas com incidências fiscais

Verbas sem incidências fiscais configuradas impedem o cadastro para o S-2501.

Para que o S-2501 trate os valores tributáveis do processo, as rubricas das verbas precisam ter as **"Incidências Fiscais"** configuradas corretamente (**"INSS"**, **"FGTS"** e **"Imposto de Renda"**). Confira essa configuração na tela **"Eventos"** (Pessoal+ » Cadastros » Eventos). Sem ela, o sistema pode impedir o cadastro das verbas para esse evento.

Se houver dúvidas sobre o envio do S-2500, consulte também o artigo **"Como gerar e enviar os eventos S2500 e S2501"** na Central de Ajuda.
