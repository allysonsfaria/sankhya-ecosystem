---
id: "44763782663831"
titulo: "Evento 299 - Líquido Rescisão aparece na rescisão complementar: como corrigir"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44763782663831-Evento-299-L%C3%ADquido-Rescis%C3%A3o-aparece-na-rescis%C3%A3o-complementar-como-corrigir"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-10T20:03:51Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento 299 - Líquido Rescisão aparece na rescisão complementar: como corrigir

Por que o evento 299 - Líquido Rescisão aparece na rescisão complementar, mesmo configurado apenas para a folha de rescisão?

O evento **299 - Líquido Rescisão** pode aparecer no cálculo da **rescisão complementar** quando está **sem identificação** no cadastro de eventos. Nesse caso, apenas marcar o evento para ser considerado somente na folha de rescisão não basta. O evento passa a compor o cálculo da complementar e pode gerar **divergências nas provisões**, quando o cliente utiliza esse evento nelas.

Para corrigir, **preencha a identificação do evento** e **recalcule a rescisão complementar** depois de excluir o cálculo existente.

### Como corrigir o evento 299 na rescisão complementar

Preencha a identificação do evento e refaça o cálculo da complementar.

**(1)** Acesse a tela **"Eventos"** (Pessoal+ » Cadastros » Eventos).

**(2)** Localize o evento **299 - Líquido Rescisão** e verifique se ele está **sem identificação**.

**(3)** Preencha a identificação do evento com **212 - Evento Líquido de Rescisões**

**(4)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos), selecione a folha da rescisão complementar e localize o funcionário.

**(5)** **Exclua o cálculo existente** da rescisão complementar e execute o cálculo novamente.

**(6)** Confira o demonstrativo e verifique se o evento **299** deixou de ser apresentado e se as provisões não têm mais divergências.

### Por que é preciso excluir o cálculo antes de recalcular

Cálculos feitos antes do ajuste ainda podem exibir o evento.

Em testes com cálculos anteriores, o evento **299** continuou sendo apresentado mesmo depois de a identificação ser preenchida. Depois de **excluir o cálculo** e **realizá-lo novamente**, o evento deixou de aparecer, como esperado. Por isso, **não basta ajustar o cadastro**: refaça o cálculo da rescisão complementar do zero.
