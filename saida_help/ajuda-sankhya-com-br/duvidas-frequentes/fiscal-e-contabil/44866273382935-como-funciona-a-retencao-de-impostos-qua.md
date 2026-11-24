---
id: "44866273382935"
titulo: "Como funciona a retenção de impostos quando o campo \"Grupo Vlr Mínimo do Imposto\" é utilizado?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44866273382935-Como-funciona-a-reten%C3%A7%C3%A3o-de-impostos-quando-o-campo-Grupo-Vlr-M%C3%ADnimo-do-Imposto-%C3%A9-utilizado"
trilha: "Dúvidas Frequentes > Fiscal e Contábil"
atualizado_em: "2026-11-10T20:02:26Z"
rotulos: ["Artigo criado KCS", "Fiscal/Contábil - KCS"]
---

# Como funciona a retenção de impostos quando o campo "Grupo Vlr Mínimo do Imposto" é utilizado?

### Por que os impostos não estão sendo deduzidos individualmente?

Quando o campo **"Grupo Vlr Mínimo do Imposto"** é utilizado no cadastro dos impostos, a validação do valor mínimo deixa de ocorrer individualmente e passa a considerar a **soma dos valores calculados dos impostos pertencentes ao mesmo grupo**.

Isso significa que, mesmo que um imposto tenha atingido seu valor mínimo individual, a dedução dependerá de a soma dos impostos do grupo atingir o valor mínimo total estabelecido.

### Como funciona o cálculo por grupo?

Considere o seguinte exemplo:

Existem três impostos cadastrados, todos vinculados ao grupo **AGREGADO**:

| Imposto | Vlr. Mínimo do Imposto |
| --- | --- |
| Imposto 1 | R$ 1,40 |
| Imposto 2 | R$ 6,45 |
| Imposto 3 | R$ 2,15 |
| **Total do grupo** | **R$ 10,00** |

Nesse cenário, o sistema considera o valor mínimo total de **R$ 10,00** para realizar a retenção dos impostos vinculados ao grupo.

- **Quando a soma dos valores calculados atingir ou ultrapassar R$ 10,00:** a retenção poderá ocorrer, conforme a configuração de cada imposto.
- **Quando a soma dos valores calculados for inferior a R$ 10,00:** nenhum dos valores será deduzido.

Portanto, a validação não considera se cada imposto atingiu seu valor mínimo individualmente, mas sim se o valor total calculado para o grupo alcançou o mínimo estabelecido.

### Orientação

Ao identificar que um imposto não está sendo deduzido individualmente, verifique se o campo **"Grupo Vlr Mínimo do Imposto"** está preenchido no cadastro dos impostos.

Caso os impostos pertençam ao mesmo grupo, confira a soma dos valores calculados e compare com o valor mínimo total do grupo. Verifique também as configurações de subtração na nota e nas respectivas origens financeiras e de estoque.

Se o valor mínimo do grupo não for atingido, a ausência da dedução está de acordo com o comportamento esperado do sistema.
