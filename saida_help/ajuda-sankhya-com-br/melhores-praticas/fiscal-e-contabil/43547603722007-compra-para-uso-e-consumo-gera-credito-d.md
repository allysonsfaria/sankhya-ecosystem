---
id: "43547603722007"
titulo: "Compra para uso e consumo gera crédito de ICMS no Livro de Entradas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43547603722007-Compra-para-uso-e-consumo-gera-cr%C3%A9dito-de-ICMS-no-Livro-de-Entradas"
trilha: "Melhores Práticas > Fiscal e Contábil"
atualizado_em: "2026-10-26T20:25:41Z"
rotulos: ["Artigo criado KCS", "Fiscal/Contábil - KCS"]
---

# Compra para uso e consumo gera crédito de ICMS no Livro de Entradas

**Sintoma**

A nota de compra de material para uso e consumo é lançada, mas o ICMS dela aparece como crédito no Livro de Entradas. O valor da nota não vai para a coluna “Outras”.

**Causa**

A TOP usada na compra está com o campo “Tipo de ICMS” em “Com créd/déb de imposto”. Com essa opção, o sistema entende que a compra dá direito a crédito e lança o ICMS da nota como crédito. Só que a compra para uso e consumo não dá direito a crédito de ICMS.

**Solução**

1. Acesse a tela **Tipos de Operação (TOP)** e localize a TOP usada nas compras para uso e consumo.
2. Na aba **Livro Fiscal**, no campo **Tipo de ICMS**, selecione **Sem créd/déb - Outras**.
3. Salve.

Depois disso, as notas lançadas com essa TOP vão inteiras para a coluna “Outras” do Livro de Entradas, sem crédito de ICMS.

**Importante:**

- A alteração vale só para as notas lançadas depois dela. As notas que já estavam lançadas continuam com a configuração antiga da TOP.
- Se a mesma TOP também é usada em compras que dão direito a crédito (por exemplo, mercadoria para revenda), não altere essa TOP. Crie uma TOP só para as compras de uso e consumo.
