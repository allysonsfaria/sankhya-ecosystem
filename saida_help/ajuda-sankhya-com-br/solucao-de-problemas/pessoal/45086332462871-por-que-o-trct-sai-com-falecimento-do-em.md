---
id: "45086332462871"
titulo: "Por que o TRCT sai com falecimento do empregador em vez de falecimento do empregado?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45086332462871-Por-que-o-TRCT-sai-com-falecimento-do-empregador-em-vez-de-falecimento-do-empregado"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-17T15:45:06Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o TRCT sai com falecimento do empregador em vez de falecimento do empregado?

Por que o TRCT apresenta o motivo de falecimento do empregador se o aviso prévio está preenchido com falecimento do empregado?

Quando o motivo de desligamento no **"Aviso Prévio"** (Pessoal+ » Cadastros » Aviso Prévio) está correto, mas o Termo de Rescisão do Contrato de Trabalho (TRCT) sai com **falecimento do empregador**, a causa mais provável está no cadastro do motivo de afastamento. O campo **"Código homologonet"** do motivo **falecimento**, na tela **"Código de afastamento"** (INSERIR CAMINHO DA TELA), pode estar preenchido com a informação incorreta. Nesse caso, o sistema leva o dado indevido para o TRCT e para o eSocial, mesmo com o aviso prévio correto.

### Como corrigir o motivo de falecimento no TRCT

Corrija o campo **"Código homologonet"** no cadastro do código de afastamento e emita o TRCT novamente.

**(1)** Acesse a tela **"Código de afastamento"** (Pessoal+ » Cadastros » Código de Afastamento) e localize o motivo **falecimento** utilizado no desligamento.

**(2)** Confira o campo **"Código homologonet"**. Se ele estiver com a informação incorreta, preencha-o com **Rescisão do contrato de trabalho por falecimento do empregado**.

**(3)** Salve a alteração.

**(4)** Gere novamente o TRCT e confira se o motivo apresentado é **falecimento do empregado**.

### O que verificar antes da correção

Confirme se a divergência está no cadastro do motivo, e não no aviso prévio.

- O motivo de desligamento no **"Aviso Prévio"** pode estar correto e, mesmo assim, o TRCT sair divergente.
- A divergência aparece tanto no PDF do TRCT quanto na informação enviada ao eSocial. Por isso, a correção deve ser feita no cadastro do código de afastamento, que alimenta os dois.
