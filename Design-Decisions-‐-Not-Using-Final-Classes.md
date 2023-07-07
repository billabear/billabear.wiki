In Parthenon, which BillaBear extends, there was a decision to use final classes - [explained here](https://github.com/getparthenon/parthenon/wiki/Design-Decisions:-Final-classes). This decision was not carried over to BillaBear. Here I'll explain why final classes aren't used as they are used in Parthenon.

## Application not Library

Parthenon is fundamentally a library and is used as such. This means that the user interface for Parthenon is generally the code. Using finals makes sense as it says this is what Parthenon provides. If you want to do 

BillaBear is a standalone billing application that provides a UI for administration and an API for integration. When interfacing with BillaBear you aren't using the code.