---
id: "44941161687319"
titulo: "Erro ao carregar metadados ao abrir a tela Movimentação Financeira (br/com/sankhya/modelcore/dynaform/MovimentacaoFinanceiraDynaformHelper)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941161687319-Erro-ao-carregar-metadados-ao-abrir-a-tela-Movimenta%C3%A7%C3%A3o-Financeira-br-com-sankhya-modelcore-dynaform-MovimentacaoFinanceiraDynaformHelper"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-26T18:12:16Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Financeiro - KCS", "Pode ser publicado"]
---

# Erro ao carregar metadados ao abrir a tela Movimentação Financeira (br/com/sankhya/modelcore/dynaform/MovimentacaoFinanceiraDynaformHelper)

**Mensagem**

Erro ao carregar metadados br/com/sankhya/modelcore/dynaform/MovimentacaoFinanceiraDynaformHelper

**Situação**

O erro ocorre ao abrir a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira) no layout **Design System**, principalmente ao acessar a aba **"Entradas e Saídas"**. A mensagem impede a abertura da rotina e os títulos financeiros não são exibidos.

**Solução**

Atualize as telas do Design System e, se necessário, atualize o módulo **BFF Financeiro**.

**(1)** Acesse o sistema com o usuário **"SUP"**, que possui as permissões administrativas necessárias.

**(2)** Abra a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira) no layout **Design System**.

**(3)** No canto superior direito da tela, clique no ícone do usuário **"SUP"** e selecione a opção **"Atualizar Telas do Design System"**.

**(4)** Aguarde alguns minutos enquanto o sistema atualiza os metadados. Se surgir uma mensagem de **tempo excedido** ou outro alerta, clique em **"OK"**. Esse comportamento é esperado, e a atualização é aplicada normalmente.

**(5)** Feche completamente a tela **"Movimentação Financeira"** e abra-a novamente.

**(6)** Acesse a aba **"Entradas e Saídas"** e confirme se os títulos financeiros são exibidos corretamente.

Se o erro persistir, **atualize o módulo "BFF Financeiro"** para a versão 1.19.1 ou superior e repita o procedimento. Realize a atualização primeiro em ambiente de **teste** e, depois, em produção.

Se o erro continuar, verifique se há **filtros padrão** configurados na tela que possam causar conflito. Remova-os temporariamente e teste novamente.

**Dica:** execute o procedimento de **"Atualizar Telas do Design System"** a cada atualização do sistema, para que as telas não fiquem desatualizadas.

**Causa**

Os metadados das telas do Design System estão desatualizados em relação à versão instalada do módulo **BFF Financeiro**. Isso gera incompatibilidade na carga da tela **"Movimentação Financeira"** e causa o erro ao carregar os metadados.

O erro também ocorre quando o próprio módulo **BFF Financeiro** está **desatualizado**. Nesses casos, a **atualização do módulo** pelo usuário **"SUP"** normaliza a exibição da tela.
