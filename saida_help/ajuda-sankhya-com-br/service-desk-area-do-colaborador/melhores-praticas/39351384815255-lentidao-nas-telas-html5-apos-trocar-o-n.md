---
id: "39351384815255"
titulo: "Lentidão nas telas HTML5 após trocar o Navegador Sankhya por navegador externo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39351384815255-Lentid%C3%A3o-nas-telas-HTML5-ap%C3%B3s-trocar-o-Navegador-Sankhya-por-navegador-externo"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-11-30T12:13:50Z"
rotulos: ["HTML", "Configuração", "HTML5", "Cache", "Preferências", "WildFly", "Artigo criado KCS", "Artigo atualizado KCS", "CVE - KCS", "Plataforma - KCS", "Edge", "Chrome", "navegador externo", "navegador mercado"]
---

# Lentidão nas telas HTML5 após trocar o Navegador Sankhya por navegador externo

**SITUAÇÃO**

Após a migração do **Navegador Sankhya** para navegadores externos, como **Chrome** e **Edge**, os usuários relatam lentidão no carregamento das telas, principalmente nas que utilizam o layout **HTML5**.

As telas mais citadas são **Portal de Vendas**, **Portal de Compras**, **Centrais**, **Alíquotas de ICMS**, **Tipos de Operação**, **Produtos** e **Parceiros**.

**SOLUÇÃO**

### Antes de começar: valide o navegador utilizado

Verifique se os usuários que relatam o problema estão acessando o sistema pelo **Navegador Sankhya**. Esse navegador **deixou de receber atualizações em 31/10/2025** e teve o **suporte encerrado em 30/04/2026**.

### Recursos para reduzir a lentidão nas telas HTML5

O sistema oferece dois recursos que deixam mais leve a consulta de carregamento das telas HTML5. Os dois têm o mesmo efeito; a diferença está no alcance de cada um.

| Recurso | Alcance | Observação |
| --- | --- | --- |
| Parâmetro **EVITJOINTELA** | Somente as telas informadas | Não exige reiniciar o sistema. É o caminho recomendado. |
| Argumento **-Djape.supress.joined.columns=true** | Todas as telas do ambiente | Exige reiniciar o serviço. Use quando a lentidão é generalizada. |

| **Importante:** o argumento **-Djape.supress.joined.columns=true** prevalece sobre o parâmetro **EVITJOINTELA**. Com o argumento configurado, o recurso vale para todas as telas, qualquer que seja o valor do parâmetro. |
| --- |

### Opção 1: parâmetro EVITJOINTELA, por tela

Indicado quando a lentidão aparece em telas específicas. Comece sempre por aqui.

**(1)**  Abra a tela que está lenta, clique na **foto do perfil**, no canto superior direito, e selecione **"Configurar Tela"**.

**(2)**  Copie o **ID da tela** exibido na janela de configuração.

**(3)**  Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências) e pesquise pela chave **"EVITJOINTELA"**, descrita como **"IDs de telas HTML5 onde joins não serão executados (separados por vírgula)"**.

**(4)**  Informe o ID copiado no valor do parâmetro. Para aplicar a mais de uma tela, separe os IDs por vírgula, **sem espaços e sem quebrar a linha**; um espaço ou uma quebra de linha faz o sistema não reconhecer o ID. Se o parâmetro já tiver telas, acrescente o novo ID ao final. Exemplo:

```
br.com.sankhya.com.mov.CentralNotas,br.com.sankhya.core.cad.parceiros
```

**(5)**  Salve o parâmetro, abra novamente a tela e compare o tempo de carregamento com o de antes.

### Opção 2: argumento de VM, para todo o ambiente

Indicado quando a lentidão é generalizada e seria necessário cadastrar muitas telas no parâmetro. O efeito é o mesmo, aplicado a todas as telas de uma vez.

**(1)**  Solicite à equipe de infraestrutura a inclusão do argumento abaixo nas configurações de inicialização do servidor de aplicação (arquivo **standalone.conf** no Linux ou **standalone.conf.bat** no Windows):

```
-Djape.supress.joined.columns=true
```

**(2)**  Reinicie o serviço em uma janela combinada. O argumento é lido apenas na inicialização, então a alteração só passa a valer após o reinício.

**(3)**  Avalie o desempenho das telas e acompanhe o comportamento por alguns dias.

| **Os filtros, a ordenação e as descrições continuam funcionando.** Nas duas opções, o sistema só deixa de juntar as descrições na consulta principal quando o filtro e a ordenação da tela não dependem delas. As descrições continuam sendo apresentadas, buscadas à parte. Por isso, ativar o recurso não altera o resultado exibido na tela. |
| --- |

### Outras verificações

Se a lentidão persistir após os ajustes acima, verifique também os pontos a seguir.

#### Limpeza do cache do navegador

**(1)**  No Chrome ou no Edge, pressione **Ctrl + Shift + Delete**.

**(2)**  Selecione **"Imagens e arquivos em cache"** e escolha o período **"Todo o período"**.

**(3)**  Clique em **"Limpar dados"** e reinicie o navegador.

**CAUSA**

O layout **HTML5** funciona de forma diferente do layout **Flex** utilizado anteriormente e exige mais processamento e renderização do navegador.

Além disso, para montar as grades, o sistema junta na mesma consulta os registros da tela e as descrições vindas de outros cadastros (como o nome do parceiro ou do produto). Em telas com muitas colunas desse tipo e grande volume de registros, essa consulta fica pesada e aumenta o tempo de carregamento. Os dois recursos apresentados na solução deixam a consulta principal mais leve e buscam as descrições à parte, o que reduz o tempo de abertura dessas telas.

O uso do **Navegador Sankhya**, descontinuado e sem atualizações desde 31/10/2025, também pode causar lentidão e comportamentos inesperados nas telas HTML5, como na **Central de Vendas** e no carrinho. Por isso, valide o cenário em um navegador externo, como o **Chrome**.
