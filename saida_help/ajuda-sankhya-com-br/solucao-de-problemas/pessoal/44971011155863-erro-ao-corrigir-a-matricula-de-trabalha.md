---
id: "44971011155863"
titulo: "Erro ao corrigir a matrícula de trabalhador já enviado no evento S-2200 do eSocial."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971011155863-Erro-ao-corrigir-a-matr%C3%ADcula-de-trabalhador-j%C3%A1-enviado-no-evento-S-2200-do-eSocial"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-12T18:06:39Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao corrigir a matrícula de trabalhador já enviado no evento S-2200 do eSocial.

**Mensagem**

Erro 157 - Evento de Exclusão ou Retificação deverá ser do mesmo tipo e se referir ao mesmo objeto do evento a ser excluído/retificado. Elemento: /eSocial/evtAdmissao/ideEvento []

**Situação**

O erro **157** ocorre no processamento do evento de admissão **S-2200** (Cadastramento Inicial do Vínculo e Admissão/Ingresso de Trabalhador) quando o usuário tenta **corrigir a matrícula** de um trabalhador cuja admissão já foi enviada e validada no eSocial.

**Solução**

**Não é possível alterar diretamente a matrícula** de um vínculo já enviado e validado no eSocial por meio do evento S-2200. Para corrigir a informação, **exclua o evento S-2200 enviado** e **envie um novo evento com a matrícula correta**.

**(1)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e localize o evento **S-2200** do trabalhador.

**(2)** Consulte o portal do eSocial e verifique se existem **outros eventos trabalhistas com data posterior à admissão** para o mesmo vínculo.

- Se existirem, exclua esses eventos em **ordem cronológica inversa**, do mais recente para o mais antigo. Caso contrário, o eSocial rejeita a exclusão do S-2200 com o erro **675**.

**(3)** Envie o **evento de exclusão** do S-2200 e aguarde o retorno do processamento, confirmando que foi aceito.

**(4)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários), localize o trabalhador e corrija o campo **"Matrícula"**. Salve o cadastro.

**(5)** Retorne à **"Central do eSocial"**, gere novamente o evento **S-2200** com a matrícula correta e envie-o ao eSocial.

**Causa**

A matrícula funciona como **identificador único do trabalhador naquele vínculo**. Depois que o S-2200 é enviado e validado, ela não pode ser alterada por retificação. O único caminho é excluir o evento e enviar uma nova admissão com a matrícula correta.
