---
id: "39353528751895"
titulo: "Erro ao Confirmar Folha de Pagamento de Rescisão Complementar"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39353528751895-Erro-ao-Confirmar-Folha-de-Pagamento-de-Rescis%C3%A3o-Complementar"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T13:26:52Z"
rotulos: ["Financeiro", "eSocial", "Folha de Pagamento", "ORA-20101", "Rescisão", "Pessoal+", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Erro ao Confirmar Folha de Pagamento de Rescisão Complementar

**MENSAGEM**

Ao tentar confirmar a folha de pagamento de rescisão complementar, o sistema pode apresentar diferentes mensagens de erro, tais como:

- Erro relacionado a eventos de desconto de plano de saúde sendo calculados indevidamente
- ORA-20101: Dependente não cadastrado. ORA-06512: em "SANKHYA.TRG\_INC\_TFPVPS" ORA-04088: erro durante a execução do gatilho 'SANKHYA TRG\_INC\_TFPVPS'
- Bloqueio na confirmação devido a movimentações duplicadas

**SITUAÇÃO**

A situação ocorre quando o usuário tenta **"Confirmar o cálculo da folha de rescisão complementar"** após realizar ajustes salariais, reajustes ou correções em rescisões já processadas. O erro impede a finalização do processo de confirmação da folha, bloqueando a integração com o financeiro e o envio ao eSocial.

**SOLUÇÃO**

Para resolver o erro ao confirmar a folha de rescisão complementar, siga os passos abaixo:

**(1)** Avalie o calculo que esta tentando salvar, verifique se tem duplicidade de eventos, principalmente relacionado a plano de saúde.

**(2)** Verifique se existem lançamentos duplicados na tela **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento) na referência do calculo.

**(3)** Exclua os lançamentos duplicados ou os eventos indevidos que estejam causando o erro. Para isso:

- Se a mensagem indicar **dependente não cadastrado** (ORA-20101), consulte também as competências **posteriores ao desligamento** e verifique se o evento de desconto de plano de saúde (por exemplo, o evento 524), lançado como **movimento fixo**, permanece nessas competências.
- **Exclua** os lançamentos desse evento nas competências posteriores ao desligamento e **mantenha apenas o lançamento da competência do desligamento**, que corresponde ao encerramento do vínculo com o plano de saúde.

**(4)** Após excluir os eventos indevidos, realize o recálculo da folha de rescisão complementar.

**(5)** Tente **"Confirmar a folha"** novamente. O processo deve ser concluído sem erros.

**Observação importante:** Caso a rescisão complementar tenha sido calculada em uma referência diferente da data de pagamento, certifique-se de que o processo está sendo realizado na competência correta.

Caso tenha dúvidas de como realizar o cálculo da rescisão complementar basta acessar o artigo [**Como realizar a rescisão complementar?**](https://ajuda.sankhya.com.br/hc/pt-br/articles/34436377981079-Como-realizar-a-rescis%C3%A3o-complementar)

**CAUSA**

O erro ocorre devido à presença de eventos duplicados ou lançamentos indevidos na movimentação da rescisão complementar. Isso pode acontecer quando:

- Eventos de desconto (como plano de saúde) são calculados automaticamente na competência da rescisão complementar, mesmo que não devessem estar presentes.
- Há movimentações duplicadas para o mesmo evento na folha de rescisão.
- O evento de plano de saúde, lançado como movimento fixo, **permanece nas competências posteriores ao desligamento**. Nesse caso, o sistema tenta gerar as informações do plano de saúde com uma sequência de beneficiário inexistente e retorna a mensagem de dependente não cadastrado, mesmo que o funcionário não possua dependentes vinculados ao plano.
- A rescisão foi recalculada após já ter sido enviada ao eSocial, gerando inconsistências nos lançamentos.
- A competência de cálculo não corresponde à competência de pagamento da rescisão complementar.
