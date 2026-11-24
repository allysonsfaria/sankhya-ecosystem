---
id: "8928741762839"
titulo: "Modelo de Documento 66 - Nota Fiscal de Energia Elétrica Eletrônica"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/8928741762839-Modelo-de-Documento-66-Nota-Fiscal-de-Energia-El%C3%A9trica-Eletr%C3%B4nica"
trilha: "Solução de Problemas > Configurações"
atualizado_em: "2026-10-29T01:18:10Z"
rotulos: ["Fiscal", "NF-e", "TOP", "não apagar", "Modelo 66: Nota Fiscal de Energia", "EFD Contribuições", "Artigo atualizado KCS", "CVE - KCS", "Documentos Eletrônicos", "Energia Eletrica"]
---

# Modelo de Documento 66 - Nota Fiscal de Energia Elétrica Eletrônica

Para alterar o modelo de documento das notas fiscais de energia elétrica do modelo 06 para o modelo 66 (Nota Fiscal de Energia Elétrica Eletrônica) e habilitar o preenchimento do campo **"Chave NF-e"**, realize configurações específicas no **"Tipo de Operação"** (TOP) utilizado no lançamento dessas notas.
 
O modelo 66 é utilizado para notas fiscais eletrônicas de energia elétrica e permite o registro da chave de acesso da NF-e, facilitando a escrituração fiscal e o controle das operações. Além disso, foi criado no cadastro da TOP com finalidade de preencher adequadamente a EFD Contribuições (C500) para as empresas que escrituram ou tomam créditos de operações com energia elétrica modelo 66.

### Configuração do Tipo de Operação

Acesse a tela **"Tipos de Operação"** (Financeiro » Arquivos » Cadastros » Tipos de Operação) e localize a TOP utilizada para as notas fiscais de energia elétrica.

**(1)**  Na aba **"NF-e/NFC-e/CF-e"**, localize o campo **"Modelo do Documento"** (CODMODDOC).

**(2)**  Altere o valor do campo para **"66 - Nota Fiscal de Energia Elétrica Eletrônica"**.

**(3)**  Na mesma aba, no campo **"NF-e"**, selecione **"Terceiros"**. É essa opção que libera o campo **"Chave NF-e"** no lançamento da nota.

**(4)**  Confirme a alteração e salve o registro da TOP.

### Data Histórica da TOP

A TOP guarda as configurações de forma histórica. Ao salvar a alteração, o sistema cria automaticamente uma nova versão da TOP, com a data e a hora da gravação. Não é necessário ajustar essa data.

- Notas incluídas após a alteração usam a nova configuração (modelo 66), mesmo que a data da nota seja anterior à alteração.
- Notas lançadas antes da alteração continuam com a configuração anterior (modelo 06). A alteração na TOP não atualiza essas notas.

### Preenchimento do Campo Chave NF-e

Com a TOP configurada com o modelo 66 e o campo **"NF-e"** igual a **"Terceiros"**, o campo **"Chave NF-e"** fica habilitado no lançamento das notas fiscais de energia elétrica e passa a ser obrigatório.

### Observações Importantes

- O modelo 06 refere-se à Nota Fiscal Conta de Energia Elétrica em papel, enquanto o modelo 66 é a versão eletrônica.
- Solicite a alteração do modelo de documento à sua contabilidade e verifique se está de acordo com as obrigações fiscais da empresa.
- Certifique-se de que todas as notas fiscais de energia elétrica sejam lançadas com a TOP correta para garantir a escrituração fiscal adequada.
- A chave de acesso da NF-e é essencial para validação e consulta da nota fiscal junto à SEFAZ.
- Para mais informações sobre a geração do C500, acesse: [O que é necessário para um documento ser apresentado no Registro C500 - EFD Contribuições?](https://ajuda.sankhya.com.br/hc/pt-br/articles/360051122833)
- Notas com modelo 66 não são exportadas para o arquivo Sintegra, visto que não está previsto no manual do SINTEGRA esse modelo de nota.
