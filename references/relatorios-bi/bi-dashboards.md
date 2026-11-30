# Painéis e Construtor de Componentes de BI (Sankhya OM)

O Construtor de Componentes de BI permite criar dashboards visuais, relatórios analíticos, gráficos e indicadores executivos dentro do Sankhya OM.

---

## 1. Tipos de Gadgets Disponíveis

- **Gráfico de Barras / Colunas**: Comparações categóricas (vendas por vendedor, compras por grupo).
- **Gráfico de Linha / Área**: Evolução temporal de séries financeiras ou faturamento diário.
- **Gráfico de Pizza / Rosca**: Composição percentual (despesas por natureza, vendas por estado).
- **Tabela / Grade Analítica**: Exibição detalhada de linhas com totalizadores e filtros.
- **Cartão / KPI (Indicador Numérico)**: Destaque de métricas chave (Total Faturado no Mês, Ticket Médio).

---

## 2. Parâmetros Dinâmicos e Filtros Globais

Os dashboards suportam parâmetros no cabeçalho compartilhados entre múltiplos componentes:
- `:PERIODO` (Datas De/Até com calendário nativo)
- `:CODEMP` (Seleção múltipla de empresas)
- `:CODPARC` (Pesquisa de parceiro)

### Uso no SQL do Gadget:
```sql
SELECT 
    VEND.APELIDO AS VENDEDOR,
    SUM(CAB.VLRNOTA) AS TOTAL_FATURADO
FROM TGFCAB CAB
INNER JOIN TGFVEN VEND ON VEND.CODVEND = CAB.CODVEND
WHERE CAB.TIPMOV = 'V'
  AND CAB.STATUSNOTA = 'L'
  AND CAB.DTNEG BETWEEN :PERIODO.INI AND :PERIODO.FIN
  AND (:CODEMP IS NULL OR CAB.CODEMP = :CODEMP)
GROUP BY VEND.APELIDO
ORDER BY TOTAL_FATURADO DESC
```

---

## 3. Importação e Exportação de XML de BI
- Todo painel de BI pode ser exportado em formato XML pelo Construtor de Componentes de BI.
- Para implantar o dashboard em outro ambiente ou cliente, basta importar o XML na tela **Importação de Componentes de BI**.

---

## 4. Componentes HTML5 (JSP com `<snk:load/>` ou HTML)

### Moldura do Sankhya
O Sankhya desenha uma moldura em volta de todo componente HTML5: barra cinza de título com ícones, botão de configuração GWT (`.chartConfigButton`), faixa vertical de 20px (`.VCompactBar`), deslocamento de 27px no topo e, aberto por lançador, o rodapé "Você está em uma tela personalizada". O Sankhya mede a área do gadget ao abrir, com a moldura visível, então esconder só a barra por CSS deixa faixa em branco e a última coluna cortada até maximizar.

Para remover por completo (com relayout via `resize` e `MutationObserver`), use a skill **sankhya-bi-molduraoff**: https://github.com/allysonsfaria/sankhya-bi-molduraoff

### Teto silencioso de linhas
- `executeQuery` do `<snk:load/>` devolve no máximo ~1000 linhas por chamada e descarta o resto **sem erro**.
- `JX.consultar` (`DbExplorerSP`) corta em 5000 linhas, também sem erro.
- Consultas que crescem (notas, títulos, metas) devem paginar com `ROW_NUMBER() OVER (ORDER BY <chave única>)` em páginas de 500 até chegar uma incompleta. Código pronto em `references/limite-executequery.md` da skill sankhya-bi-molduraoff.
- Em Oracle, `ORDER BY` pelo alias de `TO_CHAR(data, 'DD/MM/YYYY')` ordena pelo texto; ordene por uma coluna `TO_CHAR(data, 'YYYYMMDDHH24MISS')`.
