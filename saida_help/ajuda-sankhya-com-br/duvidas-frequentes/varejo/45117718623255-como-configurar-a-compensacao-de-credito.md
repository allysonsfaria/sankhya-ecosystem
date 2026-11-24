---
id: "45117718623255"
titulo: "Como configurar a compensação de crédito do cliente por empresa no PDV Web?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117718623255-Como-configurar-a-compensa%C3%A7%C3%A3o-de-cr%C3%A9dito-do-cliente-por-empresa-no-PDV-Web"
trilha: "Dúvidas Frequentes > Varejo"
atualizado_em: "2026-11-23T13:54:24Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# Como configurar a compensação de crédito do cliente por empresa no PDV Web?

A compensação de crédito por empresa é realizada conforme a configuração do parâmetro **Compensar títulos somente na mesma Empresa - COMPTITEMP**.

Esse parâmetro define se, durante a confirmação de uma nota nas Centrais e/ou PDV, o sistema deve considerar somente os títulos da mesma empresa da nota ou os créditos do parceiro em todas as empresas.

### **(1)** Como funciona a compensação de crédito por empresa?

O comportamento da compensação depende da configuração do parâmetro **COMPTITEMP**:

- **Parâmetro ligado:** o sistema compensa somente os títulos pertencentes à mesma empresa da nota.
- **Parâmetro desligado:** o sistema considera a somatória dos títulos de crédito do parceiro em todas as empresas, independentemente da empresa informada no cabeçalho da nota.

Portanto, se a compensação passou a considerar os créditos de todas as empresas, verifique se o parâmetro **COMPTITEMP** está desligado. Esse é o comportamento esperado nessa configuração.

### **(1)** Como ajustar o parâmetro COMPTITEMP:

Para alterar o comportamento da compensação, siga as orientações:

**(1)** Acesse **Configurações » Avançado » Preferências** e localize o parâmetro **Compensar títulos somente na mesma Empresa - COMPTITEMP**.

**(2)** Configure o parâmetro conforme o comportamento desejado:

- Ligue o parâmetro para compensar somente títulos da mesma empresa da nota.
- Desligue o parâmetro para considerar os créditos do parceiro em todas as empresas.

**(3)** Salve a alteração e realize uma nova venda para validar o comportamento da compensação.

### **(1)** Como funciona a compensação pela empresa das parcelas da nota?

Também é possível configurar a compensação considerando a empresa vinculada às parcelas da nota, por meio do parâmetro **Compensar Tít. por empresa das parcelas da nota? - COMPTITPOREMP**.

Quando esse parâmetro está ligado:

- A compensação considera somente créditos e débitos da mesma empresa das parcelas da nota.
- Se a nota tiver parcelas de uma empresa diferente daquela à qual o parceiro pertence, a compensação não será realizada, mesmo que ele possua crédito ou débito suficiente para cobrir o valor total da nota.
- O parâmetro **COMPTITEMP** não é considerado nessa rotina.

Quando o parâmetro **COMPTITPOREMP** está desligado, o sistema mantém o comportamento atual da compensação.

**Importante!** Títulos financeiros com referência à GNRE são desconsiderados na compensação, independentemente da configuração do parâmetro **COMPTITPOREMP**.
