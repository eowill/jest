Fala, turma! Bem-vindos ao nosso material de fixação sobre Testes Automatizados com Jest.

---

### 1. Breve Introdução ao Jest

*O que é o Jest?*
O Jest é um framework de testes em JavaScript focado na simplicidade, projetado para garantir a corretude e a confiabilidade de qualquer base de código JavaScript. Ele funciona perfeitamente com projetos usando Node, React, TypeScript, Vue, entre outros.

*Para que serve uma biblioteca de testes?*
Ela serve para automatizar a verificação do seu código. Em vez de você abrir o navegador ou o terminal e testar manualmente se uma função retorna o valor correto, a biblioteca roda scripts que fazem essa checagem de forma rápida e segura.

*Benefícios dos testes automatizados:*

* *Isolamento e Velocidade:* O Jest roda os testes em processos separados (isolados) para maximizar a performance e garantir que um teste não interfira no outro.
* *Prevenção de Bugs:* Alterar uma parte do código sabendo se quebrou ou não outra parte.
* *Cobertura de Código (Coverage):* O Jest consegue gerar relatórios que mostram exatamente quais linhas do seu código foram testadas e quais não foram, sem precisar de configurações complexas.
* *Mocks Fáceis:* Permite simular ("mockar") o comportamento de funções e objetos externos com uma API muito rica, isolando o escopo do que você realmente quer testar.

*Estrutura básica de um teste com Jest e Assertivas:*
Uma *assertiva* é uma afirmação que você faz sobre o resultado de um código. Se o resultado esperado bater com o real, o teste passa (PASS). Se não bater, ele falha.
A estrutura básica usa a função `test()` (ou `it()`), e a função `expect()` combinada com um "matcher" (como `toBe()`):

```javascript
test('descrição do teste', () => {
  // expect(resultado_da_sua_funcao).toBe(resultado_esperado);
});
```

Vamos praticar!
https://jestjs.io/docs/getting-started

---

### 2. Exercícios Simples (1–4)

*Nesta etapa, usaremos o matcher `toBe()`, ideal para comparar valores primitivos (números, strings, booleanos).*

#### Exercício 1: Calculadora Básica

* *Enunciado:* Um sistema de PDV (Ponto de Venda) precisa somar o valor de dois produtos. Crie um teste que garanta que a função de soma retorne o valor exato.
* *Código da função:*

```javascript
function somarPrecos(preco1, preco2) {
  return preco1 + preco2;
}
```

* *Objetivo do teste:* Verificar se ao passar os valores `15` e `25`, a função retorna `40`.
* *Dica básica de resolução:* Chame a função dentro de um `expect()` passando dois números e use o `.toBe()` para conferir o resultado.

#### Exercício 2: Saudação do Sistema

* *Enunciado:* Sempre que um cliente faz login, o sistema gera uma mensagem de boas-vindas. Você deve testar se a string final está sendo montada corretamente.
* *Código da função:*

```javascript
function gerarSaudacao(nome) {
  return `Olá, ${nome}! Bem-vindo ao sistema.`;
}
```

* *Objetivo do teste:* Validar se a função retorna a frase completa ao receber um nome, como "Maria".
* *Dica básica de resolução:* Lembre-se de que testes com strings precisam ter correspondência exata, incluindo espaços e pontuações no `.toBe()`.

#### Exercício 3: Verificação de Estoque

* *Enunciado:* O sistema precisa de uma função que retorne `true` se houver estoque positivo, e `false` se o estoque for zero ou negativo. Escreva testes para os dois cenários.
* *Código da função:*

```javascript
function temEstoque(quantidade) {
  return quantidade > 0;
}
```

* *Objetivo do teste:* Garantir que o retorno seja booleano correto de acordo com a quantidade passada.
* *Dica básica de resolução:* Crie dois blocos `test()`. Um passando um número positivo e outro passando `0`.

#### Exercício 4: Maioridade para Cadastro

* *Enunciado:* O aplicativo só permite o cadastro de usuários com 18 anos ou mais. Teste a regra de negócio.
* *Código da função:*

```javascript
function verificarMaioridade(idade) {
  if (idade >= 18) {
    return 'Acesso permitido';
  }
  return 'Acesso negado';
}
```

* *Objetivo do teste:* Testar o limite da condição (uma pessoa com exatamente 18 anos e uma com 17 anos).
* *Dica básica de resolução:* O `.toBe()` deve checar exatamente as strings "Acesso permitido" e "Acesso negado".

---

### 3. Exercícios Intermediários (5–8)

*Aqui vamos lidar com Arrays e Objetos. O matcher `.toBe()` não funciona bem para objetos/arrays por causa da referência de memória. Use `.toEqual()`, `.toContain()` e `.toHaveLength()`.*

#### Exercício 5: Adicionando ao Carrinho

* *Enunciado:* Teste a função que adiciona um novo item a uma lista de compras existente.
* *Código da função:*

```javascript
function adicionarAoCarrinho(carrinho, produto) {
  carrinho.push(produto);
  return carrinho;
}
```

* *Objetivo do teste:* Verificar se, ao adicionar "Teclado" em um array `['Mouse']`, a palavra "Teclado" passa a existir na lista.
* *Dica básica de resolução:* Use o matcher `.toContain()` para verificar se o item específico está dentro do array resultante.

#### Exercício 6: Criação de Perfil de Usuário

* *Enunciado:* A função abaixo recebe nome, email e idade, e retorna um objeto representando um usuário estruturado. Teste se as propriedades são mapeadas corretamente.
* *Código da função:*

```javascript
function criarPerfil(nome, email, idade) {
  return {
    nome: nome,
    contato: email,
    idade: idade,
    ativo: true
  };
}
```

* *Objetivo do teste:* Garantir que o objeto retornado possui todas as chaves e valores esperados.
* *Dica básica de resolução:* Para comparar objetos complexos e suas chaves/valores de forma profunda, utilize `.toEqual()`.

#### Exercício 7: Filtrando Produtos em Promoção

* *Enunciado:* Uma loja virtual quer filtrar apenas os produtos que possuem desconto. Crie um teste que verifique se o tamanho da lista resultante está correto.
* *Código da função:*

```javascript
function filtrarEmPromocao(produtos) {
  return produtos.filter(produto => produto.temDesconto === true);
}
```

* *Objetivo do teste:* Passar um array com 5 produtos (onde 3 têm desconto e 2 não) e verificar se o array resultante contém exatamente 3 elementos.
* *Dica básica de resolução:* Use o matcher `.toHaveLength(numero)` no `expect()` após rodar a função.

#### Exercício 8: Limpeza de Dados (Sanitização)

* *Enunciado:* Em cadastros reais, usuários costumam colocar espaços acidentais no início e fim do email. A função abaixo limpa a string antes de salvar no banco de dados. Teste este comportamento.
* *Código da função:*

```javascript
function limparEmail(email) {
  return email.trim().toLowerCase();
}
```

* *Objetivo do teste:* Garantir que um email mal formatado como `"   Aluno@ESCOLA.com  "` seja transformado em `"aluno@escola.com"`.
* *Dica básica de resolução:* Apesar de ser string (onde `.toBe` funcionaria), a manipulação requer atenção. Passe o email sujo na função e espere o valor final limpo.

---

### 4. Exercícios Avançados (9–12)

*Nestes exercícios, exploraremos cenários assíncronos (Promises/APIs), tratamento de exceções (erros) e o conceito de funções mockadas ("Easy Mocking").*

#### Exercício 9: Consulta Simbólica ao Banco de Dados (Async)

* *Enunciado:* Em uma aplicação real, buscar dados no banco é um processo assíncrono. Crie um teste assíncrono para verificar o retorno da Promise.
* *Código da função:*

```javascript
async function buscarUsuarioPorId(id) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({ id: id, nome: "Usuário Teste" });
    }, 100);
  });
}
```

* *Comportamento esperado:* A função deve resolver e retornar um objeto contendo o ID passado e o nome.
* *Dica básica de resolução:* Use `async` na declaração do seu teste e coloque o `await` antes da chamada da função no `expect()`, em conjunto com `.resolves.toEqual()`.

#### Exercício 10: Tratamento de Erros Assíncronos (Rejects)

* *Enunciado:* Caso ocorra uma falha de conexão na API, o sistema deve rejeitar a promessa com uma mensagem específica.
* *Código da função:*

```javascript
async function fazerLogin(usuario, senha) {
  return new Promise((resolve, reject) => {
    if (usuario !== "admin" || senha !== "1234") {
      reject("Credenciais inválidas");
    } else {
      resolve("Login efetuado");
    }
  });
}
```

* *Comportamento esperado:* O teste deve garantir que, ao passar senhas erradas, a promise seja rejeitada com a mensagem "Credenciais inválidas".
* *Dica básica de resolução:* Utilize `.rejects.toBe()` na cadeia do `expect()`. Não se esqueça de retornar a Promise ou usar `await`.

#### Exercício 11: Lançamento de Exceções (Throw)

* *Enunciado:* Tentar calcular o desconto de um produto com preço negativo deve parar a execução e lançar um Erro na aplicação. Teste se esse erro realmente acontece.
* *Código da função:*

```javascript
function calcularDesconto(preco, desconto) {
  if (preco < 0) {
    throw new Error("O preço não pode ser negativo");
  }
  return preco - desconto;
}
```

* *Comportamento esperado:* O teste deve forçar o erro passando um preço negativo e verificar a ocorrência e a mensagem da exceção.
* *Dica básica de resolução:* Envolva a chamada da função testada dentro de uma arrow function anônima dentro do `expect()`, por exemplo: `expect(() => suaFuncao(args))`, e utilize `.toThrow()`.

#### Exercício 12: Introdução aos Mocks (Espiões)

* *Enunciado:* O Jest permite criar Mocks ("imitações" controladas) para saber se uma função externa foi chamada. Crie um teste que verifique se a função de callback foi executada.
* *Código da função:*

```javascript
function processarPagamento(valor, notificarCliente) {
  if (valor > 0) {
    notificarCliente(valor);
  }
}
```

* *Comportamento esperado:* Ao passar um valor positivo, a função `notificarCliente` deve ser executada pelo menos uma vez.
* *Dica básica de resolução:* No seu arquivo de teste, crie um mock simples usando `const mockNotificar = jest.fn()`. Passe-o para a função principal e verifique se ele foi ativado usando o matcher `.toHaveBeenCalled()`.


