### Azure Function - Add Customer Address (**mos-registered-user-add-customer-address-func**)

The **mos-registered-user-add-customer-address-func** is a service bus triggered Azure function.  

The function picks up user messages from the service bus (**sbns-microservices-order-system**) queue (**sbq-registered-user-customer-address**), that were put on by the register function and creates the customer address records.

The function saves the customers address details to the customer address database/table.

&nbsp;   

![Add Customer Address Function](https://github.com/user-attachments/assets/4979579b-2118-43a2-b29f-d067371d6ea2) 

The Add Customer Address function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.
  
### Code

The code for **mos-registered-user-add-customer-address-func** can be found at [code](https://github.com/HammerheadShark666/mos-registered-user-add-customer-address-func)


