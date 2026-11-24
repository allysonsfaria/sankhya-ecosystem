---
id: "39384637249559"
titulo: "Relatórios por Natureza: como filtrar intervalo de naturezas junto com empresa."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39384637249559-Relat%C3%B3rios-por-Natureza-como-filtrar-intervalo-de-naturezas-junto-com-empresa"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-10T18:41:11Z"
rotulos: ["Configuração", "Empresa", "Relatórios Gerenciais", "Financeiro", "Natureza", "Artigo criado KCS", "Financeiro - KCS"]
---

# Relatórios por Natureza: como filtrar intervalo de naturezas junto com empresa.

Como aplicar corretamente filtros de intervalo de naturezas combinados com filtros de empresa nos relatórios financeiros?

Ao gerar relatórios financeiros para auditoria ou análise gerencial, é comum a necessidade de filtrar informações por **intervalos de naturezas** combinados com **filtros de empresa**. No entanto, o sistema apresenta uma **limitação técnica** que impede a aplicação simultânea desses dois tipos de filtro quando utilizado o filtro avançado personalizado.

Este artigo explica o comportamento atual do sistema, as alternativas disponíveis e as melhores práticas para obter os resultados desejados nos relatórios **"Sintético por Natureza"** e **"Analítico por Natureza"** (Financeiro Relatórios Gerenciais).

### Comportamento Atual do Sistema

O sistema possui uma limitação técnica nos filtros avançados personalizados dos relatórios financeiros. O **filtro de intervalo** (utilizando sintaxe como 2020000:2029999) é suportado apenas para os campos:

- **Centro de Resultado (CR)**
- **Projeto**
- **Natureza**

Quando você tenta **combinar o filtro de intervalo de naturezas com o filtro de empresa** no filtro personalizado, o sistema não processa corretamente a restrição, resultando em:

- Naturezas fora do intervalo especificado aparecem no relatório
- Naturezas que deveriam ser excluídas são exibidas
- Inconsistências nos valores apresentados, especialmente em lançamentos com rateio

### Problema com Lançamentos Rateados

Um agravante dessa limitação ocorre quando há **lançamentos financeiros com rateio**. A lógica interna do relatório, ao processar dados da tabela **TGFRAT** (rateios), realiza consultas paralelas que **não herdam corretamente o filtro aplicado** na tabela principal (VGFFIN/Financeiro).

Isso significa que:

- O filtro funciona na query principal
- Mas é ignorado na composição dos saldos rateados
- Resultando em valores divergentes e naturezas indesejadas no relatório

### Soluções Alternativas Recomendadas

Para contornar essa limitação e obter os resultados desejados, utilize uma das seguintes abordagens:

**Solução 1: Inversão dos Filtros**

Utilize o **filtro externo** (filtros padrão da tela) para selecionar as naturezas e o **filtro personalizado** apenas para a empresa:

Acesse o relatório **"Sintético por Natureza"** (Financeiro Relatórios Gerenciais Sintético por Natureza).
 No **filtro padrão** da tela, localize o campo **"Natureza"** e selecione manualmente todas as naturezas desejadas. 
 No **"Filtro Personalizado"**, aplique apenas o filtro de empresa utilizando a sintaxe: **Financeiro.CODEMP = 1** (substitua "1" pelo código da empresa desejada).
 Gere o relatório normalmente.

**Solução 2: Seleção Manual de Naturezas**

Se o intervalo de naturezas for extenso, mas ainda gerenciável:

No filtro padrão, clique no campo **"Natureza"**.
 Selecione a primeira natureza do intervalo desejado.
 Mantenha pressionada a tecla **SHIFT** e clique na última natureza do intervalo para selecionar todas as naturezas entre elas.
 Se necessário excluir naturezas específicas, mantenha pressionada a tecla **CTRL** e clique nas naturezas que deseja remover da seleção.
 Aplique o filtro de empresa no **"Filtro Personalizado"** conforme orientado na Solução 1.

**Solução 3: Configuração de Graus (para Relatório Sintético)**

Para o relatório **"Sintético por Natureza"**, verifique se os **graus configurados** estão abrangendo corretamente todas as naturezas desejadas:

Acesse a tela de configuração de **"Máscara para Natureza"** (Configurações » Avançado » Máscaras » Máscara para Natureza).
 Revise os graus configurados para garantir que incluam todas as naturezas do intervalo desejado.
 Ajuste os graus conforme necessário para abranger o intervalo correto.

### Diferenças entre Relatórios Analítico e Sintético

É importante compreender que os relatórios **"Analítico por Natureza"** e **"Sintético por Natureza"** podem apresentar valores diferentes se não estiverem com as mesmas configurações de filtro:

- O **Analítico** permite filtros personalizados mais detalhados
- O **Sintético** depende da configuração de graus de natureza
- Ambos devem ter os mesmos filtros de empresa, período e naturezas para apresentar valores consistentes

### Importante Saber

Este comportamento é uma **característica padrão do sistema**, não se tratando de um erro de processamento. A arquitetura atual dos relatórios financeiros foi desenvolvida dessa forma, e a recomendação oficial é utilizar as soluções alternativas apresentadas acima.

Para garantir a **precisão dos relatórios**, especialmente quando há lançamentos com rateio, sempre priorize a seleção manual de naturezas no filtro padrão e utilize o filtro personalizado exclusivamente para a empresa.
