## Decision

> The decision was made to not use final classes.

<!--truncate-->

## Application not Library

A large part of the decision comes from the fact that BillaBear is a standalone application. This affects how people are meant to interact with the product and how they have access to the code. 

With an application, the interfaces to use it is via a web UI or a REST API. The code itself isn't supported but instead the interfaces such as UI or API. This means that if someone changes the code it isn't covered by any breaking change promises. 

With an application, the code isn't stored in a temporary or replaceable directory like `vendor` where the libraries are stored. Instead, the code is stored within the permanent directory. This means people can remove the final keyword without worrying that it will get replaced by `composer update`.

