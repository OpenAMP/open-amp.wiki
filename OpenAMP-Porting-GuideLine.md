The OpenAMP Framework uses libmetal to provide abstractions that allow for
porting of the OpenAMP Framework to various software environments (operating
systems and bare metal environments) and machines (processors/platforms).
To port OpenAMP for your platform, you will need to add your system environment
support to libmetal, and add your platform specific remoteproc driver in
OpenAMP `lib/remoteproc/drivers/` directory.

## Add System/Machine Support in Libmetal
User will need to add system/machine support to `lib/system/<SYS>/`
directory in libmetal repository. OpenAMP requires the following libmetal
primitives:
* `alloc`, for memory allocation and memory free
* `cache`, for flushing cache and invalidating cache
* `io`, for memory mapping. OpenAMP required memory mapping in order to access
   vrings and carved out memory.
* `irq`, for IRQ handler registration, IRQ disable/enable and global IRQ
  handling.
* `mutex`
* `shmem`. For RTOS, you can use the implementation from `lib/system/generic/`.
* `sleep`, at the moment, OpenAMP only requires microseconds sleep as when
  OpenAMP fails to get a buffer to send messages, it will call this function
  to sleep and then try again.
* `time`, for timestamp
* `init`, for libmetal initialization.

Please refer to `lib/system/generic/` when adding RTOS support to libmetal.

libmetal uses C11/C++11 stdatomics interface for atomic operations, if you use
a different compiler to GNU gcc, you may need to implement the atomic operations
defined in `lib/compiler/gcc/atomic.h`.

## Platform Specific Remoteproc Driver
OpenAMP has a HIL(Hardware Interface Layer) to abstract the remote processor.
Here are where the HIL implemented:

| HIL Implementation File | Description |
|--- | --- |
| lib/include/openamp/hil.h | This is generic code that will not require porting. Exposes public interface of HIL to higher level software modules (rpmsg, remoteproc). It also defines interface for platform and config porting components. |
| lib/common/hil.c | This is generic code that will not require porting. Implements the HIL APIs that enable higher layers to access the HIL data structures. |

A HIL remote processor driver is required to be implemented in
`lib/remoteproc/drivers/` directory.
The remote processor driver provides implementation to HIL operations
defined in `lib/include/openamp/hil.h` file.
* `enable_interrupt()`, to register and enable IPI interrupt for a vring. It
  is required if the system uses inter processor interrupt.
* `notify()`, vring notification.
* `poll()`, you can use this function to allow user to poll if there is an
  update in the vring.
* `initialize()`, remote processor driver initialization.
* `release()`, release remote processor driver.
* `boot_cpu()`, this is to boot the remote processor.
* `shutdown_cpu()`, this is to shutdown the remote processor.

## User to Provide HIL Configuration

The user application will need to pass platform information to HIL component
before it can use the OpenAMP RPMsg/Remoteproc APIs. We demonstrate how to pass
platform information in the `apps/machine/<MACH>/platform_info.c`.

Before the user can use any Remoteproc/RPMsg APIs, the user will need to:
* use `hil_create_proc()` to create a HIL proc component, this API will bind
  the specified HIL proc driver to the HIL proc component.
* use `hil_set_ipi()` to set IPI information.
* use `hil_set_rpmsg_channel()` to set the RPMsg channel ID.
* use `hil_set_vring()` to set the vring device and metal I/O region, it is
  only required if using the OpenAMP in Linux userspace.
* use `hil_set_shm()` to set shared memory information. It is always required
  if using the OpenAMP in Linux userspace. It is only required if the RTOS or
  baremetal OpenAMP application runs as RPMsg master.

## User to Provide Resource Table

User needs to specify the following information in the resource table:
* number of vrings, OpenAMP only supports two vrings for now.
* address range of vrings
* vring size
* virtio device features, e.g. RPMSG name service bit ('0')
* memory for the firmware, if remoteproc master will load the remote firmware and boot it.

Here are the exmaples:
* apps/machine/zynqmp/rsc_table.c
* apps/machine/zynqmp_r5/rsc_table.c
* apps/machine/zynq7/rsc_table.c
