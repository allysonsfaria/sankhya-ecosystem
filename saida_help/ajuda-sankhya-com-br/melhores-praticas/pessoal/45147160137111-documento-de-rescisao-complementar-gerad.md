---
id: "45147160137111"
titulo: "Documento de rescisão complementar gerado em branco: causa e como resolver"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147160137111-Documento-de-rescis%C3%A3o-complementar-gerado-em-branco-causa-e-como-resolver"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-23T13:55:40Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Documento de rescisão complementar gerado em branco: causa e como resolver

Por que o documento de rescisão complementar é gerado em branco?

O documento de rescisão complementar (TRCT) é gerado em branco quando o parâmetro **"FPRELATHOLRESC"** aponta para um **relatório personalizado** que não está preparado para esse tipo de rescisão. Isso ocorreu, por exemplo, em uma rescisão complementar por **dissídio**. Ao deixar o parâmetro **totalmente em branco**, o sistema passa a usar o **relatório padrão**, e o documento é emitido com os valores corretos.

### Como corrigir o parâmetro

Deixe o parâmetro em branco para o sistema usar o relatório padrão.

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências).

**(2)** Pesquise pelo parâmetro **"FPRELATHOLRESC"**.

**(3)** Verifique se há um **relatório personalizado** informado no campo.

**(4)** Remova todo o conteúdo e **deixe o campo inteiro em branco**. Em seguida, salve a alteração.

**(5)** Emita novamente o documento da rescisão complementar e confira se os valores aparecem corretamente.

### Quando usar um relatório personalizado

Mantenha um relatório personalizado no parâmetro **"FPRELATHOLRESC"** somente se ele estiver adaptado para a rescisão complementar. Quando o campo fica em branco, o sistema usa o relatório padrão. Se a emissão ocorrer em branco, verifique primeiro se o relatório personalizado contempla o tipo de rescisão complementar calculado, como a de dissídio.
