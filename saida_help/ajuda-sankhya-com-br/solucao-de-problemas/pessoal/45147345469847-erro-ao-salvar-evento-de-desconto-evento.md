---
id: "45147345469847"
titulo: "Erro ao salvar evento de desconto: \"Eventos com Base Líquida ativa devem obrigatoriamente compor o eSocial\""
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147345469847-Erro-ao-salvar-evento-de-desconto-Eventos-com-Base-L%C3%ADquida-ativa-devem-obrigatoriamente-compor-o-eSocial"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T13:35:43Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao salvar evento de desconto: "Eventos com Base Líquida ativa devem obrigatoriamente compor o eSocial"

**Mensagem**

É necessário o preenchimento dos campos pertinentes ao eSocial para prosseguir.

Não foi possível salvar. Eventos com Base Líquida ativa devem obrigatoriamente compor o eSocial.

**Situação**

As mensagens aparecem quando o usuário tenta **salvar uma alteração em um evento** de folha configurado como **desconto**, calculado nas folhas dos funcionários e com incidência na **Base Líquida**. O evento está sem nenhuma incidência vinculada na aba **"eSocial"**, e o sistema bloqueia o salvamento.

**Solução**

**(1)** Acesse o cadastro de eventos e abra o evento que apresenta o erro. (Pessoal+ » Cadastros » Eventos)

**(2)** Acesse a aba **"Básico"** do evento.

**(3)** Marque a opção **"Compõe eSocial"**.

**(4)** Informe a **natureza da rubrica** e os **códigos de incidência** do evento, conforme a finalidade dele, na aba "eSocial"

- **Natureza da Rubrica**
- **Incidência INSS**
- **Incidência FGTS**
- **Incidência IRRF**
- **Incidência Contr. Sindical**

**(5)** Salve o evento. Com os campos preenchidos, o sistema permite salvar normalmente.

**Causa**

O evento é um **desconto que incide na Base Líquida** do cálculo da folha, mas **não estava marcado como "Compõe eSocial"** e não tinha incidências vinculadas na aba **"eSocial"**. Todo evento com Base Líquida ativa deve ser informado ao eSocial, por isso o sistema não permite salvá-lo sem esse preenchimento.
