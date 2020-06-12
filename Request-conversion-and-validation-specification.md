# Request conversion and validation specification

This page is to specify a new feature of ActiveWeb  that will be responsible for: 

* Automatic conversion of request values into Java objects. 
* Validations of submitted  values  
* Automatic responses  with validation errors. 

The original proposal and collaboration are in this issue: https://github.com/javalite/javalite/issues/1021



The idea is to match request parameters or JSON document first level values to a simple  Java class  before passing processing of a request to a controller.  
 
## Request types

The new feature will include automatic processing of two types  of requests: 

* Standard HTML form with a method POST 
* JSON document in a format `{}` with  content/type = 'application/json'. 


## Proposed solution

A developer would define a new class: 

```java
class User extends Validation{
   String firstName, lastName;
} 
```

and a new style controller action method: 

```java
public void save(User user){..}
```

Just because the action method requires an argument, the framework will perform a conversion of the request values  into the bean properties. 

## Property name rules 


* `form.first_name ->  User.firstName`
* `form.firstName ->  User.firstName`
* `form.FirstName ->  User.firstName`

In other words, the request name format should be brought to CamelCase, as is typical in Java. If there is a name mismatch the bean property will stay unchanged.


## Validation

After the bean is set with values from the request, its validation will trigger. There are two validations: 

* Conversion validation 
* Defined validation


### Conversion validation

A conversion validation happens  when  request parameters are converted to a Java bean. The String values of the  request have to be converted to Java types. For instance: 

* request.name ->  bean.name(String)
* request.active -> bean.active(boolean)
* request.years_on_job -> bean.yearsOnJob (int) 
* etc. 

In some cases, the conversion will be impossible, and the validation error message will need to be recorded. 

### Defined validations 

Defined validations are the ones provided by the developer. Example: 

```java
class User extends Validation{
   String firstName, lastName; 
   static {
        validatePresenceOf("first_name", "content");
        validatePresenceOf("last_name").message("Last name must be provided");
    }
}
```

> Note that the names of parameters should match those from the request (form or JSON). 

## Validation messages. 

The request bean will inherit from a class `Validation` (to be defined), so it will inherit a method `errors()`, which will return a map with error messages: 

```java
@POST
public void index(User user){
    if( ! user.errors().empty() ){
      respond(user.errors().toJSON()).contentType("application/json").responseCode(400);
    }else{
      // happy path
      // use the User object, or have access to params() methods  if you wish, or read and stream input if you like 
    }
} 
```

## Validation modes

The validation process that will happen during the call will have two modes: 

* Pass-through - when the bean will validate and the request will be passed to a controller as in the example above
* Auto-reply 


