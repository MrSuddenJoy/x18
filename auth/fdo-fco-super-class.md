# FDO/FCO super class()

{% hint style="info" %}
This is **superclass** meaning it contains other, feature-related, classess
{% endhint %}

## Goals:

This super class ims to:

* provide compatibility with `FIDO` class login devices,
* provide ability to manipulate `FIDO` config (sub)class properties
* provide 2-way proxy for various `KEM`'s
* provide interoperability with other OSes.

## Code location

### Main file

Class code is located in `/classess/auth/fide/superclass.class.js`

### Helpers (like interfaces, VCA's)

{% hint style="success" %}
This will be covered in-depth in separate section (once completed, link to it will be posted here)
{% endhint %}

This super-class uses other files that are listed below:

| File name                       | Description                                                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| fdosupport64-gen2-stdProt.class | Provides basic support capability for major FDO generation 2 protocols                                           |
| fdoInteractiveCallHandler.class | Provides various call hanling capabilities like sending/receiving signals, (de)hashing transports, EiT, EAR, etc |
| fdoHWConfigEntity.class         | Provides methods that configure FDO hardware-wise                                                                |

