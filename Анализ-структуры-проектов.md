Для того, чтобы выявлять в проекте сами микросервисы, их свойства и взаимодействия между ними, необходимо выделить структуры, при помощи которых они задаются. Затем можно составлять `CodeQL` запросы для поиска этих структур в исходном коде проекта. Далее представлен список структур, или уже добавленных в поиск, или планирующихся к добавлению.

### Зависимости в `pom.xml`.

Большое количество информации о каждом модуле проекта можно получить из `pom.xml` файлов, а точнее, из блоков `<dependency>`.

1. Зависимость, обозначающая, что сервис является [клиентом конфигурационного сервера](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_client_side_usage). Во время настройки он будет обращаться за конфигурацией к специальному серверу, по умолчанию находящемуся на порту 8888. 
```xml
<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```
2. Зависимость, обозначающая, что сервис является [конфигурационным сервером](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_quick_start), то есть содержит в себе расширенную информацию о сервисах системы.
```xml
<dependency>
		<groupId>org.springframework.cloud</groupId>
		<artifactId>spring-cloud-config-server</artifactId>
</dependency>
```
3. Зависимость, обозначающая, что сервис является [Eureka-сервером](https://cloud.spring.io/spring-cloud-netflix/reference/html/#netflix-eureka-server-starter). Он выполняет функции так называемого `discovery`-сервера, то есть отвечает за предоставление микросервисам доступа друг к другу. Каждый сервис, являющийся `discovery`-клиентом, при запуске должен зарегестрироваться в `discovery`-сервере и затем отправлять ему `heartbeat`-сигналы для подтверждения своей работоспособности. Когда одному клиенту нужно отправить запрос другому, он обращается за адресом к серверу.
```xml
<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```
4. Зависимость, обозначающая, что сервис является [Eureka-клиентом](https://cloud.spring.io/spring-cloud-netflix/reference/html/#netflix-eureka-client-starter).
```xml
<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```
5. Зависимость, обозначающая, что запросы, которые делает сервис, отслеживаются библиотекой [Brave](https://www.baeldung.com/java-brave#brave) и обрабатываются [Zipkin](https://www.baeldung.com/java-brave#zipkin) сервером. Это позволяет фиксировать путь каждого сделанного запроса между сервисами и получать, таким образом, больше представлений о системе.
```xml
<dependency>
            <groupId>io.zipkin.reporter2</groupId>
            <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

### Конфигурационные файлы сервисов

Для гибкой настройки сервисов Spring использует специальные конфигурационные файлы, которые могут содержать много информации о сервисе.

1. Имя сервиса, его идентификатор в системе. Зная имя, можно отслеживать запросы, которые другие сервисы могут делать к рассматриваемому.
```yaml
spring:
  application:
    name: api-gateway
```
В работе для поиска таких записей реализован [запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query-js/locate-service-names.ql).

2. Организация запросов к сервису со стороны фронтенда. В строке `uri:` находится имя сервиса в системе `discovery`-сервера, то есть идентификатор, по которому нужно запрашивать его адрес. `predicates:` содержит "маски", позволяющие определить направление запроса из фронтенда. Сервисы, отвечающие за предоставление пользователям доступа к системе, используют эту информацию для правильного распределения запросов.
```yaml
    gateway:
      routes:
        - id: vets-service
          uri: lb://vets-service
          predicates:
            - Path=/api/vet/**
```
В работе для поиска таких записей реализован [запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query-js/locate-routes-of-services-in-frontend.ql).

3. При помощи такой записи можно задать адрес конфигурационного сервера, к которому сервис будет обращаться. В примере ниже при отсутствии переменной `CONFIG_SERVER_URL` сервис обратится за конфигурацией к порту 8888, на нем сервер запускается по умолчанию.
```yaml
  config:
    import: optional:configserver:${CONFIG_SERVER_URL:http://localhost:8888/}
```
4. При помощи такой записи в настройках конфигурационного сервера можно указать ссылку на репозиторий, где находится расширенная конфигурация сервисов. Например, для [этого](https://github.com/spring-petclinic/spring-petclinic-microservices) проекта конфигурационный репозиторий выглядит [так](https://github.com/spring-petclinic/spring-petclinic-microservices-config).
```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/...
```
В работе для поиска таких записей реализован [запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query-js/locate-config-server-link.ql).

### Анализ исходного кода

`CodeQL` позволяет исследовать исходный код как синтаксически, так и с точки зрения [графа потока управления](https://codeql.github.com/codeql-standard-libraries/java/semmle/code/java/ControlFlowGraph.qll/module.ControlFlowGraph.html). В рамках этого семестра были реализованы только синтаксические запросы, более сложные выносятся как планы на следующий. Среди реализованных:

1. [Запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query/eureka-discovery-server.ql) для поиска Eureka-клиентов по аннотации `@EnableEurekaServer`.
2. [Запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query/eureka-discovery-clients.ql) для поиска Eureka-клиентов по аннотации `@EnableDiscoveryClient`.
3. [Запрос](https://github.com/p1onerka/microservices-diagrams/blob/main/codeql-query/rest-requesters.ql) для поиска REST-запросов в коде.