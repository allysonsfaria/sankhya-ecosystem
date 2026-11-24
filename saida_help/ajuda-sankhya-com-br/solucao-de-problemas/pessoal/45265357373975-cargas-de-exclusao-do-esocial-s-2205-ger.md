---
id: "45265357373975"
titulo: "Cargas de exclusão do eSocial (S-2205) geradas para empresa inativa: causa e como corrigir"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45265357373975-Cargas-de-exclus%C3%A3o-do-eSocial-S-2205-geradas-para-empresa-inativa-causa-e-como-corrigir"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-24T14:29:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Cargas de exclusão do eSocial (S-2205) geradas para empresa inativa: causa e como corrigir

Por que o sistema gera cargas de exclusão do evento S-2205 para uma empresa que foi inativada?

Após a inativação de uma empresa, o sistema pode passar a gerar cargas de exclusão do evento **S-2205** (Alteração de Dados Cadastrais) vinculadas a ela. A possível causa é a **ausência da empresa matriz no cadastro de empresas**. Ao informar a matriz, a geração indevida deixa de ocorrer.

### Causa da geração indevida

A empresa matriz não está informada no cadastro de empresas.

Quando a **empresa matriz não está cadastrada** na tela **"Empresas"** (Configurações » Cadastros » Empresas), o sistema gera cargas de exclusão indevidas para a empresa inativa.

### Como corrigir

Informe a empresa matriz no cadastro de empresas.

**(1)** Acesse a tela **"Empresas"** (Configurações » Cadastros » Empresas).

**(2)** Localize o cadastro da empresa e verifique se a **empresa matriz** está informada.

**(3)** Se a matriz não estiver informada, **informe a empresa matriz** no cadastro.

Após o ajuste, o sistema deixa de gerar as cargas de exclusão indevidas.

**Atenção:** as exclusões de eventos do eSocial são **irreversíveis** depois de confirmadas. Por isso, **não envie** ao eSocial as cargas de exclusão geradas indevidamente sem validar a situação antes.
