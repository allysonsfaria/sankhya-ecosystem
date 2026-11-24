---
id: "44793077452951"
titulo: "Por que a exportação em PDF da Movimentação Financeira não traz todas as colunas da grade?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793077452951-Por-que-a-exporta%C3%A7%C3%A3o-em-PDF-da-Movimenta%C3%A7%C3%A3o-Financeira-n%C3%A3o-traz-todas-as-colunas-da-grade"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-19T18:03:41Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que a exportação em PDF da Movimentação Financeira não traz todas as colunas da grade?

Ao exportar a grade da **"Movimentação Financeira"** em PDF, o arquivo não traz todas as colunas exibidas na tela. Em um caso analisado, o PDF apresentou as colunas apenas até **"Vencimento"**, e informações como **"Nosso Número"** e **"Dias de Atraso"** ficaram de fora.

### Por que acontece

O formato PDF tem espaço limitado na largura da página. Quando a grade tem muitas colunas visíveis, as que não cabem na página não são apresentadas no arquivo. A exportação em planilha não tem essa limitação e mantém todas as colunas da grade.

No teste abaixo, a grade tinha colunas como "Dt. Vencimento", "Vlr do Desdobramento", "Valor Líquido", "Tipo de Título", "Conta Bancária" e "Natureza", mas o PDF exportado trouxe apenas **"Nro Nota"**, **"Cód. Empresa"**, **"Nro Único"** e **"Cód. Parceiro"**.

![Imagem 1: No teste abaixo, a grade tinha colunas como "Dt. Vencimento", "Vlr do Desdobramento", "Valor Líquido", "Tipo de…](https://ajuda.sankhya.com.br/hc/article_attachments/45036390625943)

### Como exportar todas as colunas

1. Acesse **Financeiro » Rotinas » Movimentação Financeira** e filtre os títulos desejados.
2. Selecione os títulos na grade. Para exportar todos, use **"Selecionar todos os registros"**.
3. Clique no botão de exportação, na barra de ações da grade, e escolha **"Planilha (.xls)"** ou **"Planilha (.xlsx)"**. As opções **"Somente a página atual"** e **"Todos os registros"** também permitem escolher o alcance da exportação.

   ![Imagem 2: Clique no botão de exportação, na barra de ações da grade, e escolha "Planilha (.xls)" ou "Planilha (.xlsx)" . As…](https://ajuda.sankhya.com.br/hc/article_attachments/45036371340823)
4. Abra o arquivo gerado e confira se as colunas aparecem completas.

### Observações

- Se for necessário enviar o relatório em PDF, deixe visíveis na grade apenas as colunas essenciais antes de exportar, ou exporte em planilha e converta o arquivo para PDF depois.
- A opção **"Enviar por email..."**, no mesmo menu, permite enviar o arquivo exportado diretamente.

### Artigos relacionados

- [Movimentação Financeira](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045114753)
