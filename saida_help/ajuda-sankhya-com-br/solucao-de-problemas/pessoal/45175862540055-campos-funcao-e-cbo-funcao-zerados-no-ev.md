---
id: "45175862540055"
titulo: "Campos Função e CBO Função zerados no evento S-2206"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175862540055-Campos-Fun%C3%A7%C3%A3o-e-CBO-Fun%C3%A7%C3%A3o-zerados-no-evento-S-2206"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T14:16:24Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Campos Função e CBO Função zerados no evento S-2206

Por que os campos Função e CBO Função aparecem zerados no evento S-2206 gerado pelo sistema?

Os campos **Função** e **CBO Função** do evento S-2206 aparecem zerados quando o colaborador **não tem função própria cadastrada**. Esse é o **comportamento padrão do sistema** e está de acordo com o leiaute do eSocial, portanto não indica erro. Nesse caso, o sistema replica as informações do **Cargo**, e o **CBO** é enviado pelo cargo.

O leiaute do eSocial define que a função própria só é informada em situações específicas, como cargo de confiança ou cargo em comissão. Se o colaborador não está nessa situação, não há o que preencher nesses campos.

### Quando a função e o CBO por função são enviados

O evento S-2206 só envia **Função** e **CBO Função** quando existe uma função específica para o colaborador.

Para colaboradores da **categoria 101**, o envio do **CBO por cargo** é obrigatório. O **CBO por função** só é acrescentado quando existe **cargo de confiança** ou **transição temporária**. Essa regra está no leiaute do eSocial e no Manual de Orientação do eSocial (MOS).

Com o parâmetro **"Onde Utiliza o CBO?"** (**"FPUTILIZACBO"**) (Configurações » Avançado » Preferências) definido como **Cargo**, o CBO é buscado no cadastro do cargo. O cadastro de funções em **"Função"** (Pessoal+ » Cadastros » Função) só é necessário quando a empresa precisa informar uma função própria.

### Por que o evento S-2206 foi gerado

O sistema pode gerar o evento S-2206 por outra alteração contratual, por exemplo a mudança de **prazo determinado** para **indeterminado**. Nesse caso, os campos de função e CBO de função aparecem em branco porque **não houve mudança** neles.

Ao enviar o evento, o portal do eSocial **não registra alteração** nesses campos, pois eles já não estavam preenchidos antes do envio.

### O que fazer

- **Não é necessário** alterar parâmetros nem cadastros quando o colaborador não exerce cargo de confiança ou em comissão.
- Se o colaborador exerce cargo de confiança ou transição temporária, cadastre a função com o **CBO** correspondente e vincule-a ao colaborador.
- Em caso de dúvida sobre a obrigatoriedade das informações, consulte o leiaute do eSocial (evento S-2206, alteração contratual) e o MOS.
