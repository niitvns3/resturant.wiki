Welcome to the resturant wiki!

Document:  Restaurant & Review Management Systems

Software Requirement
JDK: -	
D:\restaurant\restaurant>java -version
java version "17.0.12" 2024-07-16 LTS
Java(TM) SE Runtime Environment (build 17.0.12+8-LTS-286)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.12+8-LTS-286, mixed mode, sharing)

Maven: -
D:\restaurant\restaurant>mvn -v
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\apache-maven-3.9.9
Java version: 17.0.12, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-17
Default locale: en_IN, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"

H2  DB: 

Database JDBC URL [Connecting through datasource 'HikariDataSource (HikariPool-1)']
 Database version: 2.3.232
 


 

 

 
 
Command to Generate .war File 
D:\restaurant\restaurant>mvn clean install

Execute the .war
D:\restaurant\restaurant>java -jar target/restaurant-0.0.1-SNAPSHOT.war 







API Invocation Details
=========================================
Save the Data:   Restaurant 

 

 



 

 

Entry Point of the Application
=========================================
RestaurantApplication.java
package com.resturent.restaurant;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.domain.EntityScan;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@SpringBootApplication
@EntityScan("com.resturent.restaurant.model") // add this if your entities are in a sub-package
@EnableJpaRepositories("com.resturent.restaurant.repository")

public class RestaurantApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(RestaurantApplication.class, args);
        
    }
/*

@Bean
CommandLineRunner demo() {
   return args -> {
        restaurantRepositoryService.saveData();
    };
} */

}

==========================================
Model (POJO) FILES

Restaurant.java
package com.resturent.restaurant.model;
import com.resturent.restaurant.enumtype.PriceRangeType;

import jakarta.persistence.*;
import lombok.*;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
 // It's best practice to use lowercase table names
public class Restaurant {

  @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // auto-increment in H2
   @ Column(name = "id", unique = true, nullable = false)
    private Long id;

    @Column(name = "name")
    private String name;

     @Column(name = "cuisineType")
    private String cuisineType;

     @Column(name = "address")
    private String address;

    @Enumerated(EnumType.STRING) 
    private PriceRangeType pricerange; // You can convert this to an enum later if needed
   
    
     public Restaurant(String name, String cuisineType, String address, PriceRangeType pricerange) {
        this.name = name;
        this.cuisineType = cuisineType;
        this.address = address;
        this.pricerange = pricerange;
    }

}


Review.java
package com.resturent.restaurant.model;



import jakarta.persistence.*;
import lombok.*;
import com.resturent.restaurant.enumtype.StatusType;


@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
 // It's best practice to use lowercase table names
 public class Review 
{

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // auto-increment in H2
    @ Column(name = "id", unique = true, nullable = false)
    private Long id;


    
    @Column(name = "review_id")
    private String  review_id; 

    @Column(name = "rating")
    private String rating; 

    @Column(name = "comment")
    private String comment; 

    @Column(name = "visitdate")
    private String visitdate; 

    
    @Enumerated(EnumType.STRING) 
    private StatusType status; 

    
    

    public Review(String rating, String comment,String visitdate,StatusType status, String review_id) {
        this.rating = rating;
        this.comment = comment;
        this.visitdate = visitdate;
        this.status = status;
        this.review_id = review_id;
    }

 }

Repo File

RestaurantRepository.java

package com.resturent.restaurant.repository;

import com.resturent.restaurant.model.Restaurant;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface RestaurantRepository extends JpaRepository<Restaurant, Long> {
    // You can define custom queries here if needed
}





ReviewRepository.java


package com.resturent.restaurant.repository;

import com.resturent.restaurant.model.Review;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface ReviewRepository extends JpaRepository<Review, Long> {
    // You can define custom queries here if needed
}

Rest Controller

RestaurantController.java

package com.resturent.restaurant.restcontroller;

import com.resturent.restaurant.model.Restaurant;
import com.resturent.restaurant.model.Review;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import com.resturent.restaurant.service.RestaurantRepositoryService;
import com.resturent.restaurant.service.ReviewRepositoryService;

import java.util.List;

@RestController
@RequestMapping("/api")
public class RestaurantController
{
    @Autowired
    private RestaurantRepositoryService restaurantRepositoryService;
    
    @Autowired
    private ReviewRepositoryService reviewRepositoryService;
    

    @PostMapping("/saveRestaurant")
    public Restaurant saveRestaurant(@RequestBody Restaurant restaurant) {
      return  restaurantRepositoryService.saveDataRestaurant(restaurant);
        
    }

    @GetMapping("/allrestaurant")
    public List<Restaurant>  getRestaurant() {  
        return  restaurantRepositoryService.getAllRestaurant();
    }



    @PostMapping("/saveReview")
    public Review saveReview(@RequestBody Review Review) {
      return  reviewRepositoryService.saveDataReview(Review);
        
    }

    @GetMapping("/allReview")
    public List<Review>  getReview() {  
        return  reviewRepositoryService.getAllReview();
    }


}

Service File

RestaurantRepositoryService.java


package com.resturent.restaurant.service;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.transaction.annotation.Transactional;

import com.resturent.restaurant.repository.RestaurantRepository;
import com.resturent.restaurant.model.Restaurant;
import java.util.*;

@Service
public class RestaurantRepositoryService {

    @Autowired
    private RestaurantRepository restaurantRepository;

    @Transactional  // 👈 holds transaction until method completes
    public  Restaurant  saveDataRestaurant(Restaurant data)  {
       
        List <Restaurant> list = new ArrayList<>();
        list = restaurantRepository.findAll();
        System.out.println(list);
       return  restaurantRepository.save(data);
 
    }

    @Transactional  // 👈 holds transaction until method completes
    public  List <Restaurant>  getAllRestaurant()  {
        List <Restaurant> list = new ArrayList<>();
        list = restaurantRepository.findAll();
        return list;
    }

}



ReviewRepositoryService.java
================================================


package com.resturent.restaurant.service;

import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.transaction.annotation.Transactional;

import com.resturent.restaurant.repository.ReviewRepository;
import com.resturent.restaurant.model.Review;
import java.util.*;

@Service
public class ReviewRepositoryService {

    @Autowired
    private ReviewRepository reviewRepository;

    @Transactional  // 👈 holds transaction until method completes
    public  Review  saveDataReview(Review data)  {
              return  reviewRepository.save(data);
 
    }

    @Transactional  // 👈 holds transaction until method completes
    public  List <Review>  getAllReview()  {
        List <Review> list = new ArrayList<>();
        list = reviewRepository.findAll();
        return list;
    }

}



Common Enum type
PriceRangeType.java
package com.resturent.restaurant.enumtype;
public enum PriceRangeType { LOW, MEDIUM, HIGH}

StatusType.java
package com.resturent.restaurant.enumtype;
public enum  StatusType { PENDING, APPROVED}


application.properties
===================

spring.application.name=restaurant
server.port=8080

# Use file-based H2 DB (data stored in local file)
spring.datasource.url=jdbc:h2:file:./data/mydb;AUTO_SERVER=TRUE
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA config
spring.jpa.hibernate.ddl-auto=update  
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect


pom.xml

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.4</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.resturent</groupId>
    <artifactId>restaurant</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>war</packaging>
    <name>restaurant</name>
    <description>Demo project for Spring Boot</description>
    <url/>
    <licenses>
        <license/>
    </licenses>
    <developers>
        <developer/>
    </developers>
    <scm>
        <connection/>
        <developerConnection/>
        <tag/>
        <url/>
    </scm>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        

<dependency>
        <groupId>jakarta.persistence</groupId>
        <artifactId>jakarta.persistence-api</artifactId>
        
    </dependency>

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>





Project File Structure

 


Git Command to Maintain the Code version

create a new repository on the command line
echo "# resturant" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/niitvns3/resturant.git
git push -u origin main



 push an existing repository from the command line
git remote add origin https://github.com/niitvns3/resturant.git
git branch -M main
git push -u origin main

     
 
 



	
