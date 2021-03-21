The solution structure are focused in a domain where the domain contains the business logic with the anemic models. <br/>
Are composed by the following projects: <br/>

![image](https://user-images.githubusercontent.com/47445426/111914694-4ea15480-8a73-11eb-92af-ca0520c7a701.png)

**CalculatorService.Configurations:**<br/>
Contains all the configurations files (json) and the classes needed it for mapping the configuration.

**CalculatorService.Console:**<br/>
A simple client that is doing requests to the server. Does not use classes just static functions.

**CalculatorService.CrossCutting:**<br/>
Components and services that belong to the infrastructure.<br/>

**CalculatorService.Domain:**<br/>
Components, services and models of the domain. That contains:<br/>
- Models: Animic models.<br/>
- Operations: Calculation necessary for each operation. The operations are separated by classes.<br/>
Service for tracking and the repository.<br/>

**CalculatorService.SqlDataAccess:**<br/>
Definition of the db context and their configuration (mapping to the db separated by files)<br/>

**CalculatorService.WebAPI:**<br/>
Contains:
- Setup and configuration of the host used for MVC .net core.<br/>
- Controllers: Definition of the method of the service.<br/>
- DTOs: Used for the request and response.<br/>
- Mapping: Configurations of AutoMapper.<br/>
- Middleware: Pipeline to handle requests. There is a class for manage exceptions basically belongs in controllers.<br/>
- Validation: Rules configure with FluentValidation<br/>

**CalculatorService.WebAPI.Tests.Integration:**<br/>
Testing all the components together (focused in a feature).<br/>

**CalculatorService.WebAPI.Tests.Unit:**<br/>
Individual test for each component.<br/>
