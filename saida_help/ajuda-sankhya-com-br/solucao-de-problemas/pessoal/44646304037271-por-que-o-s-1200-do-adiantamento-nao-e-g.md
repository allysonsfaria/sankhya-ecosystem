---
id: "44646304037271"
titulo: "Por que o S-1200 do adiantamento não é gerado quando há rescisão na mesma competência do eSocial"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646304037271-Por-que-o-S-1200-do-adiantamento-n%C3%A3o-%C3%A9-gerado-quando-h%C3%A1-rescis%C3%A3o-na-mesma-compet%C3%AAncia-do-eSocial"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T14:39:22Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o S-1200 do adiantamento não é gerado quando há rescisão na mesma competência do eSocial

Por que o sistema não gera o evento S-1200 do adiantamento salarial quando a rescisão ocorre na mesma competência?

Quando a **rescisão contratual** acontece na **mesma referência do adiantamento salarial**, o sistema **não gera nem envia o evento "S-1200"** (Remuneração do trabalhador) dessa referência. Esse é o comportamento esperado, e não uma falha. Nesse cenário, envie o evento **"S-2299"** (Desligamento) e, depois, o evento **"S-1210"** (Pagamentos de Rendimentos do Trabalho).

### Qual é a ordem correta de envio dos eventos?

Envie primeiro o S-2299 e, só depois de recepcionado, gere o S-1210.

Siga o passo a passo:

**(1)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e localize o evento **"S-2299"** do funcionário desligado.

**(2)** Envie o **"S-2299"** e aguarde a **recepção com sucesso** pelo eSocial.

**(3)** Gere o evento **"S-1210"** referente aos pagamentos do funcionário, inclusive o do adiantamento salarial.

**(4)** Envie o **"S-1210"** e confirme que o eSocial o recepcionou sem erros.

### Em qual referência o S-1210 é enviado?

O S-1210 considera a data de pagamento da folha, não a competência.

O sistema gera o **"S-1210"** com base na **"Data de pagamento"** da folha. Se houver folha paga na referência em que a geração é feita, o evento é criado. Se a folha foi excluída ou não existe pagamento registrado no período, o sistema não gera o evento.

### O que acontece se o S-1210 for enviado antes do S-2299?

O eSocial exige que o S-2299 seja recepcionado antes do S-1210 de um funcionário desligado.

Se você enviar o **"S-1210"** sem que o **"S-2299"** tenha sido recepcionado, ou com retificação pendente, o eSocial pode retornar os erros **861** e **726**. Para corrigir, envie ou retifique o **"S-2299"**, aguarde a recepção e gere o **"S-1210"** novamente.

### Como funciona a rescisão complementar na mesma referência?

A configuração do cálculo define se a rescisão complementar vai no S-2299 ou no S-1200.

Ao calcular a rescisão complementar, a tela de cálculo exibe o campo **"Gerar Informações p/ ESocial na Rescisão S-2299"**:

- **Campo marcado:** as informações da rescisão e da rescisão complementar são geradas no **"S-2299"**. Marque esse campo quando o cálculo for feito na mesma referência do desligamento.
- **Campo desmarcado:** o sistema gera o **"S-1200"** da rescisão complementar ao gerar os eventos do eSocial.

Em rescisões complementares, confirme que o **"S-2299"** e o **"S-1200"** (quando aplicável) foram enviados antes do **"S-1210"**.
