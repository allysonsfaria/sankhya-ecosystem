---
id: "44941444715927"
titulo: "Por que a data do aviso prévio no TRCT é diferente da data cadastrada no aviso prévio?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941444715927-Por-que-a-data-do-aviso-pr%C3%A9vio-no-TRCT-%C3%A9-diferente-da-data-cadastrada-no-aviso-pr%C3%A9vio"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-16T19:45:40Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a data do aviso prévio no TRCT é diferente da data cadastrada no aviso prévio?

Por que o campo 25 (Data Aviso Prévio) do TRCT exibe uma data diferente da cadastrada no aviso prévio?

Quando o campo 25 (Data Aviso Prévio) do Termo de Rescisão do Contrato de Trabalho (TRCT) mostra uma data diferente da cadastrada em **"Aviso Prévio"** (Pessoal+ » Cadastros » Aviso Prévio), o cadastro costuma estar correto. A causa mais provável é que o TRCT foi gerado por um **relatório personalizado vinculado aos parâmetros de rescisão**, e não pelo fonte padrão do sistema.

### Por que isso acontece

Os relatórios de rescisão são gerados, por padrão, pelo fonte do sistema.

Quando os parâmetros **"FPRELATRESCISAO"**, **"FPRELATQUIRESC"** e **"FPRELATHOLRESC"** têm relatórios vinculados, o sistema usa esses relatórios no lugar do fonte padrão. Se o relatório vinculado estiver desatualizado, o TRCT pode exibir a data do aviso prévio de forma incorreta, mesmo com o cadastro correto.

### Como corrigir

Remova os relatórios vinculados aos parâmetros para que o TRCT volte a ser gerado pelo fonte padrão.

**(1)** Acesse a tela **"Aviso Prévio"** (Pessoal+ » Cadastros » Aviso Prévio) e confirme que as datas do aviso do funcionário estão corretas.

**(2)** Acesse a tela de parâmetros do sistema (Configurações » Avançado » Preferências) e localize os parâmetros **"FPRELATRESCISAO"**, **"FPRELATQUIRESC"** e **"FPRELATHOLRESC"**.

**(3)** Zere o valor de cada um dos três parâmetros, removendo o relatório vinculado.

**(4)** Salve as alterações.

**(5)** Gere novamente o **TRCT** e confira se o campo 25 (Data Aviso Prévio) exibe a data cadastrada no aviso prévio.
