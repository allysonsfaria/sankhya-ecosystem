---
id: "45346617721495"
titulo: "Por que o sistema não permite recalcular o adiantamento quando existem cálculos posteriores dependentes?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45346617721495-Por-que-o-sistema-n%C3%A3o-permite-recalcular-o-adiantamento-quando-existem-c%C3%A1lculos-posteriores-dependentes"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-27T17:05:27Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o sistema não permite recalcular o adiantamento quando existem cálculos posteriores dependentes?

Por que a advertência de cálculos posteriores dependentes impede o recálculo da folha de adiantamento?

A partir da versão **5.138.0** do módulo Pessoal, o sistema **não permite recalcular uma folha se houver folhas posteriores já calculadas** para o mesmo funcionário. Ao tentar recalcular o adiantamento nessa situação, a aba **"Advertências"** informa que existem **cálculos posteriores dependentes** e que eles precisam ser excluídos antes. Esse é o comportamento esperado do sistema. A advertência também impede a integração do adiantamento com o financeiro sem pendências.

Para recalcular, **exclua os cálculos posteriores** do funcionário e refaça o cálculo.

### Como recalcular o adiantamento com cálculos posteriores

Exclua os cálculos dependentes e recalcule a folha.

**(1)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e localize a competência do adiantamento.

**(2)** Consulte a aba **"Advertências"** para identificar os cálculos posteriores do funcionário, como folha mensal, folhas complementares, rescisões ou RPAs.

**(3)** Selecione a folha e clique em **"Excluir"**. No popup exibido, escolha a estratégia de exclusão:

- **"Excluir todos"**: remove o adiantamento e todos os cálculos posteriores dependentes. Use essa opção para refazer todo o processamento.
- **"Excluir sem dependência"**: remove apenas os cálculos que não possuem dependências e preserva os processamentos já realizados.

**(4)** Aguarde a conclusão da exclusão e consulte a planilha de resultado para conferir o que foi excluído e o que foi mantido.

**(5)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos), localize o grupo **"Adiantamento"** na referência desejada, execute o cálculo e valide os resultados.

**(6)** Confirme a folha, realize a integração com o financeiro e verifique no **"Gerenciador de Folhas"** se as advertências deixaram de ser exibidas.

Depois de excluir os cálculos posteriores, **recalcule também essas folhas**, na ordem correta, para que o processamento fique consistente.

### Como o sistema identifica os cálculos dependentes

O sistema relaciona os cálculos por referência e por mês de pagamento.

O vínculo entre os cálculos define a ordem de exclusão e a recomposição das bases. O sistema considera dois critérios:

- **Referência de cálculo:** competência à qual o cálculo pertence.
- **Mês de pagamento:** mês em que o pagamento está previsto.

Os popups de dependência informam qual critério estabeleceu o vínculo. Cálculos de outras referências aparecem destacados e exigem **uma confirmação adicional** antes da exclusão em cascata.

### Proteção no servidor e exclusão em lote

O servidor bloqueia a exclusão de cálculos com dependências.

O servidor **bloqueia a exclusão de um cálculo que ainda possui cálculos posteriores dependentes**, seja qual for a tela ou o serviço usado na solicitação. A exclusão em lote continua disponível: nela, os cálculos posteriores são excluídos antes dos anteriores.

Na planilha de resultado da exclusão, a situação de cada folha aparece com uma destas descrições:

- **Possui cálculos posteriores relacionados:** a folha foi mantida.
- **Excluído automaticamente por depender de cálculo excluído:** a folha foi excluída em cascata.

### Cuidados ao recalcular

Revise os resultados antes de integrar com o financeiro.

- **Revise as bases de INSS e IRRF** após recalcular folhas que tinham dependências.
- **Confira os demonstrativos** antes de finalizar a folha.
- **Registre quais cálculos foram excluídos**, para controle interno.
