# Virtio Overview
The virtio transport abstraction was originally developed for para-virtualization of Linux-based guests for lguest and KVM hypervisors. It serves as a standardized interface that lguest, KVM, and Mentor Embedded Hypervisors provide for IO virtualization of system resources for the guest operating systems like Linux and Nucleus RTOS. The Linux rpmsg bus driver leverages the virtio implementation in the Linux kernel to enable IPC for Linux in master and remote configurations.

# RPMsg Framework Virtio Implementation
The RPMsg framework’s virtio implementation is adopted from the FreeBSD kernel with the addition of a couple of APIs. The rpmsg component uses virtio-provided interfaces to transmit and receive data with its counterpart.
 
As a transport abstraction, virtio provides two key interfaces to upper level users:

![Virtio Concept](http://openamp.github.io/images/virtio_concept.jpg)

* It provides a “virtio device” abstraction that allows a user driver to instantiate its own instance of a virtio device. It also allows for negotiation of the features and functionality supported by this user device (such as the rpmsg driver) by providing implementations of functions in virtio device config operations.

* It provides a “virtqueue” API that allows user drivers to transmit and receive data with the communicating counterpart using the virtqueue vring infrastructure.

The virtio implementation in the RPMsg framework (and in Linux) consists of the following:
* A buffer management component called “VRING,” which is a ring data structure to manage buffer descriptors located in shared memory:

  ![Virtqueue and Vring](http://openamp.github.io/images/virtqueue_and_vring.jpg)

* A notification mechanism to notify the communicating counterpart the availability of data to processed in the associated VRING.

Inter-Processor Interrupts (IPIs) are normally used for notifications. The virtqueue is a user abstraction that includes the VRING data structure with some supplemental fields, and APIs to allow user drivers to transmit and receive shared memory buffers. Each rpmsg channel contains two virtqueues associated with it: a tx virtqueue for master to uni-directionally transmit data to remote, and a rx virtqueue for remote to uni-directionally transmit data to master.

During the initialization of rpmsg, the following tasks are performed:
* The master context creates both the TX and RX virtqueues, and initializes the corresponding VRINGs with buffers from shared memory.

* A dedicated shared memory manager component within the RPMsg framework on the master side provides fixed-size buffers from a predefined shared memory space.

* The master transmits data to the remote by obtaining buffers referenced by descriptors in the TX virtqueue

* The master populates the virtque buffers with data, and notifies the corresponding remote using notification mechanisms defined in VirtIO.

 
