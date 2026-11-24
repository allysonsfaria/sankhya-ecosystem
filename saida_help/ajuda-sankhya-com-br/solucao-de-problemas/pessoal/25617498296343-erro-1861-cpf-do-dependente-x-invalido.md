---
id: "25617498296343"
titulo: "Erro 1861 - CPF do dependente 'X' inválido"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/25617498296343-Erro-1861-CPF-do-dependente-X-inv%C3%A1lido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T13:15:34Z"
rotulos: ["Eventos", "Pagamentos", "eSocial", "Central do eSocial", "Erro 1861", "CPF do dependente xxxxxxxxxxx invalido", "Erro", "S-1210", "Artigo atualizado KCS", "Sankhya RH - KCS", "Dependente"]
---

# S-1210 - Erro 1861 - CPF do dependente 'xxx.xxx.xxx-xx' inválido

**MENSAGEM**

Erro 1861 - CPF do dependente 'xxx.xxx.xxx-xx' inválido Ação sugerida: Deve ser um CPF de dependente cadastrado no RET do eSocial ou no grupo de Informações de Dependentes do próprio evento. Elemento: /eSocial/evtPgtos/ideBenef/infoIRComplem/infoIRCR/dedDepen/cpfDep

**SITUAÇÃO**

Ao tentar enviar o evento **"S-1210 - Pagamentos de Rendimentos do Trabalho"** para o eSocial, o sistema retorna erro informando que o CPF do dependente é inválido, mesmo que o CPF esteja correto no cadastro do sistema e validado na Receita Federal. O erro também pode ocorrer ao **retificar** o S-1210 de uma referência anterior (ex.: 01/2026) quando o dependente foi cadastrado em uma competência posterior (ex.: 06/2026).

**SOLUÇÃO**

Para resolver este erro, siga os passos abaixo:

**(1)** Verifique se o CPF do dependente está de acordo com os dados da Receita Federal.

- Confirme também se o **nome** cadastrado para o dependente é o mesmo do titular do CPF na Receita Federal. Se houver divergência (por exemplo, o CPF pertence a outra pessoa), **corrija o nome no cadastro do dependente** conforme a Receita Federal.
- Confirme se o campo de **início da dependência** está preenchido no cadastro do dependente. Se estiver em branco, **preencha o campo**, gere o evento **"S-1210"** novamente e reenvie-o pela Central do eSocial.

**(2)** Verifique se o dependente está cadastrado no portal do eSocial.
Acesse o caminho **"Gestão de Empregados"** (Portal do eSocial). Busque pelo CPF do funcionário, em **"Movimentações Trabalhistas"** clique sobre a última "Alteração Cadastral" e verifique a data de vigência. A data de alteração deve ser igual ou anterior à referência do fechamento (ex: para S-1210 ref 07/2024, a inclusão deve ser consolidada até esta data).

**(3)** Caso não haja alteração cadastral com a data válida no portal do eSocial, ou caso o nome e os dados do dependente estejam divergentes do portal, gere o evento **"S-2205 - Alteração de Dados Cadastrais do Trabalhador"** com a inclusão do dependente e/ou a retificação do nome e dos dados do dependente, através da Central do eSocial.

- **Funcionário já desligado:** não é possível gerar o evento **"S-2205"**. Nesse caso, **cadastre o dependente diretamente no Portal do eSocial** e, em seguida, vá para o passo 5.

**(4)** Envie o evento **"S-2205"** para o portal do eSocial e aguarde a confirmação de recebimento com sucesso.

**(5)** Após o envio bem-sucedido do **"S-2205"** (ou o cadastro do dependente direto no Portal do eSocial, no caso de funcionário desligado), gere novamente o evento **"S-1210"** para o funcionário.

**(6)** Caso o erro persista, verifique se o grau de parentesco do dependente está configurado corretamente. Alguns graus de parentesco, como **"Sobrinho(a)"**, podem não gerar as informações necessárias no XML e, nesses casos, o dependente não é enviado ao eSocial. Ajuste o grau de parentesco para **"Outros"** e informe a descrição adequada da dependência (ex.: **"Sobrinho"**). Em seguida, gere e envie o evento **"S-2205"** e, após a confirmação de recebimento, envie novamente o evento **"S-1210"**.

**(1)** **Atenção:** Caso o evento S-2205 não seja gerado, realize um ajuste cadastral, como a alteração do complemento do endereço ou de alguma informação no cadastro do dependente. Após o ajuste, verifique se o evento S-2205 foi gerado corretamente.

**CAUSA**

Este erro ocorre porque o dependente não está cadastrado no portal do eSocial ou a data de início de validade da dependência é posterior ao período de referência do evento **"S-1210"**. Outras causas possíveis incluem:

- CPF do dependente inválido perante a Receita Federal;
- Nome do dependente no sistema diferente do titular do CPF na Receita Federal;
- Campo de **início da dependência** não preenchido no cadastro do dependente;
- Data de início de validade da dependência incompatível com o período de referência do **"S-1210"**;
- Nome ou dados do dependente divergentes entre o sistema e o portal do eSocial, o que exige a retificação por meio do evento **"S-2205"**;
- Dependente não incluído no portal do eSocial de funcionário já desligado, caso em que não é possível gerar o **"S-2205"** e o cadastro deve ser feito diretamente no portal;
- Grau de parentesco inadequado (ex.: **"Sobrinho(a)"**) que não gera as informações obrigatórias no XML conforme o leiaute do eSocial.
