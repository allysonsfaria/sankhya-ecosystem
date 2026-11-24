---
id: "45117667889303"
titulo: "INSS Patronal duplicado no eSocial em relação ao resumo da folha: causa e como corrigir"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117667889303-INSS-Patronal-duplicado-no-eSocial-em-rela%C3%A7%C3%A3o-ao-resumo-da-folha-causa-e-como-corrigir"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-19T15:11:51Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# INSS Patronal duplicado no eSocial em relação ao resumo da folha: causa e como corrigir

Por que o valor do INSS Patronal no eSocial fica maior que o apresentado no resumo da folha?

Quando o **INSS Patronal** do eSocial aparece maior que o do **"Resumo da Folha"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), e a diferença equivale a um valor duplicado, verifique o preenchimento do indicativo de substituição da contribuição previdenciária patronal. Nesse caso, a base de cálculo da folha está correta e o resumo apresenta o valor certo. A divergência está no que o eSocial recebeu, porque o campo **"Indicativo de Substituição da Contribuição Previdenciária Patronal"** não foi informado.

### Como identificar a divergência

Compare os valores do eSocial com os do resumo da folha antes de alterar qualquer cadastro.

Confira se o cenário é este:

- A **base de INSS** do resumo da folha bate com a base apresentada no eSocial.
- O valor do **INSS Patronal** está **maior no eSocial**, e a diferença corresponde a um valor duplicado.
- O campo **"Indicativo de Substituição da Contribuição Previdenciária Patronal"** está **sem preenchimento** no eSocial.

### Como corrigir

Preencha o indicador no cadastro da empresa e reenvie as informações da referência afetada.

**(1)** Acesse a tela **"Empresas"** (Pessoal+ » Cadastros » Empresas) e localize a empresa com a divergência.

**(2)** Em **"Informações Fiscais"**, preencha o campo **"Indicador de Contribuição Substituída"** com **"1 - Contribuição Substituída Integralmente"** e salve.

**(3)** **Reabra a referência** em que o valor está divergente.

**(4)** Envie o evento **S-1280**.

**(5)** **Feche a referência** novamente.

**(6)** Consulte o eSocial e confirme se o campo **"Indicativo de Substituição da Contribuição Previdenciária Patronal"** subiu preenchido e se o valor do **INSS Patronal** agora bate com o **"Resumo da Folha"**.

### Por que isso acontece

Sem a marcação do indicador no cadastro da empresa, o sistema envia ao eSocial as informações sem o indicativo de substituição da contribuição patronal. O eSocial apura o valor com base nessas informações e apresenta o **INSS Patronal** acima do valor correto. Com o indicador preenchido e o evento **S-1280** reenviado, o eSocial recebe o indicativo e o valor passa a coincidir com o resumo da folha.
