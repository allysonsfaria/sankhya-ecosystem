---
id: "37887869514135"
titulo: "Como inserir logomarca no DANFE"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/37887869514135-Como-inserir-logomarca-no-DANFE"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-11-12T17:57:53Z"
rotulos: ["Configuração", "Impressão", "NF-e", "SEFAZ", "DANFE", "Artigo atualizado KCS", "CVE - KCS"]
---

# Como inserir logomarca no DANFE

### Inserção de Logomarca no DANFE

O cadastro da logomarca no DANFE tem como objetivo personalizar o documento fiscal com a identidade visual da empresa, reforçando o reconhecimento da marca sem comprometer as informações obrigatórias. A inclusão é opcional. No modelo padrão do DANFE, a logomarca ocupa um espaço de 76 x 82 pixels (retrato) ou 80 x 60 pixels (paisagem), no canto superior esquerdo.

#### Vídeo de demonstração prática no sistema

[Vídeo: tutorial do artigo](https://player.vimeo.com/video/810627829)

#### Acompanhe o passo a passo e realize as movimentações no ERP Sankhya

**(1)** **Importar a logomarca no sistema**

- Acesse a tela **"Repositório de Arquivos"** (Configurações » Avançado » Repositório de Arquivos).
- Selecione a pasta em que deseja guardar a logomarca.
- Se preferir uma pasta nova, clique no botão **"+"** (**"Criar nova pasta"**), informe o nome e clique em **"Confirmar"**.
- Clique no botão **"+ Adicionar Arquivo"**. Esse botão só aparece nas pastas em que o usuário tem permissão de alteração.
- No pop-up **"Selecione um arquivo para upload"**, clique em **"Escolher arquivo"**.
- Após fazer upload do arquivo, clique em **"Enviar"**.

**Atenção:** a logomarca deve estar em um destes formatos: **PNG**, **JPG** ou **GIF**. Basta enviar um único arquivo.

- Selecione o arquivo adicionado e clique no botão **"Propriedades"**.
- No pop-up **"Propriedades"**, clique no botão **"Copiar Caminho"**.

**(2)** **Configurar preferências da empresa**

- Acesse a tela **"Empresa"** (Comercial » Preferências » Empresa).
- Clique em **"Mostrar grade"**.
- Clique no botão **"Atualizar"**.
- Selecione a empresa com um duplo clique.
- Localize a aba **"Documentos Fiscais Eletrônicos"**.
- Abra a subaba **"NF-e/NFC-e"** e, em seguida, a subaba **"NF-e"**.
- No campo **"Arquivo Logomarca"**, localizado na seção **"Impressão"**, cole o caminho copiado no passo anterior e acrescente **Repo:/** no início. Por exemplo, para o arquivo **logo.png** guardado na pasta **imagens**, o caminho fica **Repo://imagens/logo.png**.
- Clique no botão **"Salvar"**.

**Atenção:** o prefixo **Repo://** indica ao sistema que o arquivo está no Repositório de Arquivos. Digite-o exatamente assim, com o "R" maiúsculo. Sem o prefixo, o sistema procura apenas o nome do arquivo na pasta de modelos de impressão do servidor (parâmetro SERVDIRMOD). Se o arquivo não for encontrado, o DANFE é impresso sem a logomarca e nenhuma mensagem de erro é exibida.

**Importante:** o sistema ajusta a imagem ao espaço da logomarca, mantendo a proporção original. Imagens com formato muito diferente desse espaço (por exemplo, muito largas) ficam pequenas no DANFE. Prefira uma imagem nítida e com proporção próxima à do espaço reservado.
