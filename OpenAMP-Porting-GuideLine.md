The OpenAMP Framework provides abstractions that allow for porting of the OpenAMP Framework to various software environments (operating systems and bare metal environments) and machines (processors/platforms). The source code for porting components reside in the `lib/system/` directory for system specific porting and in `lib/remoteproc/drivers/` directory for platform specific remoteproc implementation.

| Directory for Porting | Porting Description |
|---| ---|
| lib/system/<OS>/machine/<MACH>| system and machine specific implementation |

