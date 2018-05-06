Account service has following integration in place : 
1. Swagger ( documentation api)
2. Flyway ( db migration script)
3. Discovery Client (Netflix)
4. Actuator

Account service registers itself to Eureka Server (registry-service). We will be using the concept of Object inject to get objects in argument of controller methods.
ex -   @GetMapping("/api/version1/user/username")
       public User getUserDetails(User username){
         -- here we can inject the User object using resolvers. I will implement that in my code.
       }

I will also show the usage of custom annotation.