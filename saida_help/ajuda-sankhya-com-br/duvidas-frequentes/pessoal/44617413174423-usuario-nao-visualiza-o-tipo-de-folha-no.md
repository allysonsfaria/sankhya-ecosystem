---
id: "44617413174423"
titulo: "Usuário não visualiza o tipo de folha no Gerenciador de Folhas mesmo após inclusão no grupo de acesso"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617413174423-Usu%C3%A1rio-n%C3%A3o-visualiza-o-tipo-de-folha-no-Gerenciador-de-Folhas-mesmo-ap%C3%B3s-inclus%C3%A3o-no-grupo-de-acesso"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-11-10T14:49:32Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Usuário não visualiza o tipo de folha no Gerenciador de Folhas mesmo após inclusão no grupo de acesso

Por que o usuário não visualiza o tipo de folha no **"Gerenciador de Folhas"** mesmo estando em um grupo de acesso?

O tipo de folha (por exemplo, **mensal**) não aparece quando o usuário **não está configurado no grupo de decisores correto** ou quando esse grupo **não tem as permissões** necessárias no **"Painel de Configurações"** (Pessoal+ » Configurações » Painel de Configurações). Estar em um grupo de acesso não basta: o grupo também precisa ter a permissão liberada para a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

Outro ponto de atenção é o **grupo de acesso do DP**. Quem pertence a ele visualiza o resumo da folha. Se um usuário que não deveria ter acesso completo está nesse grupo, retire-o e deixe-o apenas no grupo do seu perfil, como o da contabilidade.

### Como liberar a visualização do tipo de folha

Libere a consulta ao resumo da folha para o grupo do usuário.

**(1)** Acesse o **"Painel de Configurações"** (Pessoal+ » Configurações » Painel de Configurações).

**(2)** Confirme em qual grupo o usuário está configurado. Se ele estiver no grupo do DP sem necessidade, **remova-o** e mantenha-o apenas no grupo do seu perfil, como o da contabilidade.

**(3)** Acesse as permissões do **"Gerenciador de Folhas"** e selecione o grupo ao qual o usuário pertence.

**(4)** Libere a opção **"Apenas Consulta"** e, em **"Análises"**, libere o **"Resumo da Folha"**.

![Imagem 1: (4) Libere a opção "Apenas Consulta" e, em "Análises" , libere o "Resumo da Folha" .](https://ajuda.sankhya.com.br/hc/article_attachments/44916293336599)

**(5)** Salve as alterações e acesse novamente o **"Gerenciador de Folhas"** com o usuário para validar se o tipo de folha é apresentado.

### Como liberar a integração contábil

Para a integração contábil, libere também as permissões da tela de cálculos.

Para o usuário visualizar a opção de **integração contábil** no **"Gerenciador de Folhas"**, é necessário liberar os **cálculos** para o grupo dele.

**(1)** No **"Painel de Configurações"**, acesse as permissões de **"Cálculos"**.

![Imagem 2: (1) No "Painel de Configurações" , acesse as permissões de "Cálculos" .](https://ajuda.sankhya.com.br/hc/article_attachments/44916316818327)

**(2)** Libere as permissões de cálculos para o grupo do usuário e salve.

**(3)** Acesse o **"Gerenciador de Folhas"** e confira se as opções **"Resumo da Folha"** e **"Integração Contábil"** são apresentadas.

**Observação:** antes de liberar os cálculos, confirme se o grupo realmente deve ter essa autorização, pois ela vale também para as demais ações da tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos).
