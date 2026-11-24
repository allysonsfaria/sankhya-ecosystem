---
id: "45025230019607"
titulo: "Faltas integradas da Pontotel aparecem na tela \"Faltas\", mas não entram no \"Lançamento de Movimento\" conforme o período de apuração"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45025230019607-Faltas-integradas-da-Pontotel-aparecem-na-tela-Faltas-mas-n%C3%A3o-entram-no-Lan%C3%A7amento-de-Movimento-conforme-o-per%C3%ADodo-de-apura%C3%A7%C3%A3o"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-16T19:34:44Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Faltas integradas da Pontotel aparecem na tela "Faltas", mas não entram no "Lançamento de Movimento" conforme o período de apuração

Por que algumas faltas integradas da Pontotel aparecem na tela "Faltas", mas não são contabilizadas no "Lançamento de Movimento"?

Quando a integração de faltas da Pontotel envia os registros ao Sankhya, todos aparecem na tela **"Faltas"**. No **"Lançamento de Movimento"**, porém, o sistema considera apenas as faltas que pertencem ao **período de apuração do ponto** da referência calculada. Se o parâmetro de apuração da empresa não refletir o período real de apuração, parte das faltas, em geral as do mês anterior, **não é contabilizada**.

### Exemplo do problema

O parâmetro de apuração incorreto faz o sistema ignorar faltas do período anterior.

Considere uma empresa com período de apuração do ponto de **26/09 a 25/10** e referência de folha **10/2026**. O colaborador tem faltas nos dias **30/09** e **01/10**. Após a integração, os dois dias aparecem na tela **"Faltas"**, mas só o dia **01/10** aparece no **"Lançamento de Movimento"**.

### Causa

O dia de apuração de ponto da empresa estava configurado de forma diferente da apuração real.

Nesse caso, o campo **"Dia de apuração de ponto"** da tela **"Empresas"** (Configurações » Cadastros » Pessoal » Empresas), na aba **"Geral"**, estava parametrizado com o **dia 1**. Como a apuração real da empresa ocorre do **dia 26 ao dia 25**, o sistema não considerou corretamente as faltas do mês anterior no cálculo.

### Como resolver

Ajuste o dia de apuração de ponto e recalcule.

**(1)** Acesse a tela **"Empresas"** (Configurações » Cadastros » Pessoal » Empresas) e localize a empresa do funcionário.

**(2)** Na aba **"Geral"**, ajuste o campo **"Dia de apuração de ponto"** para o dia em que a apuração realmente começa. No exemplo, o **dia 26**.
![Imagem 1: (2) Na aba "Geral" , ajuste o campo "Dia de apuração de ponto" para o dia em que a apuração realmente começa. No…](https://ajuda.sankhya.com.br/hc/article_attachments/45072477365527)

**(3)** Salve a alteração e **recalcule** o funcionário.

**(4)** Confira no **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento) se as faltas do mês anterior passaram a ser consideradas.

**Dica:** antes de alterar a configuração no ambiente de produção, **teste o ajuste em uma base de homologação**.
