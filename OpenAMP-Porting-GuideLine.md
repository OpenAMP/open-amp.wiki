The OpenAMP Framework provides abstractions that allow for porting of the OpenAMP Framework to various software environments (operating systems and bare metal environments) and machines (processors/platforms). The source code for porting components reside in the `lib/system/` directory for system specific porting and in `lib/remoteproc/drivers/` directory for platform specific remoteproc implementation.

| Directory for Porting | Porting Description |
|---| ---|
| lib/system/<OS>| System specific software environment implementation |
| lib/system/<OS>/machine/<MACH>| system and machine specific software environment implementation |
| lib/remoteproc/drivers/ | machine specific remoteproc driver |

The high level components, such as RPMSG and Remoteproc, use abstractions provided by the HIL component present in the lib/common/hil directory to access the platform and configuration porting pieces. The environment abstractions are directly used by the high level components.

| HIL Implementation File | Description |
|---| ---|
| lib/include/openamp/hil.h | This is generic code that will not require porting. Exposes public interface of HIL to higher level software modules (rpmsg, remoteproc). It also defines interface for platform and config porting components. |
| lib/common/hil.c| This is generic code that will not require porting.
Implements the HIL APIs that enable higher layers to access the HIL data structures. |


