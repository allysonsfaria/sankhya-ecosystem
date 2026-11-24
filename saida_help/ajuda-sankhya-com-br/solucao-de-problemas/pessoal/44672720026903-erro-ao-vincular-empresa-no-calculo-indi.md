---
id: "44672720026903"
titulo: "Erro ao vincular empresa no cálculo individual  (Empresa Pessoal não existe ou está inativo ou não pode ser usado aqui.)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44672720026903-Erro-ao-vincular-empresa-no-c%C3%A1lculo-individual-Empresa-Pessoal-n%C3%A3o-existe-ou-est%C3%A1-inativo-ou-n%C3%A3o-pode-ser-usado-aqui"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-10T20:24:53Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao vincular empresa no cálculo individual  (Empresa Pessoal não existe ou está inativo ou não pode ser usado aqui.)

**Mensagem**

Empresa Pessoal não existe ou está inativo ou não pode ser usado aqui.

**Situação**

A mensagem **"Empresa Pessoal não existe ou está inativo ou não pode ser usado aqui"** ao tentar realizar o cálculo individual de férias indica que há uma **inconsistência no cadastro da empresa** ou nas **configurações de vínculo** entre a empresa e o módulo de Pessoal.

Este erro impede que o sistema identifique corretamente a empresa para processar o cálculo de férias do colaborador.

## 📋 Principais causas do erro

O erro ocorre devido a problemas no cadastro da empresa, sendo as causas mais comuns:

- ✅ A empresa **não está marcada como "Ativa"** no cadastro
- ✅ A empresa **não possui vínculo com a Empresa Matriz**
- ✅ A empresa **não está configurada para o módulo de Pessoal**
- ✅ O usuário **não possui permissão** para acessar aquela empresa específica
- ✅ A empresa está **inativa** ou com cadastro incompleto

**Solução**

1. Acesse **Configurações > Cadastros > Empresas**
2. Localize a empresa que você está tentando utilizar no cálculo de férias
3. Verifique se o campo **"Ativa"** está marcado
4. Caso não esteja marcado:
   - Marque o campo **"Ativa"**
   - Salve as alterações
   - **Faça logout do sistema**
   - **Faça login novamente** para que a alteração seja aplicada

**⚠️ Importante:** Sem a marcação "Ativa", a empresa não ficará disponível para seleção nas rotinas de Pessoal, incluindo o cálculo de férias.

---

### 2️⃣ Verifique o vínculo com a Empresa Matriz

**Passo a passo:**

1. Acesse **Configurações > Cadastros > Empresas**
2. Localize a empresa em questão
3. Verifique se o campo **"Empresa Matriz"** está preenchido
4. **Mesmo que a empresa seja a matriz**, é necessário preencher este campo apontando para ela mesma
5. Caso não esteja preenchido:
   - Preencha o campo **"Empresa Matriz"** com o código da própria empresa (se for matriz) ou com o código da empresa matriz do grupo
   - Salve as alterações

**⚠️ Atenção:** A ausência do vínculo com a empresa matriz é uma das causas mais comuns deste erro, especialmente ao gerar resumos e cálculos de folha.

---

### 3️⃣ Verifique as configurações de Pessoal da empresa

**Passo a passo:**

1. Ainda na tela **Configurações > Cadastros > Empresas**
2. Localize a empresa
3. Verifique se existem configurações específicas do módulo de Pessoal:
   - Abas ou seções relacionadas a "Pessoal" ou "RH"
   - Parâmetros de folha de pagamento
   - Configurações de férias
4. Certifique-se de que todos os campos obrigatórios estão preenchidos
5. Salve as alterações caso tenha feito ajustes

---

### 4️⃣ Verifique as permissões do usuário

**Passo a passo:**

1. Acesse **Configurações > Controle de Acesso > Usuários**
2. Localize o usuário que está tentando realizar o cálculo de férias
3. Verifique se o campo **"Empresa"** está preenchido e inclui a empresa em questão
4. Caso a empresa não esteja vinculada ao usuário:
   - Adicione a empresa ao cadastro do usuário
   - Salve as alterações
   - Solicite que o usuário faça **logout e login** novamente

---

### 5️⃣ Verifique o cadastro do funcionário

**Passo a passo:**

1. Acesse **Pessoal+ > Cadastros > Configuração Funcionários**
2. Localize o funcionário para o qual você está tentando calcular as férias
3. Verifique se:
   - ✅ O campo **"Empresa"** está preenchido corretamente
   - ✅ O funcionário está **ativo**
   - ✅ Existe **período aquisitivo de férias** cadastrado
   - ✅ O **departamento** vinculado ao funcionário está ativo
4. Caso algum desses itens esteja incorreto, corrija e salve as alterações

---

### 6️⃣ Limpe o cache e tente novamente

 🎯 Resumo da solução

Para resolver o erro **"Empresa Pessoal não existe ou está inativo ou não pode ser usado aqui"** no cálculo individual de férias:

1. ✅ **Marque a empresa como "Ativa"** no cadastro de empresas
2. ✅ **Preencha o campo "Empresa Matriz"** (mesmo que seja a própria empresa)
3. ✅ **Verifique as configurações de Pessoal** da empresa
4. ✅ **Confirme as permissões do usuário** para acessar a empresa
5. ✅ **Valide o cadastro do funcionário** (ativo, empresa correta, período aquisitivo)
6. ✅ **Faça logout e login** após as alterações
7. ✅ **Limpe o cache** do navegador
8. ✅ **Tente realizar o cálculo** novamente

**Resultado esperado:**

- A empresa será exibida corretamente na tela de cálculo de férias
- O sistema permitirá selecionar a empresa sem erros
- O cálculo individual de férias será processado normalmente
- Todos os dados da empresa estarão disponíveis para as rotinas de Pessoal

Seguindo estes passos, você conseguirá resolver o erro de vínculo de empresa no cálculo individual de férias e prosseguir normalmente com as rotinas de Pessoal!
