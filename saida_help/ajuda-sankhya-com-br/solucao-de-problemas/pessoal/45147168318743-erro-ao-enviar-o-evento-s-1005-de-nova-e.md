---
id: "45147168318743"
titulo: "Erro ao enviar o evento S-1005 de nova empresa ao eSocial (ORA-00001 restrição exclusiva PK_TFPS1005 violada)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147168318743-Erro-ao-enviar-o-evento-S-1005-de-nova-empresa-ao-eSocial-ORA-00001-restri%C3%A7%C3%A3o-exclusiva-PK-TFPS1005-violada"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T17:31:43Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao enviar o evento S-1005 de nova empresa ao eSocial (ORA-00001 restrição exclusiva PK_TFPS1005 violada)

**Mensagem**

[ORA-00001] restrição exclusiva (SANKHYA.PK\_TFPS1005) violada

**Situação**

Ao cadastrar uma nova empresa e tentar gerar e enviar os eventos iniciais para o eSocial, em especial o evento **"S-1005"** (Tabela de Estabelecimentos, Obras ou Unidades de Órgãos Públicos), o sistema apresenta o erro de violação de restrição exclusiva da tabela **"TFPS1005"**. O usuário havia cadastrado a **filial** e tentava gerar os eventos na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) selecionando essa filial.

**Solução**

**(1)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial).

**(2)** Selecione a **empresa Matriz**, e não a filial, para gerar os eventos iniciais, entre eles o **"S-1005"**.

**(3)** Revise a configuração da empresa e da filial recém-cadastradas, para que a geração dos eventos ocorra **exclusivamente pela Matriz**.

**(4)** Gere e envie novamente os eventos e confirme que o erro não ocorre mais.

Caso o erro persista após o ajuste da configuração, abra um novo ticket para análise.

**Causa**

O erro **não é uma falha sistêmica** nem está relacionado à versão do módulo. Ele ocorre por **parametrização incorreta**: a filial foi cadastrada e os eventos foram gerados na **"Central do eSocial"** a partir dela. O processo correto exige que a geração desses eventos seja feita exclusivamente pela **Matriz**.
