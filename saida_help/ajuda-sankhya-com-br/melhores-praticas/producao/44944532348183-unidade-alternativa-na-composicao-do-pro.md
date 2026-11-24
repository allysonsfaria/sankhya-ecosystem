---
id: "44944532348183"
titulo: "Unidade alternativa na Composição do Produto: Como evitar Divergência no apontamento?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44944532348183-Unidade-alternativa-na-Composi%C3%A7%C3%A3o-do-Produto-Como-evitar-Diverg%C3%AAncia-no-apontamento"
trilha: "Melhores Práticas > Produção"
atualizado_em: "2026-11-16T14:43:16Z"
rotulos: ["Composição do Produto", "Unidade Alternativa", "Artigo criado KCS", "Produção - KCS", "consumo errado", "apontamento incorreto"]
---

# Unidade alternativa na Composição do Produto: Como evitar Divergência no apontamento?

Uma regra de conversão incorreta na unidade alternativa da MP, definida no Cadastro de Produtos, faz a OP calcular e baixar quantidades erradas. Isso pode causar estoque insuficiente com saldo disponível, consumo maior que o apontado, custo elevado do PA e o erro “Produto não possui unidade alternativa!”.

### Como o sistema converte a quantidade da MP

O estoque da MP é controlado na unidade padrão. Se a composição usa outra unidade, o sistema converte a quantidade pela regra da aba **“Unidades Alternativas”** do produto, e esse valor convertido vale para cada apontamento do material, a validação de estoque e a nota de produção.

Use unidade alternativa apenas quando a fórmula for definida nela e a conversão estiver correta.

### Cenários que geram divergência

Situações de configuração identificadas:

| **Cenário** | **Exemplo** | **Sintoma** |
| --- | --- | --- |
| Unidade alternativa com operação **Dividir** e quantidade incorreta informada na composição | Unidade padrão KG; unidade alternativa GR com operação Multiplicar. Ao apontar 0,002 GR, o sistema considera 0,002 \* 1.000 = 2 KG. | "Estoque insuficiente" no apontamento, mesmo com saldo do produto e lote. |
| Unidade alternativa **igual à unidade padrão** com quantidade diferente de 1 | Unidade padrão KG e unidade alternativa KG com quantidade 1,80 KG multiplicando. Apontados 30,1065 KG, a nota de produção leva 30,1065 × 1,80 = 54,19 KG. | Consumo de MP na nota de produção maior que o apontado e custo do PA elevado. |
| Unidade informada na composição **não cadastrada** no produto | A MP está na composição com uma unidade que não existe na aba Unidades Alternativas do produto. | Mensagem "Produto não possui unidade alternativa!" ao lançar a OP. |

**Importante:** inativar a unidade alternativa igual à unidade padrão não elimina a conversão, pois o sistema continua considerando o registro. Caso a unidade já tenha sido movimentada, o cadastro não permite excluí-la.

Valide o melhor valor para o parâmetro **DECVLRVOLALT - Decimais p/ cálculo de Volume Alternativo,** pois irá interefir quando a unidade padrão e alternativa são iguais.

### Boas práticas de configuração

Recomendações para que a quantidade da composição seja respeitada na OP.

**(1)** Na tela **"Composição do Produto"** (Produção » Cadastros » Composição do Produto), aba Matérias-Primas, informe preferencialmente a **unidade padrão** da MP. Utilize unidade alternativa somente quando a fórmula for definida nessa unidade.

**(2)** No **Cadastro de Produtos** (Configurações » Cadastros » Produtos), aba Unidades Alternativas, confira se a operação (Dividir ou Multiplicar) e a Quantidade representam a conversão real para o produto utilizado.

**(3)** Não cadastre como unidade alternativa a mesma unidade definida como padrão. Se o registro já existir e tiver sido movimentado, ajuste a Quantidade para 1 ou avalie duplicar o produto sem essa unidade alternativa e inativar o produto original.

Garanta que toda unidade utilizada na composição esteja cadastrada nas Unidades Alternativas do produto.

### Como validar e corrigir OPs já impactadas

Compare a quantidade apontada em **“Operações de Produção”** com a da MP na nota de produção, refazendo a conta com a regra da unidade alternativa: se coincidir com a nota, o problema é de configuração. Após corrigir o cadastro, valide com uma nova OP(Para testes realizar em ambiente de testes). Para OPs já finalizadas, regularize por um processo de [Desmonte](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045111693-Processo-de-Desmonte) ou por ajuste de estoque do inventário.

###
