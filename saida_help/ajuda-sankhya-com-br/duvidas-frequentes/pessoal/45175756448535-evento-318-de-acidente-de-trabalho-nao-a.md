---
id: "45175756448535"
titulo: "Evento 318 de acidente de trabalho não aparece no demonstrativo do 13º nem na base de FGTS"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175756448535-Evento-318-de-acidente-de-trabalho-n%C3%A3o-aparece-no-demonstrativo-do-13%C2%BA-nem-na-base-de-FGTS"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-11-30T13:12:16Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento 318 de acidente de trabalho não aparece no demonstrativo do 13º nem na base de FGTS

Por que o evento de 1ª parcela do 13º de acidente de trabalho não aparece no demonstrativo nem na base de FGTS?

O evento **"318 - 1ª PARC 13º ACID TRAB"** deixa de aparecer no demonstrativo de cálculo do 13º salário e na base de FGTS quando a **fórmula cadastrada nele está desatualizada**, diferente da fórmula padrão do sistema. Isso pode ocorrer mesmo com a base **"1909 - BASE FGTS 13º SALÁRIO"** marcada e as demais configurações do evento corretas. Ao voltar a fórmula para o padrão, o evento passa a compor o demonstrativo e a base de FGTS.

### Como identificar o problema

Evento com configurações corretas, mas ausente do cálculo.

Confira estes pontos antes de alterar a fórmula:

- No cadastro do evento **"318"**, verifique se a incidência de FGTS está com o código **"12 - Base de cálculo do FGTS 13º salário"**.
- Na aba **"Bases de Cálculo"**, verifique se a base **"1909 - BASE FGTS 13º SALÁRIO"** está marcada.
- Se tudo estiver correto e o evento continuar ausente, compare a fórmula do evento com a fórmula padrão apresentada abaixo.

### Como corrigir

Substitua a fórmula do evento pela fórmula padrão.

**(1)** Acesse a tela **"Eventos"** (Pessoal+ » Cadastros » Eventos) e localize o evento **"318 - 1ª PARC 13º ACID TRAB"**.

**(2)** Compare se as configurações está de acordo com o descrito acima.

![Imagem 1: (2) Compare se as configurações está de acordo com o descrito acima.](https://ajuda.sankhya.com.br/hc/article_attachments/45298488869783)

![Imagem 2: (2) Compare se as configurações está de acordo com o descrito acima.](https://ajuda.sankhya.com.br/hc/article_attachments/45298503697303)

**(3)** Sempre manter a versão do módulo pessoal atualizada, para obter as configurações padrões do sistema . Para eventos padrões.

```
IF((&PAR13S = 1) AND ((FBE(QueFuncionario.CODEMP, QueFuncionario.CODFUNC,&Refere,'D','@C_1PARC13SACIDTRAB') + FBE(QueFuncionario.CODEMPORIG, QueFuncionario.CODFUNCORIG, &Refere, 'D', '@C_1PARC13SACIDTRAB')) = 0),(((@F_COMPOSICAOSALARIOFOLHA + &VLRINCORPORA) / 12) * FDiasAfaMotivo(QueFuncionario.CODEMP,QueFuncionario.CODFUNC,&REFERE,'A',&TIPFOL)) / 2,0)
```

**(4)** Recalcule a 1ª parcela do 13º salário em **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e confira se o evento **"318"** aparece no demonstrativo e na base de FGTS.

###
