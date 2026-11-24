---
id: "45147390278807"
titulo: "Cálculos posteriores relacionados ao excluir no Gerenciador de Folhas: como escolher entre \"Excluir sem dependência\" e \"Excluir todos\""
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147390278807-C%C3%A1lculos-posteriores-relacionados-ao-excluir-no-Gerenciador-de-Folhas-como-escolher-entre-Excluir-sem-depend%C3%AAncia-e-Excluir-todos"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T15:24:04Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Cálculos posteriores relacionados ao excluir no Gerenciador de Folhas: como escolher entre "Excluir sem dependência" e "Excluir todos"

Por que o sistema avisa sobre cálculos posteriores ao excluir e qual opção escolher?

Ao tentar excluir cálculos na tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), o sistema pode exibir a mensagem **"Atenção! Existem 'x' cálculo(s) posterior(es) relacionado(s) aos cálculos selecionados, na mesma referência de cálculo ou de pagamento"**. Ela indica que os cálculos selecionados têm **relação de dependência** com outros cálculos já processados. O sistema pergunta como prosseguir e oferece duas opções: **"Excluir sem dependência"** e **"Excluir todos"**.

### Por que a mensagem aparece

Os cálculos posteriores dependem dos dados dos cálculos que você tenta excluir.

Essa situação ocorre principalmente em:

- **Múltiplos contratos** do mesmo colaborador.
- **Recomposição de bases** de INSS ou IRRF.
- **Cálculos sequenciais** na mesma competência, como mensal + RPA ou mensal + rescisão.
- **Folhas complementares** que dependem do cálculo principal.

### Quando escolher "Excluir sem dependência"

Esta opção exclui **somente** os cálculos que não têm cálculos posteriores relacionados e **mantém** os que têm dependências. Isso evita inconsistências nas bases de INSS, IRRF e nos demonstrativos.

Escolha esta opção se:

- Você quer excluir apenas cálculos específicos, sem impactar os demais.
- Você não tem certeza de quais são os cálculos dependentes.
- Você quer manter a maior parte dos cálculos já processados.
- Você está fazendo uma correção pontual.

Como resultado, alguns cálculos são excluídos e outros permanecem calculados. O sistema gera uma **planilha** que mostra quais foram excluídos e quais foram mantidos.

### Quando escolher "Excluir todos"

Esta opção exclui os cálculos selecionados **e** os cálculos posteriores relacionados, removendo **toda a cadeia de dependência**. Ela pode afetar cálculos de **outras empresas/cards**, se houver relação.

Escolha esta opção se:

- Você precisa refazer todo o processo de cálculo da competência.
- Você alterou parâmetros ou regras que afetam toda a cadeia.
- Você identificou um erro que compromete todos os cálculos relacionados.
- Você sabe que precisará **recalcular tudo** novamente.

Como resultado, todos os cálculos relacionados são removidos e o sistema gera uma **planilha** com o resultado da exclusão.

### Pontos de atenção antes de confirmar

- **A exclusão é definitiva.** Não é possível desfazer após a confirmação.
- A opção **"Excluir todos"** pode afetar cálculos de outras empresas, se houver dependência.
- Cálculos dependentes geralmente envolvem a recomposição de INSS ou IRRF entre contratos.

### Como analisar as dependências antes de excluir

**(1)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

**(2)** Localize os colaboradores selecionados para a exclusão.

**(3)** Verifique se há **advertências** ou **avisos** relacionados a dependências.

**(4)** Consulte o **detalhamento das bases** para entender quais contratos estão relacionados.

**(5)** Verifique no **"Gerenciador de Folhas"** se os cálculos já foram integrados. Se foram, **desfaça as integrações** antes ou depois da exclusão e considere o impacto financeiro.

Em seguida, avalie o impacto: quantos colaboradores serão afetados, se há múltiplos contratos envolvidos e se existem cálculos de outras empresas relacionados. Só então escolha a opção e confirme.
