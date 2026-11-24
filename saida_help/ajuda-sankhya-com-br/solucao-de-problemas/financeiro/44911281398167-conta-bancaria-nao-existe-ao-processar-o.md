---
id: "44911281398167"
titulo: "Conta bancária não existe ao processar o arquivo de retorno (Conta Bancária não existe: PK[0])"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44911281398167-Conta-banc%C3%A1ria-n%C3%A3o-existe-ao-processar-o-arquivo-de-retorno-Conta-Banc%C3%A1ria-n%C3%A3o-existe-PK-0"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-19T18:10:59Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS", "Pode ser publicado"]
---

# Conta bancária não existe ao processar o arquivo de retorno (Conta Bancária não existe: PK[0])

**Mensagem**

Conta Bancária não existe: PK[0]

**Situação**

Ao processar o arquivo de retorno bancário (por exemplo, da Caixa Econômica), o sistema apresenta a mensagem **"ERRO NA BAIXA"** com a informação de que a conta bancária não existe. Com isso, a baixa dos títulos não é realizada.

**Solução**

**(1)** Acesse a tela **"Contas"** (Configurações » Cadastros » Bancários » Contas) e localize a conta bancária utilizada na baixa.

**(2)** Compare o número informado no campo **"Conta"** com o número da conta presente no arquivo de retorno. O arquivo traz o número da conta seguido do dígito verificador, **sem separador**. Exemplo: o arquivo traz **123456** (conta 12345 e dígito 6), mas o cadastro está como **12345-6**.

**(3)** **Remova o hífen** do número da conta no cadastro e mantenha o dígito verificador, de modo que o formato fique igual ao do arquivo de retorno. Exemplo: altere **12345-6** para **123456**.

**(4)** Salve o cadastro da conta.

**(5)** **Processe novamente** o arquivo de retorno e confirme que a baixa dos títulos é realizada sem a mensagem de erro.

**Dica:** se o mesmo layout de retorno processa corretamente o arquivo de outra conta, a configuração do layout não é a causa. Nesse caso, concentre a verificação no formato do número da conta cadastrada.

**Causa**

O número da conta bancária cadastrado no sistema está em formato diferente do número lido no arquivo de retorno. O cadastro contém hífen entre a conta e o dígito verificador (exemplo: **12345-6**), enquanto o arquivo informa o número sem separador (exemplo: **123456**). Por causa dessa divergência, o sistema não localiza a conta durante o processamento e apresenta a mensagem de erro.
