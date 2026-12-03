# ByteBank (Java) — V2
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Continuação do projeto "ByteBankJava", com mais conhecimentos recém aprendidos no projeto, como testes automatizados utilizando a biblioteca jUnit.

    Cursos usados como fonte de conhecimento:
        * Java OO: entendendo a Orientação a Objetos
        * Java Polimorfismo: entenda heranca e interfaces
        * Java Exceções: aprenda a criar, lançar e controlar exceções
        * Java e java.lang: programe com a classe Object e String
        * Java e java.util: Coleções, Wrappers e Lambda expressions
        * TDD e Java: testes automatizados com JUnit
        

## O que pratiquei aqui
- Mesma base de contas e clientes, agora com testes JUnit (8 `@Test`)
- Enums de mensagens (`ExceptionsEnum`, `MessageSuccessEnum`) e `InsufficientBalanceException`
- Endereços residencial e comercial por herança (`AddressResidential`, `AddressCommercial`)

## Stack
- Java 11 · Spring Boot 2.6.4 (só como base de build) · JUnit Jupiter 5.7.0 · Maven

## Como rodar
```bash
./mvnw test
```

## Por onde começar a ler
- [`src/main/java/br/com/ByteBankJavav2/application/template/CurrentAccount.java`](src/main/java/br/com/ByteBankJavav2/application/template/CurrentAccount.java) — conta corrente
- [`src/main/java/br/com/ByteBankJavav2/application/exception/InsufficientBalanceException.java`](src/main/java/br/com/ByteBankJavav2/application/exception/InsufficientBalanceException.java) — exceção de saldo
- [`src/test/java/br/com/ByteBankJavav2/ByteBankJavaV2ApplicationTests.java`](src/test/java/br/com/ByteBankJavav2/ByteBankJavaV2ApplicationTests.java) — testes

## O que eu faria diferente hoje
- Usar AssertJ e `@ParameterizedTest` nos casos de saque e transferência.
- Dinheiro com `BigDecimal` e `record` para valores imutáveis.
