---
id: "44555492316183"
titulo: "S-5002 com divergência na dedução de dependentes de IR quando o campo \"Data limite IR\" não está preenchido"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44555492316183-S-5002-com-diverg%C3%AAncia-na-dedu%C3%A7%C3%A3o-de-dependentes-de-IR-quando-o-campo-Data-limite-IR-n%C3%A3o-est%C3%A1-preenchido"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-10-27T19:06:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS", "KCS OUT_26"]
---

# S-5002 com divergência na dedução de dependentes de IR quando o campo "Data limite IR" não está preenchido

## S-5002 com divergência na dedução de dependentes de IR quando o campo "Data limite IR" não está preenchido

Por que o S-5002 apresenta divergência na dedução de dependentes entre o eSocial e o sistema?

A divergência ocorre quando o dependente está marcado como **"Dependentes de IR"**, mas o campo **"Data limite IR"** está **sem preenchimento**. O cadastro não delimita até quando a dedução era aplicável. Por isso, o valor de **"Dedução de Dependentes"** no relatório **"S-5002 - Conferência IRRF"** (Pessoal+ » Consultas » S-5002 - Conferência IRRF) difere do que foi enviado ao eSocial.

Um caso comum é o do dependente que passa à condição de pensionista. A dedução foi aplicada nas folhas até determinada competência, mas, depois dela, ele deixa de ser dependente para fins de IRRF.

### Como identificar a inconsistência no cadastro

Compare o cálculo do funcionário com os campos do dependente.

1. Consulte o relatório **"S-5002 - Conferência IRRF"** e identifique o funcionário com diferença no valor de **"Dedução de Dependentes"**.
2. Confira nos cálculos do funcionário até qual competência a dedução de IRRF foi aplicada.
3. Abra o cadastro dos dependentes e verifique se o campo **"Dependentes de IR"** está marcado e se o campo **"Data limite IR"** está vazio.

### Como corrigir o cadastro do dependente

Preencha o campo **"Data limite IR"** com o último dia do período em que a dedução era aplicável.

**(1)** Acesse a tela **"Configuração Funcionários"** (Configurações » Cadastros » Pessoal » Configuração Funcionários) e localize o funcionário com divergência.

**(2)** Acesse a aba **"Dependentes"** e localize os dependentes que deixaram de ser considerados para a dedução do IRRF.

**(3)** Confirme que o campo **"Dependentes de IR"** está marcado e que o campo **"Data limite IR"** está sem preenchimento.

**(4)** Preencha o campo **"Data limite IR"** com o **último dia da competência** em que a dedução foi aplicada. Por exemplo, se a dedução valeu até o pagamento da competência 03/2026, informe 31/03/2026.

**(5)** Salve o cadastro e repita o procedimento para cada dependente na mesma situação.

**(6)** **Reprocesse a consolidação** do relatório **"S-5002 - Conferência IRRF"** e valide novamente. A divergência deixa de ser apresentada para o funcionário.

### Diferença para outras situações de divergência no S-5002

Este artigo trata do campo **"Data limite IR"** vazio com **"Dependentes de IR"** marcado. Se o campo **"Dependentes de IR"** estiver **desmarcado** e **"Data limite IR"** estiver preenchido com data posterior à dedução já enviada, a causa é outra. Nesse caso, marque novamente **"Dependentes de IR"** e ajuste **"Data limite IR"** para o último dia do período da dedução enviada.
