---
id: "https://developer.sankhya.com.br/recipes"
titulo: "Recipes"
url: "https://developer.sankhya.com.br/recipes"
trilha: "Recipes"
---

# Recipes

**API Gateway - Login**

Como fazer login via API Gateway Sankhya

In this Recipe

1. URL para fazer login via API Gateway
2. Criando a conexão
3. Configuração da requisição

```
xxxxxxxxxx
```

32

```
}
```

1

```
try {
```

2

```
  URL url = new URL("https://api.sankhya.com.br/login");
```

3

```
  HttpURLConnection conn = (HttpURLConnection) url.openConnection();
```

4

5

```
  conn.setRequestMethod("POST");
```

6

```
  conn.setRequestProperty("Content-Type", "application/json");
```

7

```
  conn.setRequestProperty("appkey"  , "db654b42-ea7f-11ed-a05b-0242ac120003");
```

8

```
  conn.setRequestProperty("token"   , "8fedf240-ea7f-11ed-a05b-0242ac120003");
```

9

```
  conn.setRequestProperty("username", "email.sankhya.id@valido.com");
```

10

```
  conn.setRequestProperty("password", "sua.senha.sankhya.id");
```

11

```
  conn.setDoOutput(true);
```

12

13

```
  if (conn.getResponseCode() == HttpURLConnection.HTTP_OK) {
```

14

```
    BufferedReader br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
```

15

```
    String inputLine;
```

16

```
    StringBuilder response = new StringBuilder();
```

17

18

```
    while ((inputLine = br.readLine()) != null) {
```

19

```
      response.append(inputLine);
```

20

```
    }
```

21

```
    br.close();
```

22

```
    ObjectMapper mapper = new ObjectMapper();
```

23

```
    try {
```

24

```
      this.setToken(mapper.readValue(response.toString(), Token.class));
```

25

```
    } catch (JsonProcessingException e) {
```

- 🦉

  ## API Gateway - Login

  Como fazer login via API Gateway Sankhya

  6 steps
- 🦉

  ## Jape - NativeSQLWithBatch

  21 steps
- 🦉

  ## Jape - Buscar Coleção pelo Finder

  12 steps
- 🦉

  ## Jape - NativeSQL

  11 steps
- 🦉

  ## Jape - String to Timestamp

  7 steps
- 🦉

  ## Jape - Date to String

  4 steps
- 🦉

  ## Jape - Transação manual

  9 steps
- 🦉

  ## Jape - Transação automática

  6 steps
- 🦉

  ## Japewrapper - Buscar um registro pela PK

  Recipe Description

  9 steps
- 🦉

  ## Japewrapper - Buscar coleção pelo find

  Recipe Description

  8 steps
- 🦉

  ## Japewrapper - Buscar um registro pelo find

  Recipe Description

  8 steps
- 🦉

  ## Japewrapper - Salvar um registro

  Recipe Description

  8 steps
- 🦉

  ## Japewrapper - Atualizar um registro PK

  Recipe Description

  9 steps
- 🦉

  ## Japewrapper - Remover um registro pela PK

  Recipe Description

  6 steps
- 🦉

  ## Japewrapper - Remover um registro pelo finder

  Recipe Description

  10 steps
- 🦉

  ## Snippet Java- Chamando uma procedure do JAVA

  Recipe Description

  12 steps
- 🦉

  ## Snippet Java- Gerar LOG Exception

  Recipe Description

  6 steps
- 🦉

  ## API Gateway - Logout

  Como fazer logout via API Gateway Sankhya

  4 steps
- 🦉

  ## Customizações - Confirmar Nota

  Veja aqui como confirmar notas utilizando Aplicações Java ou add-on.

  4 steps
- 🦉

  ## Customizações - Faturar Nota

  Veja aqui como faturar notas utilizando Aplicações Java ou add-on.

  5 steps
