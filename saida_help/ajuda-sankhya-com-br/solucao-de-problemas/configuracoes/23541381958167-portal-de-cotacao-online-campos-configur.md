---
id: "23541381958167"
titulo: "Portal de Cotação Online: campos configurados não aparecem para o fornecedor"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/23541381958167-Portal-de-Cota%C3%A7%C3%A3o-Online-campos-configurados-n%C3%A3o-aparecem-para-o-fornecedor"
trilha: "Solução de Problemas > Configurações"
atualizado_em: "2026-11-04T13:29:20Z"
rotulos: ["Configuração", "Cotação", "Portal de Vendas", "Preferências", "Erro", "Artigo atualizado KCS", "CVE - KCS"]
---

# Portal de Cotação Online: campos configurados não aparecem para o fornecedor

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/23541381944343) **MENSAGEM:**

Itens da cotação não estão sendo apresentados no Portal de Cotação Online ao enviar para o fornecedor.

![Imagem 2: Itens da cotação não estão sendo apresentados no Portal de Cotação Online ao enviar para o fornecedor.](https://ajuda.sankhya.com.br/hc/article_attachments/44767386255511)

![Imagem 3: SOLUÇÃO:](https://ajuda.sankhya.com.br/hc/article_attachments/23541428797079)**SOLUÇÃO:**

**(1)** Com o usuário **SUP**, acesse a tela **"Cotação"** (Cotação » Rotinas » Cotação), clique no botão **"Outras opções..."** (indicado por uma seta na imagem) e selecione a opção **"Preferências"**.

**(2)** Na seção **"Configuração do Portal Online"**, confira as listas **"Campos do formulário"** e **"Campos da grade"**. Elas definem quais informações o fornecedor vê e preenche no portal. Se campos importantes tiverem sido removidos (por exemplo, a descrição do produto ou o preço), eles deixam de aparecer. A lista **"Campos aba Dados Cotação"** é usada somente quando a cotação trabalha no modo cabeçalho.

**(3)** Adicione os campos desejados ou clique em **"Restaurar Padrão"**, que volta essas duas listas para os campos padrão do sistema. Atenção: o "Restaurar Padrão" também desmarca a opção "Utiliza Tipos de Negociação"; se a empresa usa essa opção, marque-a novamente.

**(4)** Clique em **"Salvar"**.

**(5)** **Abra o link da cotação (ou atualize a página)** para que as informações sejam apresentadas.

A configuração deve ser realizada na tela de Cotação em **HTML5**. **Observação:** o processo deve ser realizado com usuário **SUP**.

O Portal de Cotação Online usa somente a configuração salva nas Preferências do usuário **SUP**; as Preferências de outros usuários não são consideradas. Mesmo que os campos estejam preenchidos nas Preferências do seu usuário, **confira e restaure o padrão também no usuário SUP**.

![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/23541428801175)**CAUSA:**

A configuração do Portal Online salva nas Preferências do usuário SUP está com campos faltando. O portal exibe somente os campos dessa configuração.
