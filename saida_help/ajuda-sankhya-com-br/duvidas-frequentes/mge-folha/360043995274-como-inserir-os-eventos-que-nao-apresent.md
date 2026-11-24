---
id: "360043995274"
titulo: "Como inserir os eventos que não apresentaram no relatório de Termo de Rescisão?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360043995274-Como-inserir-os-eventos-que-n%C3%A3o-apresentaram-no-relat%C3%B3rio-de-Termo-de-Rescis%C3%A3o"
trilha: "Dúvidas Frequentes > MGE Folha"
atualizado_em: "2026-11-04T22:58:50Z"
rotulos: ["#criadoRoger", "#revisadohugnei", "Configuração", "Eventos", "Relatórios", "MGEPessoal", "Eventos que não apresentaram no relatório de Termo de Rescisão", "Preencha eventos na aba \"Eventos\"", "Verifique e imprima", "Recibos", "Artigo atualizado KCS", "Sankhya RH - KCS", "Termo de Rescisão"]
---

# Como inserir os eventos que não apresentaram no relatório de Termo de Rescisão?

**(1)** Acesse: MGEPessoal > Relatórios > Recibos > Rescisões.

Antes de realizar a extração do relatório, acesse a aba **Eventos** e informe, nos campos em branco disponíveis, os eventos utilizados no cálculo da rescisão, exceto aqueles de natureza informativa. Os eventos devem ser classificados conforme sua natureza: **Proventos ou Descontos**.

Alguns campos dessa relação possuem descrições predefinidas, conforme estabelecido pela **Portaria nº 1.057 do MTE**. Já os campos que não possuem descrição podem ser personalizados, permitindo informar o código e a descrição de qualquer evento que não esteja previsto na referida Portaria.

**Validações realizadas pelo sistema**

Ao tentar emitir o TRCT (Termo de Rescisão do Contrato de Trabalho), caso algum evento utilizado no cálculo da rescisão não esteja informado na aba **Eventos**, o sistema apresentará uma mensagem de alerta e impedirá a conclusão da impressão:

> MGE - Pessoal
> Informe os eventos: XXXX na aba Eventos desta tela.

O sistema também valida se os eventos foram informados na classificação correta. Caso um evento de Provento seja informado na relação de Descontos, ou vice-versa, será apresentada a seguinte crítica:

> Atenção!
> O evento XXXX que você está lançando é um Provento e você está tentando informar seu código no local destinado aos Descontos.

**Atenção aos eventos de Faltas e Descontos DSR**

Os eventos de Faltas e Descontos DSR possuem campos específicos na aba **Eventos**. Portanto, após informá-los em seus respectivos campos, não devem ser incluídos novamente na relação de **Descontos**.

**Procedimento para configuração**

![Imagem 1: Procedimento para configuração](https://ajuda.sankhya.com.br/hc/article_attachments/44785337388567)![Imagem 2: Procedimento para configuração](https://ajuda.sankhya.com.br/hc/article_attachments/44785337389591)

**(2)** Após os ajustes, salve o registro e clique em **"Visualizar/Imprimir"**.
