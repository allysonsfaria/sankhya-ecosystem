---
id: "43546495645207"
titulo: "S-1210 - Erro 8 - Grupo 'Informação dos beneficiários da pensão alimentícia' deve ser preenchido."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43546495645207-S-1210-Erro-8-Grupo-Informa%C3%A7%C3%A3o-dos-benefici%C3%A1rios-da-pens%C3%A3o-aliment%C3%ADcia-deve-ser-preenchido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-09T12:06:57Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# S-1210 - Erro 8 - Grupo 'Informação dos beneficiários da pensão alimentícia' deve ser preenchido.

**MENSAGEM**

"Erro 8" - Grupo 'Informação dos beneficiários da pensão alimentícia' deve ser preenchido.

**SITUAÇÃO**

O erro ocorre ao tentar enviar o evento **"S-1210"** ao eSocial, quando há desconto de pensão alimentícia para um ou mais dependentes, mas as informações obrigatórias desses beneficiários não estão devidamente cadastradas ou vinculadas no sistema. Isso pode acontecer tanto em folhas normais quanto em folhas de décimo terceiro salário.

**SOLUÇÃO**

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e selecione o colaborador que possui desconto de pensão alimentícia.

**(2)** Na aba **"Dependentes"**, localize o dependente que recebe a pensão e clique no mesmo.

**(3)** Na sub-aba **"Dados da Pensão"**, preencha obrigatoriamente:

- Marque o dependente como **"Pensionista"**;
- Informe o **"Parceiro responsável pelo recebimento da pensão"**;
- Cadastre o(s) evento(s) de desconto de pensão utilizados na folha;
- Se houver mais de um dependente pensionista, cadastre os eventos individualmente para cada um.

![Imagem 1: Se houver mais de um dependente pensionista, cadastre os eventos individualmente para cada um.](https://ajuda.sankhya.com.br/hc/article_attachments/44883461863063)

**(4)** Salve o cadastro do dependente caso haja necessidade de algum ajuste.

**(5)** Acesse a tela **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento) e confira se o evento de desconto de pensão está lançado corretamente para o dependente na referência desejada.

![Imagem 2: (5) Acesse a tela "Lançamento de Movimento" (Pessoal+ » Rotinas Folha » Lançamento de Movimento) e confira se o evento…](https://ajuda.sankhya.com.br/hc/article_attachments/44883492762519)

**Atenção aos campos de Sequência nas telas Lançamento de Movimento e Configuração Funcionário.**

Esse campo identifica a qual dependente a pensão está vinculada. Portanto, a sequência informada no cadastro do dependente deve ser a mesma utilizada no evento de pensão no Lançamento de Movimento, garantindo que o desconto seja associado corretamente ao respectivo dependente.

![Imagem 3: Esse campo identifica a qual dependente a pensão está vinculada. Portanto, a sequência informada no cadastro do…](https://ajuda.sankhya.com.br/hc/article_attachments/44883492763031)![Imagem 4: Esse campo identifica a qual dependente a pensão está vinculada. Portanto, a sequência informada no cadastro do…](https://ajuda.sankhya.com.br/hc/article_attachments/44883461864727)

**(6)** Bloqueie e libere novamente a folha para o envio ao e-social no **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

**(7)** Reenvie o evento **"S-1210"** pela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial).

**Artigo relacionado:**

[**Como cadastrar dependente para pensão alimentícia**](https://ajuda.sankhya.com.br/hc/pt-br/articles/33792842489623-Como-cadastrar-dependente-para-pens%C3%A3o-aliment%C3%ADcia)

**Dicas importantes:**

- Sempre utilize a tela **"Configuração Funcionários"** para cadastrar e vincular informações de pensão, evitando lançamentos manuais apenas pela tela **"Lançamento de Movimento"**.
- O preenchimento do **"Parceiro responsável pelo recebimento da pensão"** é obrigatório para o correto envio ao eSocial. **Informe o parceiro diretamente no cadastro do dependente**, para que o sistema gere os lançamentos de pensão já com o código do parceiro e evite novas inconsistências.
- Certifique-se de que a sequência do dependente está correta no cadastro, lançamento e cálculo da folha.

**CAUSA**

O erro ocorre porque o sistema identificou desconto de pensão alimentícia na folha, mas não encontrou todas as informações obrigatórias do grupo **"penAlim"** para o dependente: falta marcar o dependente como pensionista, informar o parceiro responsável, cadastrar o evento de desconto ou garantir que o dependente está corretamente vinculado e enviado ao eSocial. Outra causa possível é o **movimento do evento de pensão estar sem o código do parceiro**, o que ocorre quando o parceiro não é informado no cadastro do dependente. Sem esses dados, o evento **"S-1210"** não consegue montar o grupo de informações dos beneficiários da pensão alimentícia, gerando o erro 8.
