---
id: "39337550840855"
titulo: "Alteração de Salários Não Gera Gatilho para Envio ao eSocial S-2206"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39337550840855-Altera%C3%A7%C3%A3o-de-Sal%C3%A1rios-N%C3%A3o-Gera-Gatilho-para-Envio-ao-eSocial-S-2206"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-24T14:20:19Z"
rotulos: ["Atualização", "Folha", "eSocial", "Configuração Funcionários", "Central do eSocial", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Alteração de Salários Não Gera Gatilho para Envio ao eSocial S-2206

**SITUAÇÃO**

Ao realizar **reajuste salarial** para colaboradores através da rotina específica de ajuste salarial ou aplicação de **Convenção Coletiva de Trabalho** (CCT), o evento **S-2206** (Alteração de Contrato de Trabalho) **não é gerado automaticamente** na **"Central de Eventos do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), sem exibir mensagem de erro. Essa situação impede o envio das alterações salariais ao eSocial, mesmo com os valores corretos registrados no cadastro do funcionário.

Também pode ocorrer de o evento **S-2206** ser gerado, mas **sem a descrição da alteração salarial**, por exemplo, após um reajuste por dissídio (veja a **Situação 4**).

**SOLUÇÃO**

Para resolver o problema de geração do evento S-2206, siga os procedimentos abaixo conforme a situação identificada:

**Situação 1: Data de alteração anterior à data de virada do eSocial**

**(1)** Acesse a tela **"Empresas"** (Pessoal+ » Cadastros » Empresas) e verifique a **data de virada do eSocial** cadastrada para a empresa.

![Imagem 1: (1) Acesse a tela "Empresas" (Pessoal+ » Cadastros » Empresas) e verifique a data de virada do eSocial cadastrada para…](https://ajuda.sankhya.com.br/hc/article_attachments/41146484057239)

**(2)** Certifique-se de que a **data da alteração salarial** seja **posterior à data de virada** do eSocial. Caso contrário, o sistema não gerará o evento.

**(3)** Realize novamente o ajuste salarial com data posterior à virada do eSocial, se necessário.

**(4)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e execute a **geração completa** dos eventos.

**Situação 2: Situação do e-social incorreto**

**(1)** Acesse a tela **"Configuração Funcionários"** (Configurações » Cadastros » Pessoal » Configuração Funcionários).

**(2)** Localize o campo **"Situação no eSocial"** e verifique sua configuração.

![Imagem 2: (2) Localize o campo "Situação no eSocial" e verifique sua configuração.](https://ajuda.sankhya.com.br/hc/article_attachments/41146973229719)

Se o campo estiver definido como **"Oficial: S-2200 e S-2300"**, a geração do evento **S-2206** não será realizada. Nessa situação, é necessário que o campo seja atualizado para **"Oficial: S-2205, S-2206 e S-2306"**.

Para efetuar essa atualização, basta realizar o **fechamento da folha na referência de admissão do funcionário**. Por exemplo, para colaboradores admitidos na referência **04/2026**, o campo será atualizado automaticamente após o fechamento da folha da competência **04/2026** na tela **Gerenciador de Folhas** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

**(3)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e execute a **geração completa** de todos os eventos.

**Situação 3: Alteração salarial realizada fora do processo padrão do sistema**

Se a alteração salarial foi lançada de forma divergente do padrão do sistema, o evento **S-2206** não é gerado, mesmo sem apresentar mensagem de erro. Nesse caso, refaça o procedimento pelo fluxo correto:

**(1)** Refaça a alteração salarial do colaborador pela **solicitação de alteração de cargos e salários**, seguindo o passo a passo do artigo [Alteração de Cargos e Salários: como solicitar para um ou vários colaboradores](https://ajuda.sankhya.com.br/hc/pt-br/articles/44211092450967-Altera%C3%A7%C3%A3o-de-Cargos-e-Sal%C3%A1rios-como-solicitar-para-um-ou-v%C3%A1rios-colaboradores).

**(2)** Aprove a requisição no **"Gerenciador DP"** (Pessoal+ » Rotinas Folha » Gerenciador de DP).

**(3)** Verifique no cadastro do colaborador se há configurações que impedem a geração do **S-2206**, como a **"Situação no eSocial"**, e ajuste-as se necessário.

**(4)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), confirme a geração do evento **S-2206** e realize o envio ao eSocial.

**Observação:** Em momentos de lentidão do ambiente do eSocial, a recepção do evento pode demorar. Aguarde e consulte novamente o status do evento na **"Central de Eventos do eSocial"**.

**Situação 4: Evento S-2206 gerado sem a descrição da alteração (reajuste por dissídio)**

Após realizar o reajuste por dissídio na tela **"Reajuste Salarial CCT"** (Pessoal+ » Rotinas Folha » Reajuste Salarial CCT), o evento **S-2206** é gerado normalmente, mas **sem a descrição da alteração contratual**.

Esse comportamento **não indica erro de configuração**. O campo **DSCALT** (descrição da alteração) é **facultativo** no leiaute 1.3 do eSocial e o Sankhya **não possui gatilho** para preenchê-lo. Por isso, o envio do evento ao eSocial não é prejudicado pela ausência da descrição.

Se a sua empresa precisa que a descrição seja enviada, adote uma das alternativas:

- Solicite à **unidade Sankhya** uma **personalização** para alimentar o campo.
- Registre uma **sugestão de melhoria** na [comunidade Sankhya RH](https://community.sankhya.com.br/sankhya-rh), para que o time de produto avalie uma possível implementação no sistema.

**CAUSA**

A não geração do evento S-2206, ou a geração sem a descrição da alteração, pode ocorrer por diferentes motivos:

- **Data de alteração anterior à virada do eSocial:** O sistema não gera eventos com data anterior à data de virada cadastrada na empresa.
- **Situação no eSocial:** Incorreto.
- **Alteração salarial fora do processo padrão:** O reajuste foi lançado de forma divergente do fluxo padrão do sistema (solicitação de alteração de cargos e salários aprovada no **"Gerenciador DP"**), e por isso o evento não é gerado.
- **Descrição da alteração não preenchida:** O campo **DSCALT** é facultativo no leiaute 1.3 do eSocial e o Sankhya não possui gatilho para alimentá-lo, inclusive nos reajustes por dissídio.
