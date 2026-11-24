---
id: "44555524067095"
titulo: "Parte patronal (CPP) de pró-labore e CLT não aparece no Resumo da Folha: causas e como corrigir"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44555524067095-Parte-patronal-CPP-de-pr%C3%B3-labore-e-CLT-n%C3%A3o-aparece-no-Resumo-da-Folha-causas-e-como-corrigir"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-10-27T19:40:13Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS", "KCS OUT_26"]
---

# Parte patronal (CPP) de pró-labore e CLT não aparece no Resumo da Folha: causas e como corrigir

Por que a parte patronal de sócios com pró-labore e colaboradores CLT não aparece no Resumo da Folha?

A parte patronal é exibida na seção **"Resumo GPS"**, no campo **"Parte Empresa"**, do **"Resumo da Folha"**. Quando o valor não aparece, a causa mais comum é o **preenchimento incompleto do cadastro do funcionário**, em especial o campo **"Tabela de Categoria [FGTS]"** dos sócios com pró-labore. Também podem influenciar as configurações do **registro fiscal** e do **regime tributário da empresa**.

### Como corrigir a ausência da parte patronal do pró-labore

Preencha a Tabela de Categoria [FGTS] do sócio e emita novamente o resumo.

**(1)** Acesse **"Configuração Funcionários"** (Configurações » Cadastros » Pessoal » Configuração Funcionários) e localize o cadastro do sócio com pró-labore.

**(2)** Preencha o campo **"Tabela de Categoria [FGTS]"** e salve o cadastro.

![Imagem 1: (2) Preencha o campo "Tabela de Categoria (FGTS)" e salve o cadastro.](https://ajuda.sankhya.com.br/hc/article_attachments/44573508912407)

**(3)** Acesse **"Resumo da Folha"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas » Resumo da Folha) e emita um novo resumo.

**(4)** Na seção **"Resumo GPS"**, confira se o campo **"Parte Empresa"** exibe o valor patronal referente ao pró-labore.

### O que conferir quando a parte patronal dos colaboradores CLT também não aparece

Verifique os cadastros dos funcionários, o registro fiscal e o cadastro da empresa.

1. **Configuração Funcionários:** confirme se o campo **Tipo de Tabela de INSS/IRRF/SAL.FAM** está configurado como **A – Empresas Privadas** para todos os colaboradores.
2. **Registro Fiscal** (Pessoal+ » Cadastros » Registro Fiscal):

   - Na aba **Geral**, confira se o campo **Percentual de INSS** está preenchido corretamente. Para empresas do regime geral, a alíquota patronal básica geralmente é de 20%, devendo ser confirmada conforme o enquadramento da empresa.
   - Na aba **Histórico Registro Fiscal**, verifique se existe um registro para a referência em que o resumo está sendo emitido. Caso exista, confira também o campo **Perc. INSS**.
3. **Empresas** (Configurações » Cadastros » Empresas): na aba **Natureza**, confira o campo **Cód. Regime Tribut.** e valide se as opções referentes ao **Simples Nacional** estão marcadas de acordo com o enquadramento tributário da empresa.
4. Após realizar as conferências e os ajustes necessários, emita novamente o relatório **Resumo da Folha** e verifique se o valor apresentado no campo **Parte Empresa** está correto.

### Quando a ausência da parte patronal é esperada

Em alguns regimes tributários, o valor patronal não é exibido ou é calculado de outra forma.

- **Simples Nacional:** em regra, a empresa não recolhe a contribuição previdenciária patronal sobre a folha, porque ela está incluída no **DAS**. Nesse caso, o **"Percentual de INSS"** do registro fiscal deve ser **0**, e a ausência do valor no resumo é esperada.
- **Desoneração da folha (CPRB):** os 20% sobre a folha são substituídos por um percentual sobre a receita bruta, o que altera a exibição dos valores no resumo. Além disso, a base de INSS do **13º salário** não compõe a base da contribuição patronal das empresas desoneradas. Para saber mais basta acessar o artigo [Reoneração da folha: o que muda e como configurar](https://ajuda.sankhya.com.br/hc/pt-br/articles/31031737058839-Reonera%C3%A7%C3%A3o-da-folha-o-que-muda-e-como-configurar)
