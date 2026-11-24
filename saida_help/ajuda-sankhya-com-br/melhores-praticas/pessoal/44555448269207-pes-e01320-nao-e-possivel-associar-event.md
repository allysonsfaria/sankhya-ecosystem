---
id: "44555448269207"
titulo: "[PES_E01320] Não é possível associar evento desconto de pensão origem para movimentação pois NÃO EXISTE Responsável Recebimento da Pensão para o dependente"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44555448269207--PES-E01320-N%C3%A3o-%C3%A9-poss%C3%ADvel-associar-evento-desconto-de-pens%C3%A3o-origem-para-movimenta%C3%A7%C3%A3o-pois-N%C3%83O-EXISTE-Respons%C3%A1vel-Recebimento-da-Pens%C3%A3o-para-o-dependente"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-10-27T19:07:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS", "KCS OUT_26"]
---

# [PES_E01320] Não é possível associar evento desconto de pensão origem para movimentação pois NÃO EXISTE Responsável Recebimento da Pensão para o dependente

### Erro PES\_E01320 ao salvar alteração no cadastro de dependente pensionista

**Mensagem**

[PES\_E01320] Não é possível associar evento desconto de pensão origem para movimentação pois NÃO EXISTE Responsável Recebimento da Pensão para o dependente -> CODEMP: x | CODFUNC: x | Res.Receb.Pensão: null

**Situação**

A mensagem é apresentada ao **salvar uma alteração** no cadastro de um dependente de um funcionário. O dependente está cadastrado como **pensionista**, mas não há um parceiro responsável pelo recebimento da pensão vinculado ao seu cadastro.

**Solução**

**(1)** Acesse a tela **"Parceiros"** (Configurações » Cadastros » Parceiros) e cadastre o **responsável pelo recebimento da pensão** (ex.: a mãe do dependente), caso ele ainda não esteja cadastrado.

**(2)** Acesse o cadastro do dependente pensionista (Pessoal+ » Cadastros » Configuração Funcionários) e vincule o parceiro cadastrado ao campo **"Parceiro Responsável pelo recebimento da Pensão"**.

**(3)** Salve as alterações do cadastro do dependente. O sistema deve salvar sem apresentar o erro.

**Causa**

O dependente está cadastrado como pensionista, mas **não possui parceiro responsável pelo recebimento da pensão** vinculado ao cadastro. Sem esse vínculo, o campo **"Res.Receb.Pensão"** fica nulo e o sistema não consegue associar o evento de desconto de pensão de origem à movimentação.
