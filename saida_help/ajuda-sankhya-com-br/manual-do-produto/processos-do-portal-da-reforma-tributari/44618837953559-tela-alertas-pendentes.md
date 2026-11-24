---
id: "44618837953559"
titulo: "Tela Alertas Pendentes"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes"
trilha: "Manual do Produto > Fiscal e Contábil > Reforma Tributária > Comece por aqui > Processos do Portal da Reforma Tributária"
atualizado_em: "2026-10-29T12:19:09Z"
---

# Tela Alertas Pendentes

**Módulo:** Livros Fiscais › Cadastros › Portal da Reforma Tributária
**Caminho de acesso:** Menu Principal › Livros Fiscais › Cadastros › Portal da Reforma Tributária › Dashboard, clique no indicador Alertas Pendentes
**Versão mínima SankhyaOm 4.36:** 4.36b88 + erpcore-module 5.9.5
**Versão mínima Livros:** 5.51.0

**Você encontra neste artigo:**

| [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#o-que-%C3%A9-e-para-que-serve)  [Listagem de Pendências](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#listagem-de-pend%C3%AAncias)     ↳ [Colunas da grade](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#colunas-da-grade) | [Catálogo de Pendências (PRT)](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#cat%C3%A1logo-de-pend%C3%AAncias-prt)  [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#pontos-de-aten%C3%A7%C3%A3o)  [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#perguntas-frequentes) |
| --- | --- |

## O que é e para que serve

A tela **Alertas Pendentes** centraliza, dentro do Portal da Reforma Tributária, as pendências fiscais sinalizadas pelos módulos do portal, cada uma identificada por um código PRT. Use a tela para localizar rapidamente qualquer pendência ativa e navegar direto para o registro de origem, sem precisar abrir cada módulo manualmente.

A tela não cria nem resolve pendências: ela apenas exibe as pendências já sinalizadas pelos módulos de origem, e deixa de exibi-las quando a condição que as gerou é resolvida.

![Dashboard do Portal da Reforma Tributária com o indicador Alertas Pendentes e a quantidade de registros de Multa e…](https://ajuda.sankhya.com.br/hc/article_attachments/44619544191255)

Indicador Alertas Pendentes no Dashboard do Portal da Reforma Tributária, que abre a tela (10/2026).

![Grade da tela Alertas Pendentes com pendências PRT0002 de títulos baixados com multa e juros](https://ajuda.sankhya.com.br/hc/article_attachments/44619530952983)

Pendências de títulos baixados com multa e juros na tela Alertas Pendentes (10/2026).

## Listagem de Pendências

Ao abrir a tela, a grade carrega automaticamente todas as pendências ativas dos módulos do Portal da Reforma Tributária. Se o mesmo evento acionar mais de um código PRT, cada código aparece como uma linha independente, com Menu de Origem e Registro próprios.

Use o campo de busca no topo da grade para filtrar as pendências por código, descrição, menu de origem ou registro.

### Colunas da grade

- **Alerta** — identificador da pendência no catálogo, por exemplo `PRT0002`
- **Descrição** — texto da pendência conforme o catálogo PRT
- **Menu de Origem** — módulo e tela onde a pendência foi sinalizada, por exemplo `Receitas › Multa e Juros`
- **Registro** — identificador do título ou do documento com a pendência
- **Ir ao registro** — ação que navega até o registro de origem

Clique em **Ir**, na coluna Ir ao registro, para navegar diretamente ao registro de origem, já aberto ou filtrado pelo identificador da coluna Registro.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#sumario)

## Catálogo de Pendências (PRT)

Hoje, os códigos ativos cobrem títulos baixados com multa e juros. Conforme outros módulos do Portal da Reforma Tributária passarem a sinalizar pendências, novos códigos serão adicionados a este catálogo.

| Pendência | Descrição | Quando acontece | Como resolver | Onde é demonstrado |
| --- | --- | --- | --- | --- |
| `PRT0001` | "Títulos com pendências" | Qualquer documento fiscal com um título vinculado marcado com pendência. | Resolver as pendências dos títulos vinculados. | Documentos › Movimento — mostra o ícone Documentos › Movimento › Detalhamento — mostra a mensagem |
| `PRT0002` | "Título foi baixado com multa e juros. É necessário gerar uma Nota de Débito." | Título baixado com multa e juros cuja coluna **Status DFe** ainda não está como **Aprovada**. | Emitir a Nota de Débito e aguardar a autorização do DFe. | Receitas › Movimento — mostra o ícone Receitas › Multa e Juros — mostra o ícone Receitas › Movimento › Detalhamento — mostra a mensagem Receitas › Multa e Juros › Detalhamento — mostra a mensagem |
| `PRT0003` | "Baixa estornada. A baixa deste título foi estornada após a emissão da Nota de Débito. Verifique se o cancelamento da nota é necessário no Portal de Vendas." | Título baixado com multa e juros, com a coluna **Status DFe** como **Aprovada**, cuja baixa foi estornada. | Cancelar a Nota de Débito no Portal de Vendas, se necessário. | Receitas › Movimento — mostra o ícone Receitas › Multa e Juros — mostra o ícone Receitas › Movimento › Detalhamento — mostra a mensagem Receitas › Multa e Juros › Detalhamento — mostra a mensagem |
| `PRT0004` | "Venda cancelada. A venda deste título foi cancelada após a emissão da Nota de Débito. Verifique se o cancelamento da nota é necessário no Portal de Vendas." | Título baixado com multa e juros, com a coluna **Status DFe** como **Aprovada**, cuja venda foi cancelada ou removida. | Cancelar a Nota de Débito no Portal de Vendas, se necessário. | Receitas › Movimento — mostra o ícone Receitas › Multa e Juros — mostra o ícone Receitas › Movimento › Detalhamento — mostra a mensagem Receitas › Multa e Juros › Detalhamento — mostra a mensagem |

O código `PRT0001`, no nível do documento, pode coexistir com um ou mais códigos `PRT0002`, `PRT0003` ou `PRT0004`, no nível do título, para o mesmo evento — cada um aparece como uma linha distinta na grade.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#sumario)

## Pontos de atenção

- A atualização das pendências segue o ciclo automático do job **-22010**, executado a cada 6 horas (04h, 10h, 16h e 22h); não há atualização em tempo real a cada ação do usuário.
- Quando uma pendência é resolvida na tela de origem, a linha correspondente só desaparece da tela Alertas Pendentes na execução seguinte desse ciclo.
- Se as pendências ou as automações relacionadas não forem atualizadas conforme esperado, verifique se o job **-22010** está listado e em execução no [Controle de Jobs](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044594634-Controle-de-Jobs).
- Uma ação manual para forçar a atualização das pendências sem aguardar o próximo ciclo automático é um incremento futuro, ainda não disponível.
- A tela não corrige pendências: a correção é feita na tela indicada pela coluna Menu de Origem.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44618837953559-Tela-Alertas-Pendentes#sumario)

## Perguntas frequentes

### Por que uma pendência que eu já resolvi ainda aparece na tela?

A atualização da tela segue o ciclo automático do job **-22010**, a cada 6 horas. A linha correspondente é removida na execução seguinte desse ciclo, não no instante em que você resolve a pendência na tela de origem. Se isso não acontecer depois de mais de um ciclo, verifique o job no [Controle de Jobs](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044594634-Controle-de-Jobs).

### O que acontece ao clicar em Ir?

Você é levado diretamente ao registro de origem indicado na coluna Menu de Origem, com o título ou o documento correspondente já aberto ou filtrado.

### Posso ter mais de uma pendência para o mesmo título?

Sim. Se o título acionar mais de um código PRT ao mesmo tempo, cada código aparece como uma linha independente na grade.
