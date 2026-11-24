---
id: "44975932900759"
titulo: "Aviso ao Gerar Necessidade de Compra para PI no MRP"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44975932900759-Aviso-ao-Gerar-Necessidade-de-Compra-para-PI-no-MRP"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-16T15:07:27Z"
rotulos: ["Artigo criado KCS", "Produção - KCS", "MRP", "PI", "gerar compra"]
---

# Aviso ao Gerar Necessidade de Compra para PI no MRP

**Mensagem**

Não foi gerada necessidade de compra para o(s) produto(s) intermediário(s) XYZ, pois são atendidos pela produção planejada no plano (tipo Sub-ordem).

 **Situação**

Ao tentar gerar uma compra no MRP de um PI (produto intermediário) que é produzido, o sistema exibe a mensagem acima. Esse comportamento é esperado quando o PI está configurado como **Sub-ordem**, pois nesse caso o produto não pode ser comprado pelo MRP, já que sua necessidade é atendida por produção.

 **Solução**

Caso o PI necessita ser comprado, a configuração do **Tipo do PI = Estoque,** pois desta forma, não é atendido pela produção.

**(1)** Acesse a tela **"Composição do Produto"** (Produção » Cadastros » Composição do Produto) aba **Matérias-Primas** > botão **Outras Opções...** > **Configurações do PI.**

**(2)** O campo **Tipo do PI** precisa estar igual a **Estoque.**

**(3)** Retorne à tela "**Planejamento de Produção (MRP I)"** (Produção » Rotinas » Planejamento de Produção (MRP I)) e clique no botão **Reprocessar MPS** e acesse o botão **MRP** novamente. 

**(4)** Selecione o PI que há necessidade de compra e clique no botão **Gerar Compra**, será apresentada a mensagem de confirmação e a matriz da Análise de Giro para qual foi gerada a necessidade.

**Causa**

Ocorre quando o PI (produto intermediário) está configurado como Sub-ordem, desta forma ele não pode ser comprado por ter necessidade de produção.
