1. **Установка**:  
   ```bash  
   git clone https://github.com/Valtin83/Recommendation-system-II./mvnw clean install 

2. **Запуск**:
java -jar target/Recommendation-system-II.jar 

3. **Переменные среды (добавить в application.properties)**:
spring.datasource.url=jdbc:postgresql://localhost:5432/Rec_system
spring.datasource.username=R_S

4. ### **4. Документация API (Swagger)**  
 4.1 Подключите SpringDoc в `pom.xml`:  
   ```xml  
   <dependency>  
     <groupId>org.springdoc</groupId>  
     <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>  
     <version>2.8.6</version>  
   </dependency>  ```

 4.2 После запуска API будет доступно на:

http://localhost:8080/swagger-ui.html  
