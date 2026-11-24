---
id: "45147242512535"
titulo: "Alteração do sindicato do funcionário com folhas na referência ou posteriores: por que é preciso excluir as folhas?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147242512535-Altera%C3%A7%C3%A3o-do-sindicato-do-funcion%C3%A1rio-com-folhas-na-refer%C3%AAncia-ou-posteriores-por-que-%C3%A9-preciso-excluir-as-folhas"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T13:31:24Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Alteração do sindicato do funcionário com folhas na referência ou posteriores: por que é preciso excluir as folhas?

Por que o sistema exige excluir folhas de pagamento para alterar o sindicato de um funcionário?

Ao alterar os dados do sindicato na tela de configuração de funcionários, o sistema pode apresentar a mensagem: "Existem folhas de pagamento para o respectivo funcionário na referência ou posterior da data de alteração definida, há a necessidade de exclusão das folhas para concluir as alterações."

Essa mensagem indica que **o sistema não conclui a alteração enquanto o funcionário tiver folha de pagamento calculada na referência da data de alteração ou em referências posteriores**. Para prosseguir, **exclua os cálculos dessas folhas** e refaça a alteração.

O comportamento é semelhante ao de outras alterações cadastrais com efeito na folha. No lançamento de reajuste salarial, por exemplo, o sistema também impede a gravação quando há folha calculada na competência de efeito ou em competências posteriores.

### Quando a mensagem aparece

O bloqueio ocorre ao gravar a alteração do sindicato, se houver folha calculada a partir da data definida.

Verifique a **data de alteração** informada e se o funcionário possui folha calculada **nessa referência ou em referências posteriores**. Se houver, o sistema bloqueia a gravação.

### Como concluir a alteração do sindicato

Exclua as folhas calculadas e refaça a alteração no cadastro do funcionário.

**(1)** Identifique a **data de alteração** informada e as referências, a partir dela, em que o funcionário possui folha calculada.

**(2)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e **exclua os cálculos das folhas** do funcionário nessas referências.

**(3)** Acesse novamente a tela de configuração de funcionários (INSERIR CAMINHO DA TELA) e **ajuste os dados do sindicato**.

**(4)** Grave a alteração. Sem folhas calculadas a partir da data definida, o sistema conclui a gravação sem apresentar a mensagem.

**Importante:** exclua apenas as folhas da referência da alteração e das posteriores, que são as que geram o bloqueio.
