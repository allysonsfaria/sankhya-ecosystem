---
id: "39379027883031"
titulo: "Você não possui acesso para configurar a grade\": como liberar a configuração de grades"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39379027883031-Voc%C3%AA-n%C3%A3o-possui-acesso-para-configurar-a-grade-como-liberar-a-configura%C3%A7%C3%A3o-de-grades"
trilha: "Melhores Práticas > Configurações"
atualizado_em: "2026-11-04T12:59:38Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Modo Edição", "Central de Vendas", "Artigo criado KCS", "Artigo atualizado KCS", "CVE - KCS"]
---

# Você não possui acesso para configurar a grade": como liberar a configuração de grades

Este aviso aparece quando o usuário tenta configurar a grade de uma tela no sistema Sankhya, mas não possui as permissões necessárias. Ele só é exibido quando o parâmetro **"UTLCGFACCESSGRD"** está habilitado e o usuário não tem a permissão **"Configurar"** na tela. Se o usuário já possui essa permissão e o aviso continua, verifique se a tela é uma **"Central"**. Nesse caso, a permissão deve ser concedida no **"Portal"** correspondente (veja a seção "Observações importantes sobre centrais e portais").

A configuração de acesso às grades permite que administradores controlem quais usuários podem personalizar o layout das telas, garantindo padronização quando necessário ou flexibilidade para usuários específicos.

### Quando este aviso aparece

O aviso **"Você não possui acesso para configurar a grade"** pode aparecer em diversas telas do sistema, incluindo:

- **"Portal de Pedidos"** (Comercial » Pedido Web » Portal de Pedidos) - na edição de registros.
- **"Central de Vendas"** (Comercial » Rotinas » Central de Vendas) - na aba itens, modo formulário.
- **"Portal de Cotação"** (Cotação » Rotinas » Portal de Cotação Online) - na cotação de compras.
- Outras Centrais e Portais do sistema.

### Como habilitar o acesso à configuração de grade

Para permitir que o usuário configure as grades das telas, siga os passos abaixo:

**(1)**  Acesse a tela **"Acessos"** (Configurações » Controle de Acesso » Acessos).

**(2)**  Localize o usuário ou grupo de usuários que precisa ter acesso à configuração de grade.

**(3)**  Selecione a rotina ou módulo específico onde o usuário precisa configurar a grade. **Nas Centrais, selecione o Portal correspondente** (por exemplo, para a **"Central de Vendas"**, selecione o **"Portal de Vendas"**).

**(4)**  Habilite a opção **"Configurar"** para o usuário ou grupo selecionado.

**(5)**  Salve as alterações e oriente o usuário a desconectar e reconectar no sistema para que as permissões sejam aplicadas.

**Alternativa:** se a empresa não precisa restringir quem configura as grades, acesse a tela de **"Preferências"** (Configurações » Avançado » Preferências) e desabilite o parâmetro **"UTLCGFACCESSGRD - Usa permissão de acesso de Configurar para grid"**. Com ele desabilitado, todos os usuários podem configurar as grades, com ou sem a permissão **"Configurar"**.

### Como funciona o controle de configuração de grade

Quando o parâmetro **UTLCGFACCESSGRD** está habilitado, o sistema passa a respeitar as permissões configuradas na tela de **"Acessos"**. Isso significa que:

- Usuários com a permissão **"Configurar"** poderão personalizar as grades das telas.
- Usuários sem a permissão visualizarão apenas a configuração padrão definida pelo usuário **"SUP"**. Se o SUP não tiver configurado a grade, é exibido o layout original da tela.
- Qualquer configuração de grade realizada anteriormente por usuários sem permissão será ignorada, e a configuração do **"SUP"** será carregada.

Quando o parâmetro está desabilitado (padrão do sistema), todos os usuários podem configurar as grades e o aviso não é exibido. O usuário **"SUP"** sempre pode configurar.

A partir da versão 4.35, a configuração do **formulário** (modo formulário) segue a mesma regra, mas é controlada por um parâmetro próprio: **"UTLCGFACCESSFRM - Usa permissão de acesso de Configurar para form"**.

### Configuração padrão pelo usuário SUP

Com o parâmetro **UTLCGFACCESSGRD** habilitado, para garantir que todos os usuários sem permissão de configuração visualizem um layout padronizado, o usuário **"SUP"** deve configurar a grade da forma desejada. Esta configuração servirá como padrão para todos os usuários que não possuem a permissão **"Configurar"**.

**(1)**  Acesse o sistema com o usuário **"SUP"**.

**(2)**  Abra a tela desejada e configure a grade conforme o layout padrão necessário.

**(3)**  Remova a permissão **"Configurar"** dos usuários que devem visualizar apenas o layout padrão.

### Observações importantes sobre centrais e portais

Nas **"Centrais"**, o sistema não verifica a permissão **"Configurar"** da própria Central, e sim a do **"Portal"** correspondente. Por isso, conceda a permissão no Portal, conforme a correspondência:

- **"Central de Vendas"** → **"Portal de Vendas"**.
- **"Central de Compras"** → **"Portal de Compras"**.
- **"Central de Movimentações Internas"** → **"Portal de Movimentações Internas"**.
- **"Central de Produção"** → **"Ordens de Produção"**.

Além disso, há uma configuração diferente para cada **"Tipo de Movimento"**. Quando uma configuração específica não é encontrada pelo sistema, ele utilizará a configuração padrão.
