### Azure Function - Add Customer Address (**mos-customer-address-az-function**)

The mos-customer-address-az-function is a service bus triggered Azure function.  

The function picks up user messages from the service bus queue **sbq-registered-user-customer-address**, that were put on by the register function and creates the customer address records.

The function saves the customers address details to the customer address db/table.

&nbsp;  
  
![Add Customer Address Function](https://github.com/user-attachments/assets/3fb30256-bdbc-4992-90c2-daaf6fcb701e) 

The Add Customer Address function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.
  
### Code

The code for **mos-customer-address-az-function** can be found at [code](https://github.com/HammerheadShark666/mos-customer-address-az-function)


