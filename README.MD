# JavaBot BizHawk - Reboot com Clean Architecture

Bot em Java para integração com o emulador BizHawk e automação de exploração no *Pokémon Crystal*, reconstruído do zero com foco em organização, testabilidade e evolução sustentável da base de código. A estrutura proposta segue a separação entre domínio, aplicação e infraestrutura, mantendo a lógica central desacoplada de socket, MySQL e leitura de arquivos externos [1][2].

## Objetivo

Este projeto tem como objetivo:

- Conectar ao BizHawk via socket.
- Ler memória do jogo em tempo real.
- Enviar comandos de joypad para movimentação automática.
- Mapear colisões em grid.
- Persistir dados em MySQL.
- Crescer de forma limpa, com responsabilidades bem separadas [1][3].

## Visão arquitetural

A reconstrução será guiada por uma abordagem pragmática de Clean Architecture com Ports and Adapters. Nessa abordagem, o núcleo do sistema concentra modelos e regras de negócio, enquanto integrações como BizHawk, MySQL e leitura de arquivo ficam na borda da aplicação [1][4].

### Camadas propostas

```text
com.allanrodrigues.javabot
├── bootstrap
│   └── App.java
├── domain
│   ├── model
│   └── port
│       ├── in
│       └── out
├── application
│   └── service
├── infrastructure
│   ├── config
│   ├── emulator
│   ├── persistence
│   └── control
└── shared
```

Essa organização segue a ideia de manter entidades e casos de uso independentes de detalhes externos, algo amplamente adotado em exemplos de Clean Architecture em Java [1][2].

## Stack inicial

- Java 21 ou Java 17 LTS.
- Maven como ferramenta de build.
- MySQL para persistência.
- Dotenv ou leitura equivalente para configuração local.
- JUnit 5 para testes.
- SLF4J + Logback para logging.

A estrutura padrão de diretórios Maven usa `src/main/java`, `src/main/resources`, `src/test/java` e `src/test/resources`, o que facilita build, testes e padronização do repositório [5][6].

## Passo a passo para começar

### 1. Criar o repositório no GitHub

1. Crie um novo repositório, por exemplo: `javabot-bizhawk`.
2. Marque a opção para iniciar com `README` apenas se quiser substituir depois.
3. Clone localmente:

```bash
git clone git@github.com:SEU_USUARIO/javabot-bizhawk.git
cd javabot-bizhawk
```

### 2. Criar a estrutura do projeto Maven

Crie um projeto Maven vazio ou use o arquétipo padrão. O layout recomendado para projetos Java com Maven coloca código-fonte e recursos em diretórios separados por finalidade [5][6].

Estrutura inicial:

```text
javabot-bizhawk/
├── pom.xml
├── .gitignore
├── README.md
└── src/
    ├── main/
    │   ├── java/
    │   └── resources/
    └── test/
        ├── java/
        └── resources/
```

### 3. Definir o pacote base

Use desde o início o pacote raiz correto:

```java
package com.allanrodrigues.javabot;
```

Evite nomes aninhados e redundantes no root package, porque isso piora navegação, manutenção e futuras refatorações [2].

### 4. Criar a árvore de pacotes

Dentro de `src/main/java/com/allanrodrigues/javabot`, crie:

```text
bootstrap/
domain/model/
domain/port/in/
domain/port/out/
application/service/
infrastructure/config/
infrastructure/emulator/
infrastructure/persistence/
infrastructure/control/
shared/exception/
```

### 5. Criar o `pom.xml`

Dependências iniciais sugeridas:

- MySQL Connector/J
- dotenv-java, se quiser usar `.env`
- JUnit Jupiter
- Mockito
- SLF4J API
- Logback Classic

Exemplo inicial:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.allanrodrigues</groupId>
    <artifactId>javabot-bizhawk</artifactId>
    <version>0.1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.10.2</junit.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.33</version>
        </dependency>

        <dependency>
            <groupId>io.github.cdimascio</groupId>
            <artifactId>dotenv-java</artifactId>
            <version>3.0.0</version>
        </dependency>

        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.13</version>
        </dependency>

        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.5.6</version>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>5.12.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### 6. Criar `.gitignore`

Use um `.gitignore` mínimo para Java/Maven:

```gitignore
target/
.idea/
.vscode/
*.iml
.env
```

Não versione `.env`, credenciais ou arquivos locais de configuração sensíveis [7][8].

### 7. Criar a primeira classe de bootstrap

Crie `src/main/java/com/allanrodrigues/javabot/bootstrap/App.java`:

```java
package com.allanrodrigues.javabot.bootstrap;

public class App {
    public static void main(String[] args) {
        System.out.println("JavaBot bootstrap iniciado.");
    }
}
```

Aqui o objetivo ainda não é implementar a lógica do bot, e sim validar que o projeto sobe corretamente e que a base estrutural está saudável [1].

### 8. Criar os primeiros modelos de domínio

Comece pelo domínio puro, sem socket nem banco:

- `Position`
- `Direction`
- `GameMode`
- `CollisionMap`

Esses objetos devem ser POJOs e enums simples, sem dependência de JDBC, socket ou configuração externa, porque o domínio deve permanecer independente dos detalhes de infraestrutura [1][4].

### 9. Definir as portas de saída

Crie interfaces em `domain/port/out` para expressar o que o núcleo precisa do mundo externo:

- `EmulatorReaderPort`
- `JoypadPort`
- `CollisionMapRepositoryPort`
- `GameModeSourcePort`

Exemplo:

```java
package com.allanrodrigues.javabot.domain.port.out;

import com.allanrodrigues.javabot.domain.model.Direction;

public interface JoypadPort {
    void press(Direction direction);
}
```

Essa separação faz com que a aplicação dependa de abstrações, e não diretamente do BizHawk ou do MySQL [1][4].

### 10. Criar os serviços da aplicação

Depois do domínio e das portas, implemente:

- `ExplorationService`
- `GameModeController`

Esses serviços devem orquestrar a regra de negócio usando apenas modelos e interfaces. Eles ainda não devem saber como o socket funciona nem como a query SQL é escrita [1][2].

### 11. Implementar a infraestrutura

Agora sim crie os adapters concretos:

- `BizHawkSocketClient`
- `EmulatorMemoryReader`
- `EmulatorMapReader`
- `JoypadSocketAdapter`
- `EmulatorStateReader`
- `MySqlMapCollisionRepository`
- `FileGameModeSource`
- `DatabaseConfig`
- `EnvConfig`

A borda de infraestrutura é o lugar certo para detalhes como `ServerSocket`, JDBC, protocolo do emulador e leitura de arquivo [9][4].

### 12. Criar um fluxo vertical mínimo

Antes de tentar recriar o bot inteiro, entregue primeiro um fluxo pequeno e útil:

1. Conectar ao BizHawk.
2. Ler posição atual do jogador.
3. Exibir log da posição.
4. Enviar um comando de movimento.

Esse tipo de implementação incremental reduz risco e ajuda a validar cedo as partes mais críticas da integração [10].

### 13. Adicionar testes desde cedo

Priorize testes unitários para:

- `Position`
- `CollisionMap`
- `ExplorationService`
- `GameModeController`

Como os serviços dependem de portas, você poderá mockar facilmente o emulador e o repositório, o que é uma das principais vantagens dessa arquitetura [1][2].

### 14. Criar milestones no GitHub

Sugestão de milestones:

- Milestone 1: projeto sobe e compila.
- Milestone 2: domínio modelado.
- Milestone 3: portas definidas.
- Milestone 4: integração básica com BizHawk.
- Milestone 5: persistência MySQL.
- Milestone 6: random walk.
- Milestone 7: mapeamento de colisões.
- Milestone 8: controle de modo externo.

## Roadmap sugerido

| Fase | Entrega | Critério de pronto |
|------|---------|--------------------|
| 0 | Esqueleto Maven + pacote base | Projeto compila [5][6] |
| 1 | Domínio | Modelos puros sem dependências externas [1] |
| 2 | Portas | Interfaces de entrada e saída definidas [4] |
| 3 | Aplicação | Serviços orquestrando casos de uso [1] |
| 4 | Emulador | Leitura e escrita via socket funcionando [4] |
| 5 | Persistência | Salvando colisões no MySQL [9] |
| 6 | Automação | Random walk e exploração ativa |
| 7 | Controle externo | Leitura de modo e servidor separados |

## Convenções do projeto

- `App` apenas faz bootstrap.
- Regras de negócio ficam em `domain` e `application`.
- Nada de SQL no domínio.
- Nada de socket no domínio.
- Nada de classe “Deus” centralizando tudo.
- Cada integração externa deve implementar uma porta.
- Nomes devem revelar intenção, por exemplo `EmulatorMapReader` em vez de `Map` [2][1].

## Primeiras issues para abrir no GitHub

- Criar estrutura base Maven.
- Configurar pacote `com.allanrodrigues.javabot`.
- Adicionar `App.java`.
- Criar modelos `Position`, `Direction`, `GameMode` e `CollisionMap`.
- Criar interfaces de portas de saída.
- Implementar `ExplorationService` inicial.
- Implementar cliente socket do BizHawk.
- Criar conexão MySQL.
- Criar persistência de colisões.
- Adicionar testes unitários iniciais.

## Comandos úteis

Build:

```bash
mvn clean compile
```

Testes:

```bash
mvn test
```

Executar aplicação:

```bash
mvn exec:java -Dexec.mainClass="com.allanrodrigues.javabot.bootstrap.App"
```

## Status inicial recomendado

No primeiro commit útil, o projeto já deve conter:

- estrutura Maven pronta;
- pacote base correto;
- `App.java` funcionando;
- domínio inicial criado;
- portas principais definidas.

Esse ponto já é suficiente para publicar no GitHub com um roadmap claro e começar a implementar o bot em fatias pequenas, sem repetir o problema anterior de concentração excessiva em um único pacote [2][1].
