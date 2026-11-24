---
id: "44609079173655"
titulo: "Aviso \"Os parâmetros CONSIMPRETNOTA e GERIMPOSTO estão desativados\" ao salvar itens da nota"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44609079173655-Aviso-Os-par%C3%A2metros-CONSIMPRETNOTA-e-GERIMPOSTO-est%C3%A3o-desativados-ao-salvar-itens-da-nota"
trilha: "Solução de Problemas > Erros Internos"
atualizado_em: "2026-10-28T22:14:07Z"
---

# Aviso "Os parâmetros CONSIMPRETNOTA e GERIMPOSTO estão desativados" ao salvar itens da nota

**Mensagem**

Os parâmetros CONSIMPRETNOTA e GERIMPOSTO estão desativados. Isso significa que tanto a nota fiscal quanto o financeiro serão gerados com o valor bruto, ou seja, sem deduzir o valor das retenções de IRF, ISS e INSS calculadas. Se for necessário que o imposto seja deduzido, é preciso revisar a configuração desses parâmetros.

**Situação**

Ao salvar cada item de uma nota na Central de Vendas, na Central de Compras ou na Central de Mov. Internas, o sistema exibe o aviso acima, item por item. A empresa não precisa descontar as retenções de IRF, ISS e INSS e, por isso, mantém os parâmetros desligados, mas quer que o aviso pare de aparecer.

**Solução**

Não existe uma opção para desligar só esse aviso. Mas, se a TOP usada na nota não emite nota fiscal de serviço (NFS-e), basta informar isso no cadastro da TOP. Assim o aviso para de aparecer e os parâmetros continuam como estão.

Atenção: só faça o ajuste abaixo se essa TOP realmente não for usada para emitir NFS-e.

Acesse a tela **Tipos de Operação - TOP** (Comercial » Arquivo » Cadastros) e localize a TOP usada na nota em que o aviso aparece.
 Acesse a aba **NFS-e**.
 No campo **NFS-e**, selecione **Convencional (Não usa NFS-e)**.
 Salve a alteração.

**(7)** Inclua uma nova nota com essa TOP e salve um item para confirmar que o aviso não aparece mais.

**Importante:**

- **O aviso continua em notas que já existiam?** Isso é esperado. Ao alterar o campo NFS-e, o sistema cria uma nova versão da TOP, e as notas incluídas antes do ajuste continuam ligadas à versão anterior. Nessas notas, o aviso ainda aparece ao salvar itens; basta clicar em **OK**. As notas incluídas depois do ajuste não exibem mais o aviso.
- **O campo NFS-e não aparece na TOP?** Ele só fica disponível para empresas com licença de NFS-e. Sem a licença, o campo pode estar em branco, e isso também faz o aviso aparecer.
- **A TOP emite NFS-e?** Então o aviso é esperado, porque nessa operação pode haver retenção de IRF, ISS e INSS. A única forma de não exibi-lo é revisar os parâmetros GERIMPOSTO e CONSIMPRETNOTA, o que muda o valor da nota e do financeiro. Avalie a mudança com o responsável fiscal da empresa antes de fazê-la.

**Causa**

O aviso aparece a cada item salvo quando estas três condições acontecem juntas:

- o parâmetro **GERIMPOSTO** (Gerar impostos ISS, INSS e IRF no financeiro) está desligado;
- o parâmetro **CONSIMPRETNOTA** (Considerar impostos retidos no valor da nota) está desligado;
- a TOP da nota tem o campo **NFS-e** diferente de **Convencional (Não usa NFS-e)**, inclusive em branco.

O sistema não verifica se a nota tem serviços ou retenções; considera apenas essas três condições. Por isso, até TOPs só de produtos, como as de transferência, mostram o aviso se o campo NFS-e não estiver como "Convencional".
