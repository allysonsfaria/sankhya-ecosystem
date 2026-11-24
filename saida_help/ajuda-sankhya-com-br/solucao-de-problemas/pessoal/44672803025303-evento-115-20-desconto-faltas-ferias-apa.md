---
id: "44672803025303"
titulo: "Evento 115.20 (Desconto Faltas Férias) aparece indevidamente no TRCT sem compor o cálculo da rescisão"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44672803025303-Evento-115-20-Desconto-Faltas-F%C3%A9rias-aparece-indevidamente-no-TRCT-sem-compor-o-c%C3%A1lculo-da-rescis%C3%A3o"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T18:34:26Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento 115.20 (Desconto Faltas Férias) aparece indevidamente no TRCT sem compor o cálculo da rescisão

Por que o evento 115.20 aparece no holerite de rescisão (TRCT) sem compor o cálculo?

O evento **115.20 (Desconto Faltas Férias)** pode aparecer no holerite de rescisão e no **TRCT** mesmo sem compor o cálculo e sem constar no **"Gerenciador de Folhas"**. Isso ocorre por uma **inconsistência na configuração da aba "TRCT"** da tela **"Regra de Cálculos"**: o código 115.20 tem eventos vinculados, e já existe um cadastro de faltas que utiliza o código **115.2**.

### Como corrigir a exibição do evento 115.20

Remova os eventos vinculados ao código 115.20 na aba "TRCT" e emita o TRCT novamente.

**(1)** Acesse a tela **"Regra de Cálculos"** (Pessoal+ » Cadastros » Regras de Cálculo).

**(2)** Clique na aba **"TRCT"** e localize o código **115.20**.

**(3)** **Exclua os eventos vinculados** a essa rubrica.

![Imagem 1: (3) Exclua os eventos vinculados a essa rubrica.](https://ajuda.sankhya.com.br/hc/article_attachments/45244918719383)

**(4)** Emita um novo TRCT e confira se o evento 115.20 deixou de ser apresentado e se os valores estão corretos.

### Por que o problema acontece

O código 115.20 conflita com um cadastro de faltas que já utiliza o código 115.2.

Na situação analisada, a aba **"TRCT"** da tela **"Regra de Cálculos"** mantinha eventos vinculados à rubrica **115.20**. Como já existia um **cadastro de faltas com o código 115.2**, a configuração ficou inconsistente e o evento passou a ser exibido nos documentos de rescisão, mesmo sem compor o cálculo.

Se o evento continuar aparecendo após o ajuste, verifique se há outros cadastros utilizando códigos semelhantes ao 115.20.
