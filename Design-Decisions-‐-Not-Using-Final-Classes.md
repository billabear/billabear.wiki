In Parthenon, which BillaBear extends, there was a decision to use final classes - [explained here](https://github.com/getparthenon/parthenon/wiki/Design-Decisions:-Final-classes). This decision was not carried over to BillaBear. Here I'll explain why final classes aren't used as they are used in Parthenon.

## Application not Library

A large part of the decision comes from the fact that BillaBear is a standalone application. This affects how people are meant to interact with the product and how they have access to the code. I'll break down each area directly.

### Backwards Compatibility Promises

Parthenon is fundamentally a library and is used as such. This means that the user interface for Parthenon is generally the code. Using finals makes sense as it says this is what Parthenon provides. All code provided is covered by the backward compatibility promise. How you use that code should be done with the safety of knowing it'll keep working that way in the future. By using finals it ensures that the implementation provided by Parthenon is clearly defined as the final product supported by Parthenon. 

BillaBear is a standalone billing application that provides a UI for administration and an API for integration. When interfacing with BillaBear you aren't using the code. When it comes to backward compatibility the internal code isn't covered by any promises. Any changes made there are done clearly at your own risk.

### Delivery

Parthenon being a library means it's managed and controlled by composer. It's held in the vendor directory and it's known that any changes you make in the vendor repository are generally temporary as a `composer update`. It makes it more work to just remove a final keyword than if it's in your normal code and it's more obvious that you're doing something not supported because to keep your changes you need to do something out of the ordinary.

BillaBear is installed by getting the entire code. If you're going to customise it, all the code is held in places that won't be replaced unless they specifically decide to replace everything. If you're making changes to it you're stepping outside the norm of how you use standalone applications. Adding finals doesn't really change anything since people are more likely to edit the original file instead of extending to to modify things.