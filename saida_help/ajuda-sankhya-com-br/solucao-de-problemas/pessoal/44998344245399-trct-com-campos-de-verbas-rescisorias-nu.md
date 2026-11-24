---
id: "44998344245399"
titulo: "TRCT com campos de verbas rescisórias NULL: causa e como corrigir"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44998344245399-TRCT-com-campos-de-verbas-rescis%C3%B3rias-NULL-causa-e-como-corrigir"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T14:11:41Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# TRCT com campos de verbas rescisórias NULL: causa e como corrigir

Por que os campos de verbas rescisórias do TRCT são emitidos com valor NULL?

Quando o Termo de Rescisão do Contrato de Trabalho (TRCT) é emitido com os campos de verbas rescisórias **NULL** (ou em branco), uma das causas é o **funcionário estar sem sindicato** no cadastro de **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários). Sem esse vínculo, o sistema não preenche corretamente as verbas no documento. Em um caso analisado, os relatórios derivados da rescisão também saíram em branco.

### Como corrigir o TRCT emitido com campos NULL

Informe o sindicato no cadastro do funcionário e emita o TRCT novamente.

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o funcionário desligado.

**(2)** Verifique se o **sindicato** está informado. Se estiver vazio, **inclua o sindicato** correspondente ao funcionário e salve.

**(3)** Emita o TRCT novamente e confira se as verbas rescisórias foram preenchidas.

### Se os campos continuarem NULL

Se o sindicato já estiver informado, verifique as configurações da rescisão.

- **Eventos não vinculados ao TRCT:** na tela **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo), abra a regra usada pela empresa do funcionário. Na aba **"TRCT"**, sub-aba **"Eventos"**, confirme que os eventos calculados na rescisão estão associados aos campos de proventos e descontos. Adicione cada evento no local correto (provento ou desconto).
- **Relatório personalizado vinculado:** em **"Preferências"** (Configurações » Avançado » Preferências), consulte os parâmetros **"FPRELATRESCISAO"**, **"FPRELATQUIRESC"** e **"FPRELATHOLRESC"**. Se houver relatórios vinculados, o sistema os usa no lugar do fonte padrão. Um relatório desatualizado pode exibir dados incorretos. Remova os relatórios vinculados, salve e emita o TRCT novamente.
