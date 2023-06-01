#Protocol
The protocol for content creation in rMake have the following data structure:

1. Portfolio
2. Project
3. Document
4. Element


## Portfolio 
Is the higher class that groups all my projects

### Properties: (Minimal)

`int Id`

`string Guid`

`string Name`

`DateTime Creation Date`

`string rIdSignature`

`DateTime SignatureDate`

`List<Author>Authors`

_We can add more properties to improve the experience._

### Methods:
Create()Rename()Delete()Archive()Sign()


##Project
This class represents a context that group the main ideas we want to develop.

### Properties (Minimal

