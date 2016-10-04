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
| lib/common/hil.c| This is generic code that will not require porting. Implements the HIL APIs that enable higher layers to access the HIL data structures. |

The user application will need to pass platform information to HIL component before it can use the OpenAMP RPMsg/Remoteproc APIs. We demontrate how to pass platform information in the `apps/machine/<MACH>/platform_info.c`

## Machine Porting Overview
 
Machine porting consists of three general steps. The steps for platform porting are as follows:

* Implement mechanics for obtaining machine specific info. This includes the CPU ID (E.g. the CPU ID of the remote in its cluster) and its associated configuration, shared memory regions, IPI, virtio device information, rpmsg channel information, and so forth.

* Implement platform specific code for enabling and triggering IPIs for rpmsg, defined by `hil_platform_ops` (`lib/include/openamp/hil.h`).

* Implement platform specific code for booting and shutting down remote contexts for the remoteproc, defined by `hil_platform_ops`.
 
## Machine Specific APIs Overview

Platform information (CPU ID, shared memory, interrupts, and channels information) is obtained during the call to the hil_create_proc API, which invokes platform porting APIs.

The following platform porting APIs are invoked by the hil_create_proc API:
* platform_get_processor_info
* platform_get_processor_for_fw

## Machine Specific APIs

The Machine Specific APIs are invoked on a per-processor basis to obtain platform-specific information. Ensure you provide implementation of these APIs for each new platform/configuration.

### platform_get_processor_info

This function accepts a pointer to hil_proc structure and CPU ID as parameters. The successful return from this function should populate all fields of the proc_shm, proc_intr, and proc_chnl control blocks and CPU ID fields of the “hil_proc” data structure. The proc_chnl structure elements are required to be populated only when the OpenAMP Framework is used with remote software contexts. Moreover, for remote contexts, this function is called with the HIL_RSVD_CPU_ID parameter to indicate that the platform information is requested for the master.

Consider an example of platform information provided by bare metal applications. The application defines a hil_proc structure(example_node) and populates only the platform- specific fields leaving rest of fields empty. The platform_get_processor_info function copies the contents of this structure to hil_proc structure passed as a parameter. These nodes must be defined for each core present in the system.

For example, if there is a system with three cores, then for the master context, two such nodes would be defined corresponding to each remote. In the case of the remote, only one node is required (for the master, since each remote can have one master only).

    struct hil_proc example_node =
        /* CPU node for remote context */
        {
            /* CPU ID of master */ MASTER_CPU_ID,
            /* Shared memory info - Last field is not used currently */
            {
                SHM_ADDR, SHM_SIZE, 0x00
            },
            /* VirtIO device info */
            {
                /* Leave these three fields empty as these are obtained from rsc
                 * table.
                 */
                0, 0, 0,
                /* Vring info */
                {
                    {
                        /* Provide only vring interrupts info here. Other fields are
                         * obtained from the resource table so leave them empty. */
                        NULL, NULL, 0, 0,
                        {
                            VRING0_IPI_VECT,IPI_PRIORITY,IPI_POLARITY,NULL
                        }
                    },
                    {
                        NULL, NULL, 0, 0,
                        {
                            VRING1_IPI_VECT, IPI_PRIORITY,IPI_POLARITY,NULL
                        }
                    }
                }
            },
            /* Number of RPMSG channels */
            1,
            /* RPMSG channel info */
            {
                {"rpmsg-openamp-demo-channel"}
            },
            /* HIL platform ops table. */ NULL,
            /* Next three fields are for future use only */
            0,
            0,
            NULL
        };

    int platform_get_processor_info(struct hil_proc *proc , int cpu_id)
    {
        int idx;
        for (idx = 0; idx < sizeof(proc_table)/sizeof(struct hil_proc); idx++) {
            if ((cpu_id == HIL_RSVD_CPU_ID) || (proc_table[idx].cpu_id ==
               cpu_id) ) {
               env_memcpy(proc,&proc_table[idx], sizeof(struct hil_proc));
               return 0;
            }
        }
        return -1;
    }

## System Environment Porting
The env directory contains the file `lib/include/openamp/env.h`, which declares all the environment-specific APIs required by the OpenAMP Framework. The OpenAMP Framework reference implementation for Zynq and Zynq UltraScale+ MPSoC contains environmental API implementations/abstractions for simple bare metal execution environments. This reference implementation for Zynq family should serve as a good starting point for enabling other new environments.

The following table presents the key environment APIs and a brief description their expected functionality/implementation.

| Env API | Expected functionality |
| --- | --- |
| env_init, env_deinit |Implements the OpenAMP Framework required, environment-specific initialization and deinitialization (for example, in the reference implementation). For bare metal environments: These APIs are stubs that do nothing. |
| env_allocate_memory, env_deallocate_memory | Implements environment-specific dynamic memory allocation and deallocation primitives. |
 

env_memset, env_memcpy, env_strlen, env_strcpy, env_strcmp, env_strncpy, env_strncmp, env_print
 

Implements env-layer mapping for the toolset and provides C library primitives used by the OpenAMP Framework. You can provide your own implementation of these APIs to enable the OpenAMP Framework to be used in embedded environments that do not have toolset- provided C libraries available.
 

env_map_vatopa, env_map_patova	Implements environment-provided primitives to convert physical address to virtual address and the other way around as well.

env_mb, env_rmb, env_wmb	Implements memory barriers using environment-provided primitives.
 

env_create_mutex, env_lock_mutex, env_unlock_mutex, env_delete_mutex
 

Implements protection mechanisms depending on the software environment. In the case of RTOS, this API can use
RTOS provided mutex or binary semaphore primitives to provide env-layer abstractions for protecting access to shared resources.

In the case of bare metal environments where threading capability is typically not present, this API can disable interrupts globally to protect access to shared resources.
 

Table 6-4. Environment Porting APIs (cont.)
 

env_create_sync_lock, env_acquire_sync_lock, env_release_sync_lock, env_delete_sync_lock
 

Implements synchronization mechanisms depending on the software environment. In the case of RTOS, this API can use RTOS-provided blocking primitives like semaphores to enable synchronization.
 

In the case of bare metal, this API can use atomic spinlocks to enable synchronization.

env_disable_interrupts, env_restore_interrupts	Implements global interrupt enablement and disablement abstractions using
environment-provided primitives.

env_sleep_msec	Implements timed sleep abstraction using environment-provided primitives.
 

env_enable_interrupt, env_disable_interrupt, env_register_isr
 

Implements environmental abstraction to control processor interrupts on a per interrupt basis using environment-provided primitives.
 

env_map_memory	Implements environment abstraction to create a MMU tlb entry for a user-specified memory region using environment- provided primitives.
 
