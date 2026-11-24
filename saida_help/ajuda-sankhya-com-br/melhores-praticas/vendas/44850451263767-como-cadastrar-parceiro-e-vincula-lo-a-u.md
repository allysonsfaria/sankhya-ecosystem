---
id: "44850451263767"
titulo: "Como cadastrar parceiro e vinculá-lo a uma tabela de preço"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850451263767-Como-cadastrar-parceiro-e-vincul%C3%A1-lo-a-uma-tabela-de-pre%C3%A7o"
trilha: "Melhores Práticas > Vendas"
atualizado_em: "2026-11-10T22:17:04Z"
rotulos: ["Artigo criado KCS", "CVE - KCS"]
---

# Como cadastrar parceiro e vinculá-lo a uma tabela de preço

Como cadastrar um parceiro genérico para vendas ao consumidor final e vinculá-lo a uma tabela de preço?

O parceiro genérico é cadastrado na tela **"Parceiros"** (Configurações » Cadastros » Parceiros). As **configurações fiscais** desse cadastro devem ser definidas pelo **time Fiscal** da sua empresa. Depois do cadastro, vincule o parceiro a uma tabela de preço, para que o sistema a utilize automaticamente nas negociações.

### Cadastre o parceiro genérico

Cadastre o parceiro e deixe os dados fiscais alinhados com o time Fiscal.

**(1)** Acesse a tela **"Parceiros"** (Configurações » Cadastros » Parceiros) e crie um novo cadastro.

**(2)** Selecione o **"Tipo de Pessoa"**, marque o campo **"Ativo"** e, na aba **"Identificação"**, preencha **"Nome Parceiro"**, **"Razão Social"** e **"CNPJ/CPF"**.

- Informe o CPF/CNPJ genérico conforme a orientação do time Fiscal.

**(3)** Defina o campo **"Tipo"** como **"Cliente"** e preencha os dados da aba **"Endereço"**.

**(4)** Na aba **"Fiscal"**, preencha o campo **"Classificação ICMS"** e os demais campos fiscais exatamente como o time Fiscal indicar.

**(5)** Salve o cadastro.

**Importante:** o ERP Sankhya não define por conta própria quais são as configurações fiscais corretas. Combine-as com o time Fiscal **antes** de cadastrar os parceiros e use o mesmo padrão em todas as unidades. Isso evita problemas na emissão das notas.

### Vincule o parceiro à tabela de preço

Com o parâmetro **"TIPTABPRECOS"** igual a **Parceiro/Empresa**, vincule o parceiro à tabela de preço.

**(1)** Confirme que o parâmetro **"TIPTABPRECOS"** está configurado como **Parceiro/Empresa**.

**(2)** Acesse a tela **"Tabela de Preço"** (Comercial » Arquivo » Tabelas de Preços) e selecione a tabela desejada.

**(3)** Abra a aba **"Parceiro/Empresa"** e informe o **parceiro** e a **empresa** que serão vinculados à tabela.

**(4)** Salve o registro.

### Como o sistema usa a tabela vinculada

Nas negociações, o sistema busca automaticamente a tabela de preço vinculada.

Sempre que você utilizar esse **parceiro** e essa **empresa** em uma negociação, o sistema buscará automaticamente a **tabela de preços vinculada**. 

•  **Observação:**
Se o parâmetro **Usar Tabela de Preço da Empresa? - USARCODTABEMP** estiver ligado, o sistema irá considerar a tabela de preço vinculada nas preferências da empresa do lançamento, tela Empresa (Comercial » Preferências » Empresa), aba Estoque/Preço, campo 'Tabela de preço para venda'.
