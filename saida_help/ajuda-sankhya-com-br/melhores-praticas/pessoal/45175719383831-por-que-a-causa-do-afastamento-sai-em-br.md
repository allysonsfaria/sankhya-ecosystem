---
id: "45175719383831"
titulo: "Por que a Causa do Afastamento sai em branco no TRCT e como \"null\" no Termo de Quitação?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175719383831-Por-que-a-Causa-do-Afastamento-sai-em-branco-no-TRCT-e-como-null-no-Termo-de-Quita%C3%A7%C3%A3o"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-24T14:21:01Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Por que a Causa do Afastamento sai em branco no TRCT e como "null" no Termo de Quitação?

Como corrigir os campos 22 e 27 do TRCT e do Termo de Quitação que saem sem preenchimento?

Os campos **22 (Causa do Afastamento)** e **27 (Cód. Afastamento)** saem **em branco** no TRCT e como **"null"** no Termo de Quitação quando o campo **"Código HomologNet"** não está preenchido no cadastro do código de afastamento usado na rescisão. Essas informações são buscadas nesse campo. Sem ele, os documentos não apresentam a causa do afastamento.

### Como preencher o Código HomologNet

Identifique o código de afastamento da rescisão e preencha o campo.

**(1)** Abra o **"Aviso Prévio"** (Pessoal+ » Cadastros » Aviso Prévio) do colaborador desligado e verifique o **"Tipo de Rescisão"** utilizado.

**(2)** Acesse a tela **"Tipo de Rescisão"** (Pessoal+ » Cadastros » Tipo de Rescisão) e veja qual **código de afastamento** está vinculado a esse tipo.

**(3)** Acesse a tela **"Código de Afastamento"** (Pessoal+ » Cadastros » Código de Afastamento) e abra o código identificado no passo anterior.

- Preencha o campo **"Código HomologNet"** com a opção correspondente ao desligamento. Por exemplo, para uma rescisão por **iniciativa da empresa** (Quebra de Contrato - Iniciativa da Empresa), informe **RA2 (Rescisão antecipada, pelo empregador)**.
- Salve a alteração.

**(4)** Emita novamente o **TRCT** e o **Termo de Quitação** e confira se a causa do afastamento aparece nos campos **22** e **27**.

### Atenção ao valor informado no Código HomologNet

Escolha a opção que corresponda ao motivo real do desligamento.

O campo **"Código HomologNet"** define a informação exibida nos documentos de rescisão. Se estiver preenchido com uma opção que não corresponde ao desligamento, o TRCT apresenta um motivo divergente do informado no **"Aviso Prévio"**, mesmo com o aviso correto. Confirme também que o código de afastamento vinculado ao **"Tipo de Rescisão"** é o adequado ao tipo de desligamento processado.
