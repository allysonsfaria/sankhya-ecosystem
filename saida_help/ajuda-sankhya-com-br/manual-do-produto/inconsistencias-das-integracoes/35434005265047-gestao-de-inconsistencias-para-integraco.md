---
id: "35434005265047"
titulo: "Gestão de Inconsistências para Integrações HCM"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/35434005265047-Gest%C3%A3o-de-Inconsist%C3%AAncias-para-Integra%C3%A7%C3%B5es-HCM"
trilha: "Manual do Produto > Pessoas+ > Integrações do Ecossistema Sankhya RH > Inconsistências das Integrações"
atualizado_em: "2026-11-06T19:13:01Z"
rotulos: ["Usuários", "Pontotel", "Mindsight", "ID: br.com.sankhya.mgepes.rh.InconsIntegracoesHCM", "Liderança", "Gestão de Inconsistências", "Integrações HCM", "Situação do líder", "Múltiplos usuários", "Vixting", "Múltiplos líderes", "Líder desligado"]
---

# Gestão de Inconsistências para Integrações HCM

**Módulo:** Pessoal+
**Versão Mínima:** 5.56
**Caminho de Acesso:** Pessoal+ > Consultas > Gestão de Inconsistências para Integrações HCM
**ID da Tela:** br.com.sankhya.mgepes.rh.InconsIntegracoesHCM

---

### O que é e para que serve

A tela **Gestão de Inconsistências para Integrações HCM** é uma ferramenta preventiva que permite identificar e ajustar cadastros de colaboradores que possam causar falhas nas integrações com outros sistemas, como Vixting, Pontotel e Mindsight.

Atualmente, a tela possui duas abas principais, que identificam colaboradores com múltiplos líderes e com múltiplos usuários; situação que, embora permitida, pode comprometer a integridade dos dados e o funcionamento correto das integrações:

- **Liderança;**
- **Usuários**.

O objetivo da funcionalidade é garantir a consistência das informações e um fluxo de integração estável e confiável entre o sistema Sankhya e os sistemas integrados.

### Antes de começar

**Permissões necessárias**

- Acesso à tela liberado por meio da rotina de **Acessos**.

**Parâmetros essenciais**

- Integração HCM habilitada.

**Configurações relacionadas**

- Cadastro de colaboradores, líderes e usuários devidamente atualizados. Consulte [Configuração Funcionários](https://ajuda.sankhya.com.br/hc/pt-br/articles/21069685487639) e [Gestão de Liderança](https://ajuda.sankhya.com.br/hc/pt-br/articles/32988307114903).

### Jornada de Uso

#### Acessar a tela

1. Acesse a tela **Gestão de Inconsistências para Integrações HCM** (Pessoal+ > Consultas > Gestão de Inconsistências para Integrações HCM).
2. Utilize os filtros (Cód. Empresa, Cód. Funcionário, Matrícula, CPF, Nome do Colaborador) para localizar colaboradores.

#### Aba Liderança

1. Caso não haja inconsistências, a tela exibe a seguinte mensagem: **"Nenhum colaborador com mais de uma liderança foi encontrado"**.

   ![Imagem 1: Caso não haja inconsistências, a tela exibe a seguinte mensagem: "Nenhum colaborador com mais de uma liderança foi…](https://ajuda.sankhya.com.br/hc/article_attachments/35459772861335)

   Todavia, quando existem colaboradores com mais de um líder, a lista é apresentada na grade principal.

   ![Imagem 2: Todavia, quando existem colaboradores com mais de um líder, a lista é apresentada na grade principal.](https://ajuda.sankhya.com.br/hc/article_attachments/35460465591063)

   A grade mostra os vínculos de liderança do colaborador em qualquer situação do líder: ativo, desligado, transferido ou afastado. Assim, é possível conferir o histórico dos vínculos e regularizar o cadastro antes da integração.

   Para ver somente os líderes em determinada situação, clique no menu da coluna **Situação**, opção **Filtrar**, e informe a situação desejada, por exemplo, **Atividade normal**.
2. Analise a lista e clique na linha do colaborador desejado para abrir o pop-up de ajuste.
3. Defina um líder único, removendo a liderança incorreta.

   [GIF animado: Imagem 3: Defina um líder único, removendo a liderança incorreta.](https://ajuda.sankhya.com.br/hc/article_attachments/35460613732375)
4. Confirme a alteração e uma mensagem de sucesso será exibida.

#### Aba Usuários

Essa aba identifica colaboradores com mais de um usuário do sistema vinculado.

1. Quando houver múltiplos usuários por colaborador, a grade exibe as principais informações do colaborador.

   ![Imagem 4: Quando houver múltiplos usuários por colaborador, a grade exibe as principais informações do colaborador.](https://ajuda.sankhya.com.br/hc/article_attachments/35916837354519)
2. Para ajustar, selecione a linha do colaborador e dê um duplo clique. No pop-up de **Ajuste de Usuário** apresentado, defina somente um usuário e exclua os demais. Confirme a ação para atualizar o cadastro.

   [GIF animado: Imagem 5: Para ajustar, selecione a linha do colaborador e dê um duplo clique. No pop-up de Ajuste de Usuário apresentado, defina…](https://ajuda.sankhya.com.br/hc/article_attachments/35916950126743)

Caso não haja funcionários com múltiplos usuários, ao acessar a aba será exibida a seguinte mensagem:

**"Nenhuma inconsistência foi encontrada."**

#### Gerenciar notificações de inconsistências

É possível ativar as notificações proativas para alertar sobre inconsistências de múltiplos usuários ou lideranças; quando habilitada, o sistema notifica o usuário e direciona automaticamente para a tela de **Gestão de Inconsistências**, e essa opção pode ser ativada ou desativada a qualquer momento por meio do botão **Outras Opções...**, opção **Gerenciar notificações de inconsistências**.

[GIF animado: Imagem 6: É possível ativar as notificações proativas para alertar sobre inconsistências de múltiplos usuários ou lideranças;…](https://ajuda.sankhya.com.br/hc/article_attachments/37192855872791)

### Pontos de Atenção

- O ajuste deve garantir apenas uma liderança ativa por colaborador. Não é possível confirmar o ajuste sem definir um líder único.
- Líderes desligados, transferidos ou afastados continuam na aba **Liderança** enquanto o vínculo com o colaborador não for removido no pop-up de ajuste.
- Embora o sistema permita múltiplos usuários, mantenha apenas um ativo por colaborador para evitar falhas de integração.
- Todas as alterações de usuários e líderes impactam diretamente nas integrações.
- Utilize os filtros para agilizar a busca em grandes bases de dados.
- Sempre revise as lideranças e os usuários vinculados antes de confirmar a alteração.

### Perguntas frequentes

**O que acontece se não corrigir as lideranças ou usuários duplicados?**

Pode haver falhas nas integrações com sistemas externos (Vixting, Pontotel, Mindsight).

**Posso ajustar outros tipos de inconsistências cadastrais?**

Não. Essa tela foca apenas em múltiplas lideranças e múltiplos usuários.

**Como saber se um colaborador está com inconsistência?**

Ele aparecerá na lista da tela, com a mensagem de inconsistência; múltiplos líderes ou usuários.

**O ajuste altera dados do colaborador?**

Não. A ação apenas redefine vínculos de liderança e usuário, mantendo as demais informações inalteradas.

**Por que aparecem líderes desligados na aba Liderança?**

A aba mostra todos os vínculos de liderança do colaborador, qualquer que seja a situação do líder, para que o cadastro possa ser regularizado antes da integração. Para ver somente os líderes ativos, filtre a coluna **Situação** da grade.
