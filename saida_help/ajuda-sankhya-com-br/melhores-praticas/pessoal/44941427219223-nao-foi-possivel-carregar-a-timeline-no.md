---
id: "44941427219223"
titulo: "Não foi possível carregar a Timeline no Gerenciador de DP (ORA-01427)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941427219223-N%C3%A3o-foi-poss%C3%ADvel-carregar-a-Timeline-no-Gerenciador-de-DP-ORA-01427"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-11T19:19:43Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Não foi possível carregar a Timeline no Gerenciador de DP (ORA-01427)

**Mensagem**

Não foi possível carregar a Timeline. Motivo: ORA-01427: a subconsulta de uma única linha retorna mais de uma linha

**Situação**

O erro ocorre ao abrir a tela **"Gerenciador de DP"** (Pessoal+ » Rotinas Folha » Gerenciador de DP). O sistema exibe a falha e não carrega a Timeline.

**Solução**

**(1)** Identifique os funcionários que possuem **mais de um usuário vinculado** ou **vínculos de liderança divergentes**.

**(2)** Confira internamente os cadastros e defina **qual usuário e qual vínculo de liderança devem permanecer ativos** para cada funcionário.

**(3)** Acesse a tela **"Usuários"** (Configurações » Controle de Acesso » Usuários) e **desvincule** os vínculos incorretos ou duplicados.

**(4)** Abra novamente o **"Gerenciador de DP"** e valide se a Timeline é carregada corretamente.

**Causa**

O erro ocorre porque existem **vínculos duplicados de usuários** para alguns funcionários. Com isso, o sistema identifica mais de um usuário ou líder para o mesmo funcionário. A consulta que monta a Timeline espera um único registro, recebe mais de um e retorna o erro ORA-01427.
