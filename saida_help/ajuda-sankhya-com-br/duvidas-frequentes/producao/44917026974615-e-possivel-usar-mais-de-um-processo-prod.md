---
id: "44917026974615"
titulo: "É possível usar mais de um Processo Produtivo Padrão/Padrão por Produto?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44917026974615-%C3%89-poss%C3%ADvel-usar-mais-de-um-Processo-Produtivo-Padr%C3%A3o-Padr%C3%A3o-por-Produto"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T15:31:44Z"
rotulos: ["Artigo criado KCS", "Produção - KCS"]
---

# É possível usar mais de um Processo Produtivo Padrão/Padrão por Produto?

A partir da versão **5.6.9** do Módulo de Manufatura, a validação do processo produtivo padrão passou a considerar a **planta** do processo. Isso vale na **publicação** do processo e na **alteração da composição**. A mudança permite manter mais de um processo padrão para o mesmo produto acabado (PA) ou controle, desde que cada um esteja em uma planta diferente.

---

#### O que é a marcação “Padrão” e a “Padrão por Produto”?

- **Padrão:** define se o processo produtivo em questão é ou não padrão perante os demais(prioridade para lançar as OPs).
- **Padrão por Produto:** define que o processo contém apenas um produto acabado (PA) e será o processo padrão para a produção dele. O sistema dá prioridade ao processo com essa marcação, ainda que os PAs dele e de outro processo produtivo estejam com a marcação **Padrão** habilitada.

#### O que mudou na validação do processo padrão?

Antes, a validação não considerava a planta. Dois processos **“padrão”** do mesmo PA/controle conflitavam sempre. Agora a validação compara as plantas dos processos. Dois processos padrão do mesmo PA/controle só entram em conflito se:

- estiverem na **mesma planta**; ou
- um deles estiver **sem planta**, já que o processo sem planta vale para todas as plantas.

#### Posso ter dois processos padrão do mesmo produto em plantas diferentes?

Sim, desde que as duas plantas estejam preenchidas e sejam diferentes. Nesse caso, ao publicar um dos processos, o sistema **não** acusa a mensagem de conflito por causa do outro.

#### E se os dois processos padrão estiverem na mesma planta?

O conflito continua.

#### E se um dos processos padrão não tiver planta informada?

O sistema considera o conflito e acusa conflito ao publicar qualquer um dos dois. O processo sem planta vale para todas as plantas, então ele conflita com qualquer outro processo padrão do mesmo produto/controle, mesmo que o outro tenha planta definida.

#### A regra vale também para o cadastro do processo?

Sim. O cadastro, a publicação e a alteração da composição seguem o mesmo critério. Se um processo padrão sem planta já existe, não é possível cadastrar outro padrão com planta para o mesmo produto/controle. O contrário também não é possível: se já existe um padrão com planta, não se cadastra um sem planta. Por isso, um processo padrão salvo pelo cabeçalho e publicado sem outras alterações tem o mesmo resultado nas três validações.

#### E ao incluir ou alterar o produto acabado na composição do processo?

A mesma regra se aplica, tanto para processos com a marcação **Padrão** quanto **Padrão por Produto**. Com dois processos padrão do mesmo produto em plantas diferentes, incluir ou alterar o PA na composição de um deles **não** dispara a mensagem de conflito. Na mesma planta, a mensagem de conflito continua sendo disparada.

####

#### Os processos que já existiam serão afetados?

Nos cenários em que as plantas coincidem, o resultado da validação é o mesmo de antes da correção, tanto para processos padrão por controle quanto para padrão por produto. A diferença aparece apenas quando as plantas são diferentes e ambas estão preenchidas.
