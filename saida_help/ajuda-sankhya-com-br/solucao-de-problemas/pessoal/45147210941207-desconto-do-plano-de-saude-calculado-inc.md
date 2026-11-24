---
id: "45147210941207"
titulo: "Desconto do plano de saúde calculado incorretamente na folha: tabela de faixa marcada para INSS"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147210941207-Desconto-do-plano-de-sa%C3%BAde-calculado-incorretamente-na-folha-tabela-de-faixa-marcada-para-INSS"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T13:39:03Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Desconto do plano de saúde calculado incorretamente na folha: tabela de faixa marcada para INSS

O desconto do plano de saúde pode ficar incorreto quando a tabela de faixa está marcada como tabela de INSS?

Quando o valor do desconto do plano de saúde diverge do esperado, verifique a **tabela de faixa** usada pelo plano. Se ela estiver com a opção **"Tabela utilizada no cálculo de INSS"** marcada, o cálculo do desconto fica incorreto. Essa marcação deve existir **apenas na tabela de faixa do INSS**. Em um caso real, a tabela de faixa do plano de saúde estava marcada indevidamente. Depois que a marcação foi removida e a folha recalculada, o valor foi apurado corretamente.

### Como corrigir a marcação da tabela de faixa

Desmarque a opção **"Tabela utilizada no cálculo de INSS"** na tabela de faixa do plano de saúde e recalcule a folha.

**(1)** Acesse a tela **"Tabelas de Faixas"** (Pessoal+ » Cadastros » Tabelas de Faixas) e localize a tabela de faixa utilizada pelo plano de saúde.

**(2)** Verifique se a opção **"Tabela utilizada no cálculo de INSS"** está marcada.

![Imagem 1: (2) Verifique se a opção "Tabela utilizada no cálculo de INSS" está marcada.](https://ajuda.sankhya.com.br/hc/article_attachments/45159495574551)

**(3)** **Desmarque** a opção e salve a alteração.

**(4)** **Recalcule a folha** da referência afetada (Pessoal+ » Rotinas Folha » Cálculos).

**(5)** Confira se o valor do desconto do plano de saúde foi apurado corretamente.

### Outras verificações se o desconto continuar divergente

Se a opção já estiver desmarcada, revise outros pontos que também interferem no desconto.

- **Percentual Empresa:** quando o campo **"Percentual Empresa"** está com 100% no cadastro do dependente, o sistema entende que a empresa custeia todo o convênio e não gera desconto para o colaborador. Confira o campo na tela **"Dependentes"** (Pessoal+ » Cadastros » Configuração Funcionários).
- **Valores na tabela de faixa:** se a tabela de faixa não tiver valores cadastrados na referência da folha, o evento de desconto pode aparecer zerado. Para mais detalhes, consulte o artigo "Desconto do plano de saúde dos dependentes zerado por falta de valores na tabela de faixa".
