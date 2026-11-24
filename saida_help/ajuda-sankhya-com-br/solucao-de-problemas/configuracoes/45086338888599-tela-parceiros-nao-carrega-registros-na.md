---
id: "45086338888599"
titulo: "Tela Parceiros não carrega registros na consulta: verifique o filtro da configuração da tela"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45086338888599-Tela-Parceiros-n%C3%A3o-carrega-registros-na-consulta-verifique-o-filtro-da-configura%C3%A7%C3%A3o-da-tela"
trilha: "Solução de Problemas > Configurações"
atualizado_em: "2026-11-22T23:14:44Z"
rotulos: ["Artigo criado KCS", "CVE - KCS"]
---

# Tela Parceiros não carrega registros na consulta: verifique o filtro da configuração da tela

Por que a tela **"Parceiros"** não exibe nenhum registro ao realizar a consulta?

Quando a tela **"Parceiros"** (Configurações » Cadastros » Parceiros) não carrega nenhum registro na consulta, a causa pode ser um **filtro configurado na configuração da tela**. Isso ocorre porque o sistema respeita as condições estabelecidas nesses filtros e exibe apenas os parceiros que atendem a todos os critérios definidos. Portanto, caso nenhum parceiro corresponda às condições configuradas, nenhum registro será apresentado na tela.

O comportamento é o mesmo nos layouts **Interface 2016 (HTML5)** e **Interface 2010 (Flex)**. Por isso, limpar o cache do navegador e o cache de parâmetros **não resolve** esse cenário.

### Como remover o filtro da configuração da tela

Remova o filtro para que a consulta volte a exibir todos os parceiros.

**(1)** Acesse a tela **"Parceiros"**.

**(2)** Abra a **configuração da tela** e verifique se existe algum **filtro configurado**.

![Imagem 1: (2) Abra a configuração da tela e verifique se existe algum filtro configurado .](https://ajuda.sankhya.com.br/hc/article_attachments/45228695525655)

**(3)** **Remova o filtro** encontrado.

**(4)** Realize a consulta novamente e confirme que **todos os parceiros** são exibidos.

**Observação**: Na tela **Parceiros**, existe também uma outra opção para inclusão de filtros, conforme demonstrado abaixo. Portanto, verifique se há algum filtro configurado nessa opção, pois ele também pode restringir os registros exibidos na consulta.

![Imagem 2: Observação : Na tela Parceiros , existe também uma outra opção para inclusão de filtros, conforme demonstrado abaixo.…](https://ajuda.sankhya.com.br/hc/article_attachments/45228689968151)

### Outra causa: restrição de acesso a parceiros no cadastro do usuário

Se não houver filtro na configuração da tela, verifique as restrições do usuário.

Se **apenas alguns parceiros** não aparecem na busca, verifique o cadastro do usuário. Acesse a tela **"Usuários"** (Configurações » Controle de Acesso » Usuários) e abra a aba **"Segurança"**. No grupo **"Acesso a parceiros"**, confira se as opções **"Inibe cliente"** e **"Inibe fornecedor"** estão marcadas. Com essas opções ativas, o sistema **oculta do usuário** os parceiros cadastrados como cliente e/ou fornecedor.
