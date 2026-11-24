---
id: "45265316871703"
titulo: "Avos incorretos na 1ª parcela do 13º salário de colaborador afastado com motivo alterado no ano"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45265316871703-Avos-incorretos-na-1%C2%AA-parcela-do-13%C2%BA-sal%C3%A1rio-de-colaborador-afastado-com-motivo-alterado-no-ano"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-24T14:31:54Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Avos incorretos na 1ª parcela do 13º salário de colaborador afastado com motivo alterado no ano

Por que o sistema calcula avos a mais para um colaborador afastado cujo motivo de afastamento mudou durante o ano?

O sistema define os avos de direito pela configuração de cada **código de afastamento** lançado nas ocorrências do colaborador. Se o código tem o campo **"Direito ao Décimo Terceiro"** marcado, os meses em que o colaborador esteve nesse afastamento **contam como avos de direito**. Isso acontece mesmo quando a empresa entende que o colaborador não tem direito ao 13º nesse período.

Quando o motivo do afastamento muda durante o ano, o colaborador passa a ter mais de um código de afastamento nas ocorrências. **Cada código é avaliado de forma independente**, então basta um deles estar com o campo marcado para o cálculo apresentar mais avos do que o esperado.

###

### Como corrigir o cálculo dos avos

Siga os passos abaixo para ajustar a configuração e recalcular a folha.

**(1)** Acesse **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e identifique **todos os códigos de afastamento** lançados para o colaborador no ano.

**(2)** Acesse **"Código de Afastamento"** (Pessoal+ » Cadastros » Código de Afastamento) e localize cada código identificado.

**(3)** Considere apenas os códigos **vinculados à tabela FGTS**, pois somente eles impactam o cálculo dos avos de direito ao 13º salário.

**(4)** Em cada código, verifique o campo **"Direito ao Décimo Terceiro"**:

- Se o afastamento **não gera direito** ao 13º salário, **desmarque** o campo.
- Se o afastamento **gera direito**, mantenha o campo marcado.

**(5)** **Salve** as alterações.

**(6)** Acesse **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), localize a folha da **"1ª parcela do 13º salário"** e **recalcule** a folha do colaborador.

**(7)** Confira se os avos de direito correspondem às ocorrências lançadas.

### Pontos de atenção

Defina a configuração do campo **"Direito ao Décimo Terceiro"** com base na legislação trabalhista e na política da empresa, e não apenas pelo nome do afastamento. Em caso de dúvida, peça à área jurídica ou de recursos humanos que valide se cada tipo de afastamento gera direito ao 13º salário.

A alteração vale para **todos os colaboradores** que usam o mesmo código de afastamento. Antes de desmarcar o campo, confirme que o código não é usado em situações que gerem direito ao benefício.
