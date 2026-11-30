---
id: "37825585095447"
titulo: "Como enviar o S-1010 com nova validade"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade"
trilha: "Manual do Produto > Pessoas+ > eSocial > Eventos de Tabela do eSocial"
atualizado_em: "2026-11-26T19:11:37Z"
rotulos: ["Acompanhamento", "Acessos", "Empresas", "eSocial", "Central do eSocial", "Rejeição", "Controle de Acesso", "S-1010", "Pessoal+", "Pessoas+", "Ambiente de Produção", "Tabela de Rubricas", "Rubricas", "Retorno do eSocial", "Competência", "ID: br.com.sankhya.CentraleSocial", "Nova validade", "Data de início de validade", "Início de validade", "Reenviar rubricas", "Enviar Dados", "Utilizar a data de início padrão do sistema", "Reenvio do S-1010", "Eventos de Tabela", "Selecionar Eventos", "Iniciar Geração", "Eventos Pendentes", "Habilitar/Desabilitar todos", "Folha rejeitada"]
---

# Como enviar o S-1010 com nova validade

**Módulo:** Pessoas+
**Caminho de Acesso:** Pessoal+ > Rotinas Folha > Central do eSocial
**ID da Tela:** br.com.sankhya.CentraleSocial

---

### Sumário

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade#o-que-e)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade#antes-de-comecar)
- [Jornada de uso](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade#jornada-de-uso)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade#pontos-de-atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447-Como-enviar-o-S-1010-com-nova-validade#perguntas-frequentes)

---

### O que é e para que serve

Este procedimento reenvia o evento **S-1010 (Tabela de Rubricas)** com uma **nova data de início de validade** para rubricas já cadastradas no sistema e enviadas ao eSocial.

Use-o quando houver ajustes legais, correções de parametrização ou necessidade de alinhar a validade da rubrica às regras vigentes. Também é o caminho para corrigir a rubrica de uma folha rejeitada pelo eSocial.

### Antes de começar

- **Acesso à tela:** ter acesso à **Central do eSocial** (Pessoal+ > Rotinas Folha), liberado na tela **Acessos** (Configurações > Controle de Acesso) pelo administrador do sistema.
- **Rubricas identificadas:** saber quais **rubricas precisam ser reenviadas** com nova validade.
- **Ambiente de Produção:** a empresa deve estar no ambiente de **Produção**, configurado na tela **Empresas**, aba **Informações Gerais**, campo **Ambiente**.

### Jornada de uso

#### 1. Gere o S-1010 na Central do eSocial

1. Acesse a tela **Central do eSocial** (Pessoal+ > Rotinas Folha).
2. No menu lateral esquerdo, selecione a **Empresa**, informe a **Referência** e confirme o **Ambiente** como **Produção**.
3. Clique em **Carregar** para atualizar as informações.
4. No menu lateral, clique em **Geração** e depois em **Selecionar Eventos**.
5. Na lista de eventos disponíveis, clique no card **S-1010 – Tabela de Rubricas** para selecioná-lo.
6. Clique em **Iniciar Geração**.

[GIF animado: Imagem 1: Clique em Iniciar Geração .](https://ajuda.sankhya.com.br/hc/article_attachments/37825868608791)

Ao final da geração, os eventos S-1010 aparecem no menu **Eventos Pendentes**.

#### 2. Selecione as rubricas que serão reenviadas

1. Clique em **Habilitar/Desabilitar todos** para **desabilitar todos os eventos** gerados.

   ![Imagem 2: Clique em Habilitar/Desabilitar todos para desabilitar todos os eventos gerados.](https://ajuda.sankhya.com.br/hc/article_attachments/37826074239255)
2. Clique no card do **S-1010** para trabalhar apenas com esse evento.
3. Use o ícone da **lupa (pesquisa)** para localizar as rubricas pela descrição.

   ![Imagem 3: Use o ícone da lupa (pesquisa) para localizar as rubricas pela descrição.](https://ajuda.sankhya.com.br/hc/article_attachments/37826456919703)
4. Em cada rubrica que precisa ser reenviada, ative a opção **Enviar**. Repita até selecionar todas as rubricas necessárias.
5. Clique na seta **Voltar** para retornar à tela anterior.

#### 3. Envie o S-1010 com a nova data de início de validade

1. Desabilite a opção **Utilizar a data de início padrão do sistema**.
2. Clique em **Enviar Dados**. O sistema abre um pop-up para informar a nova data de início de validade.
3. Informe o mês e o ano a partir dos quais a rubrica passa a valer. Exemplo: 01/2025. Se está corrigindo uma folha rejeitada, use a competência dessa folha.
4. Clique em **Enviar Dados** para confirmar.

[GIF animado: Imagem 4: Clique em Enviar Dados para confirmar.](https://ajuda.sankhya.com.br/hc/article_attachments/37826456922007)

#### 4. Acompanhe o processamento

1. Acompanhe o processamento do evento no menu **Acompanhamento**, onde é possível verificar:
   - o status do envio;
   - o retorno do eSocial;
   - as mensagens de erro ou rejeição, se houver.

![Imagem 5: as mensagens de erro ou rejeição, se houver.](https://ajuda.sankhya.com.br/hc/article_attachments/37826606908951)

O S-1010 aparece como recebido na aba **Acompanhamento**.

### Pontos de atenção

- Envie **somente as rubricas que realmente precisam de nova validade**, para evitar rejeições e retrabalho.
- A nova data de início deve estar coerente com a legislação vigente e respeitar o histórico da rubrica no eSocial.
- Em caso de rejeição, analise o retorno na aba **Acompanhamento** e faça os ajustes necessários antes de reenviar.

### Perguntas frequentes

**1. Por que desabilitar todos os eventos antes de selecionar as rubricas?**

Para que apenas as rubricas marcadas com a opção **Enviar** sigam para o eSocial. Assim, rubricas que não precisam de nova validade não são reenviadas.

**2. Que data informar quando estou corrigindo uma folha rejeitada?**

Informe a competência da folha rejeitada, no formato mês/ano. Exemplo: 01/2025.

**3. O que fazer se o S-1010 for rejeitado?**

Confira a mensagem de retorno do eSocial na aba **Acompanhamento**, corrija a rubrica ou a data informada e envie o evento novamente.
