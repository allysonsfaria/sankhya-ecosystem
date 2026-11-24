---
id: "44588125759255"
titulo: "Como funciona a geração automática da escrituração fiscal ICMS/IPI no Sankhya?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44588125759255-Como-funciona-a-gera%C3%A7%C3%A3o-autom%C3%A1tica-da-escritura%C3%A7%C3%A3o-fiscal-ICMS-IPI-no-Sankhya"
trilha: "Dúvidas Frequentes > Fiscal e Contábil"
atualizado_em: "2026-10-30T19:03:39Z"
rotulos: ["Artigo criado KCS", "Fiscal/Contábil - KCS"]
---

# Como funciona a geração automática da escrituração fiscal ICMS/IPI no Sankhya?

Os lançamentos do livro fiscal aparecem gerados sem que ninguém tenha executado a rotina Geração ICMS/IPI. Ou a geração só acontece em um dia e horário específicos.

**Causa**
A rotina está configurada para rodar automaticamente. Com o campo **Tipo Execução** em **Automático** ou **Ambos**, o sistema faz a geração sozinho nos dias e horários definidos na aba **Frequência Agendamento**. A geração só depende de alguém quando o tipo é **Manual**.

### Como executar a geração de forma automática

1. Acesse **Livros Fiscais » Arquivos » Geração ICMS/IPI** e abra a configuração.
2. Confira o campo **Tipo Execução**:
   - **Automático** ou **Ambos**: a geração roda sozinha. Os dias e horários estão na aba **Frequência Agendamento**.
   - **Manual**: a geração só roda quando alguém clica em **Gerar Agora**.
3. Para ver o resultado da última geração, abra a aba **Informações** ou clique no botão de status ao lado de **Gerar Agora** (**Status: Finalizado** ou **Status: Em execução**).

**Para manter a geração automática:** deixe o Tipo Execução em Automático ou Ambos. Na aba Frequência Agendamento, informe o horário, os meses e a periodicidade (Diário, Semanal ou Mensal). Depois salve.

**Para gerar só manualmente:** altere o Tipo Execução para **Manual** e salve. A partir daí, a geração só acontece pelo botão **Gerar Agora**.

**Para não esperar o horário agendado:** clique em **Gerar Agora** e informe o período. O botão funciona em qualquer tipo de execução.
