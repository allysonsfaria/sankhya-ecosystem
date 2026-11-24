---
id: "43548352958103"
titulo: "Não é permitido configurar a opção 'Permitir apontamento de 100% de perda' em atividades pertencentes a fluxos paralelos (gateway paralelo)."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548352958103-N%C3%A3o-%C3%A9-permitido-configurar-a-op%C3%A7%C3%A3o-Permitir-apontamento-de-100-de-perda-em-atividades-pertencentes-a-fluxos-paralelos-gateway-paralelo"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-10-30T01:55:48Z"
rotulos: ["erro", "Artigo criado KCS", "Produção - KCS", "publicar processo", "publicar processo produtivo"]
---

# Não é permitido configurar a opção 'Permitir apontamento de 100% de perda' em atividades pertencentes a fluxos paralelos (gateway paralelo).

**Mensagem**

Erro: Não é permitido configurar a opção 'Permitir apontamento de 100% de perda' em atividades pertencentes a fluxos paralelos (gateway paralelo).

**Situação**

O erro ocorre quando um Processo Produtivo utiliza a configuração de **Gateway Paralelo** e uma ou mais atividades pertencentes aos fluxos paralelos estão com a opção **"Permitir apontamento de 100% de perda"** habilitada.

Essa combinação de configurações não é permitida pelo sistema, sendo necessário ajustar as atividades ou a estrutura do Processo Produtivo para solucionar a situação.

**Solução**

**(1)** Acesse a tela **Processo Produtivo (Nova)** e localize o processo que apresenta a mensagem de erro. Identifique o Gateway Paralelo e as atividades que fazem parte dos fluxos paralelos.

**(2)** Acesse as configurações das atividades envolvidas e desmarque a opção **"Permitir apontamento de 100% de perda"** nas atividades em que estiver habilitada. Após realizar o ajuste, salve as alterações e valide novamente o Processo Produtivo.

**(3)** Caso seja necessário manter a opção **"Permitir apontamento de 100% de perda"** habilitada, será necessário remover o Gateway Paralelo e reorganizar o fluxo das atividades, de modo que elas não pertençam a uma estrutura paralela.

**Causa**

A mensagem ocorre devido a uma incompatibilidade entre a configuração de **Gateway Paralelo** e a opção **"Permitir apontamento de 100% de perda"** nas atividades pertencentes aos fluxos paralelos.

O Gateway Paralelo permite estruturar atividades que podem ser executadas simultaneamente. Já a opção de apontamento de 100% de perda permite registrar a perda integral da quantidade produzida em determinada atividade.

O sistema não permite a utilização conjunta dessas configurações nas atividades envolvidas em fluxos paralelos, pois essa combinação não é suportada pelas regras de validação do Processo Produtivo, gerando erros e inconsistências na rastreabilidade do processo.
