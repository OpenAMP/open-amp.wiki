RPMsg API usage is illustrated using a simple echo application. The assumptions are as follows:
* The application software on the master processor uses remoteproc to load and execute an echo application (remote firmware) on the remote processor
* After the remote application is running, an rpmsg channel is established between the remote and master applications
* Any message sent by the master application to the remote application using rpmsg APIs is echoed back to the master application

This example should serve as a reference for most typical use cases – where the master software context would bring up the remote context, establish communication channel with it, and start the IPC to offload the computation to the remote context.

# RPMsg API Usage From the Master Software Context
After bringing up the remote context, the user application is free to use rpmsg APIs for IPC with remote context from that point onward.

Instructions for bringing up the remote context are present in “remoteproc API Usage” on page 20.

The following example showcases a sample RPMsg master application that sends messages to a remote, using the rpmsg_send API, then waits for an echo from the remote.

```
    #include "open_amp.h"
    
    /* Application provided callbacks */
    void rpmsg_channel_created( struct rpmsg_channel *rp_chnl );
    void rpmsg_channel_deleted( struct rpmsg_channel *rp_chnl );
    void rpmsg_rx_cb_t( struct rpmsg_channel *rp_chnl, void *data,
                        int len, void * priv, unsigned long src );
    
    /* Globals */
    struct rpmsg_channel *app_rp_chnl;
    char s_buff[256];
    char r_buff[256];
    
    int main( int argc , void *argv ) { 
        struct remote_proc *proc;
        int	idx ,i,ret;
    
        /* Initialize Remoteproc */
        ret = remoteproc_resource_init(&rsc_info, hproc,
				     rpmsg_channel_created,
				     rpmsg_channel_deleted, rpmsg_read_cb,
				     &proc, 1);
    
    
        if(!ret) {
            /* Block waiting for invocation of rpmsg channel created callback. */
    
            /* In RTOS environments control should block here
               on a blocking primitive, for example, semaphore, which would be
               released by the rpmsg channel created callback */
    
            /* In bare metal environments, control should block here
               by spinning on a flag to be released by the rpmsg channel
               created callback */
    
            /* This is pseudo-code */
            wait()
    
            /* Setup the buffer with a pattern */
            memset(s_buff, 0xA5, sizeof(s_buff));

            /* Send data to remote side. */
            rpmsg_send(app_rp_chnl, s_buff, sizeof(s_buff));
     
            /* Block waiting for invocation of rpmsg rx callback. */
            /* This is pseudo-code */
            wait();
    
            /* Verify the data received in r_buff */
           /* Send shutdown message to remote */
	   rpmsg_send(app_rp_chnl, &shutdown_msg, sizeof(int));
        }
       remoteproc_resource_deinit(proc); 
    }
    
    void rpmsg_channel_created(struct rpmsg_channel *rp_chnl) {
        app_rp_chnl = rp_chnl;
        /* Release the context blocked on rpmsg channel creation callback invocation */
    }
    
    void rpmsg_channel_deleted(struct rpmsg_channel *rp_chnl) {
        /* Clean up application resources used by rpmsg */
    }
    
    void rpmsg_rx_cb_t(struct rpmsg_channel *rp_chnl, void *data, int len,
                       void * priv, unsigned long src) {
        /* Copy received data to application buffer */
        memcpy(r_buff,data,len);
        /* Release the context blocked on rpmsg rx callback invocation */
    }
```

# RPMsg API Usage From Remote Software Context
After the remote image is up and running, the user application waits for the channel creation callback. The remote application is free to start communications with the master context from that point onward.

The code example below shows an echo remote application that uses the RPMsg APIs to echo data received from the master.

```
    #include "open_amp.h"

    /* Internal functions */
    static void rpmsg_channel_created(struct rpmsg_channel *rp_chnl);
    static void rpmsg_channel_deleted(struct rpmsg_channel *rp_chnl);
    static void rpmsg_rx_cb_t(struct rpmsg_channel *, void *, int, void *, unsigned long);

    /* Globals */
    static struct rpmsg_channel *app_rp_chnl;
    static struct remote_proc *proc = NULL;
    static struct rsc_table_info rsc_info;
    extern const struct remote_resource_table resources;
    
    /* Application entry point */
    int main()
    {
        int ret;
        rsc_info.rsc_tab = (struct resource_table *)&resources;
        rsc_info.size = sizeof(resources);
        /* Application specific initialization
        .
        .
        . */
    
        /* Initialize remoteproc on the remote side */
       remoteproc_resource_init(&rsc_info, hproc,
				     rpmsg_channel_created,
				     rpmsg_channel_deleted, rpmsg_read_cb,
				     &proc, 0);
    
        if (ret) {
            printf("Error during initialization\r\n");
        }
    
        /* Wait in infinite loop – echo functionality is provided by callback functions*/
    
        while(!app_rp_chnl) {
             sleep(100);
        }
        while(app_rp_chnl) {
             sleep(100);
        }
     
	remoteproc_resource_deinit(proc);
        return 0;
    }
    
    static void rpmsg_channel_created(struct rpmsg_channel *rp_chnl)
    {
        /* New channel created, save its handle for subsequent reference */
        app_rp_chnl = rp_chnl;
    }
    
    static void rpmsg_channel_deleted(struct rpmsg_channel *rp_chnl)
    {
        /* perform any clean up required */
    }
    
    static void rpmsg_rx_cb_t(struct rpmsg_channel *rp_chnl, void *data, int len, void * priv, unsigned long src)
    {
        /* Echo data back to master*/
        rpmsg_send(rp_chnl, data, len);
    }
```

# RPMsg Zero-Copy Send and Receive Usage
```
    #include "open_amp.h"
    
    /* Application provided callbacks */
    void rpmsg_channel_created( struct rpmsg_channel *rp_chnl );
    void rpmsg_channel_deleted( struct rpmsg_channel *rp_chnl );
    void rpmsg_rx_cb_t( struct rpmsg_channel *rp_chnl, void *data,
                        int len, void * priv, unsigned long src );
    
    /* Globals */
    struct rpmsg_channel *app_rp_chnl;
    
    int main( int argc , void *argv ) { 
        struct remote_proc *proc;
        int idx ,i,ret;
        void *s_buff;
        unsigned int s_size;

        /* Initialize Remoteproc */
        ret = remoteproc_resource_init(&rsc_info, hproc,
				     rpmsg_channel_created,
				     rpmsg_channel_deleted, rpmsg_read_cb,
				     &proc, 1);
    
    
        if(!ret) {
            /* Block waiting for invocation of rpmsg channel created callback. */
    
            /* In RTOS environments control should block here
               on a blocking primitive, for example, semaphore, which would be
               released by the rpmsg channel created callback */
    
            /* In bare metal environments, control should block here
               by spinning on a flag to be released by the rpmsg channel
               created callback */
    
            /* This is pseudo-code */
            wait();
    
            /* Get a buffer for the data to send */
            s_buff = rpmsg_get_tx_payload_buffer(app_rp_chnl, &s_size, 0);
			/* Setup the buffer with a pattern */
            memset(s_buff, 0xA5, sizeof(s_buff));

            /* Send data to remote side. */
            rpmsg_send_nocopy(app_rp_chnl, s_buff, s_size));
     
            /* Block waiting for invocation of rpmsg rx callback. */
            /* This is pseudo-code */
            wait();
    
            /* Verify the data received in r_buff */
           /* Send shutdown message to remote */
	   rpmsg_send(app_rp_chnl, &shutdown_msg, sizeof(int));
        }
       remoteproc_resource_deinit(proc); 
    }
    
    void rpmsg_channel_created(struct rpmsg_channel *rp_chnl) {
        app_rp_chnl = rp_chnl;
        /* Release the context blocked on rpmsg channel creation callback invocation */
    }
    
    void rpmsg_channel_deleted(struct rpmsg_channel *rp_chnl) {
        /* Clean up application resources used by rpmsg */
    }
    
    void rpmsg_rx_cb_t(struct rpmsg_channel *rp_chnl, void *data, int len,
                       void * priv, unsigned long src) {
		/* Hold the RX buffer */
		rpmsg_hold_rx_buffer(rp_chnl, data);
		
        /* Process the rx data - pseudo-code */
		process_data(rp_chnl, data);
		
		/* Release the data after processing */
		rpmsg_release_rx_buffer(rp_chnl, data);
    }
```

# RPMsg API Functions
The RPMSG framework provides following RPMsg APIs for messaging:
* rpmsg_send
* rpmsg_sendto
* rpmsg_send_offchannel
* rpmsg_trysend
* rpmsg_trysendto
* rpmsg_trysendoffchannel
* rpmsg_get_buffer_size
* rpmsg_create_ept
* rpmsg_destroy_ept
* rpmsg_chnl_cb_t
* rpmsg_rx_cb_t
* rpmsg_hold_rx_buffer
* rpmsg_release_rx_buffer
* rpmsg_get_tx_payload_buffer
* rpmsg_send_offchannel_nocopy
* rpmsg_sendto_nocopy
* rpmsg_send_nocopy
 
## rpmsg_send

### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends user provided data of specified size to the default endpoint associated with the RPMsg channel. If no TX buffers are available, the API will either block until one becomes available or a timeout of 15 seconds elapses. This function copies the data in its internal buffer so the caller can reclaim the buffer once this call has been returned.

### Usage

    static inline int rpmsg_send(struct rpmsg_channel *rpdev, void *data, int len);

### Arguments
* rpdev
  IN direction — The pointer to the RPMsg device
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.

## rpmsg_sendto
Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends user provided data of specified size to the RPMsg device endpoint with specfied destination address. In case there are no TX buffers available, the API will block until one becomes available, or a timeout of 15 seconds elapses. This function copies the data in its internal buffer so the caller can reclaim the buffer once this call has been returned.

### Usage

    static inline int rpmsg_sendto(struct rpmsg_channel *rpdev, void *data, int	len, unsigned long dst);

### Arguments
* rpdev
  IN direction — The pointer to the RPMsg device
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit
* dst
  IN direction — The destination address of the message

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.

## rpmsg_send_offchannel
### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends a message using explicit src/dst addresses. In case there are no TX buffers available, the API will block until one becomes available, or a timeout of 15 seconds elapses. This function copies the data in its internal buffer so the caller can reclaim the buffer once this call has been returned.

### Usage

    static inline int rpmsg_send_offchannel(struct rpmsg_channel *rpdev, unsigned long	src, unsigned long dst, void *data, int len);

### Arguments
* rpdev
  IN direction — The pointer to the RPMsg device
* src
  IN direction — The source address of the message
* dst
  IN direction — The destination address of the message
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.

## rpmsg_trysend
### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends user-provided data of specified size to the default endpoint associated with the RPMsg channel. The src and the dst address are that of the RPMsg channel itself. In case there are no TX buffers available, the API will immediately return with an error code. This function copies the data in its internal buffer so the caller can reclaim the buffer once this function has been returned.

### Usage

    static inline int rpmsg_trysend(struct rpmsg_channel *rpdev, void *data, int len);

### Arguments
* rpdev
  IN direction — The pointer to the RPMsg device
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.

## rpmsg_trysendto
### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends user-provided data of specified size to the RPMsg device endpoint with the specfied destination address. In case there are no TX buffers available, the API will immeditately return with an error code. This function copies the data in its internal buffer so the caller can reclaim the buffer once this call has been returned.

### Usage

    static inline int rpmsg_trysendto(struct rpmsg_channel *rpdev, void	*data, int len, unsigned long dst);

### Arguments
* rpdev
  IN direction — The pointer to the RPMsg channel
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit
* dst
  IN direction — The destination address of the message

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.
 
## rpmsg_trysendoffchannel
### Target Files:
* Prototype definition — lib/include/openamp/rpmsg.h
* Function definition — lib/rpmsg/rpmsg.c

This function sends messages to the default endpoint associated with the RPMsg channel. In case there are no TX buffers available, the API will immediately return with an error code. This function copies the data in its internal buffer so the caller can reclaim the buffer once this call has been returned.

### Usage
    int rpmsg_trysendoffchannel(struct rpmsg_channel *rp_chnl, unsigned long src, unsigned long	dst, char *data, int len);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel
* src
  IN direction — The source address of the message
* dst
  IN direction — The destination address of the message
* data
  IN direction — The pointer to the buffer containing data
* len
  IN direction — The size of the data, in bytes, to transmit

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
* RPMSG_ERR_NO_BUFF
  No buffer is present in the virtqueue.

## rpmsg_get_buffer_size
### Target Files:
* Prototype definition — lib/include/openamp/rpmsg.h
* Function definition — lib/rpmsg/rpmsg.c

This function returns the size of the buffer that is available for sending messages.

### Usage

    int rpmsg_get_buffer_size(struct rpmsg_channel *rp_chnl);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel

### Return Values
* RPMSG_SUCCESS
 The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was passed.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.

## rpmsg_create_ept
### Target Files:
* Prototype definition — lib/include/openamp/rpmsg.h
* Function definition — lib/rpmsg/rpmsg.c

This function creates a new endpoint for a given RPMsg channel and returns it to the caller.

### Usage

    struct rpmsg_endpoint *rpmsg_create_ept(struct rpmsg_channel *rp_chnl, rpmsg_rx_cb_t cb, void *priv, unsigned long addr);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel.
* cb
  IN direction — The rx callback function for the endpoint.
* priv
  IN direction — Any private data; provided as a parameter in the callback.
* addr
  IN direction — The local (src) address of the endpoint. If RPMSG_ADDR_ANY is passed as an address, the RPMsg driver chooses the address itself.

### Return Values
* RPMSG_NULL
  This value returns only if an error occurs; otherwise, a valid pointer returns.

## rpmsg_destroy_ept
### Target Files:
* Prototype definition — lib/include/openamp/rpmsg.h
* Function definition — lib/rpmsg/rpmsg.c

This function deletes the RPMsg endpoint and reclaims resources.

### Usage

    void rpmsg_destroy_ept(struct rpmsg_endpoint *rp_ept);

### Arguments
* rp_ept
  IN direction — The pointer to the RPMsg endpoint to deinitialize

### Return Values
None.

## rpmsg_chnl_cb_t
#### Target Files:
* Function definition — lib/include/openamp/rpmsg_core.h

This is a typdef for channel creation/deletion callback that an application registers with the rpmsg driver during calls to remoteproc_init and remoteproc_resource_init functions.

An example channel creation callback function declaration is provided under Usage.

### Usage

    void rpmsg_chnl_cb_t(struct rpmsg_channel *rp_chnl);

### Arguments
* rp_chnl
  IN direction — The pointer to the created RPMsg channel

## rpmsg_rx_cb_t
#### Target Files:
* Function definition — lib/include/openamp/rpmsg_core.h

This is a typedef for the data rx completion callback function that an application must provide during calls to remoteproc_init and rpmsg_create_ept functions. This callback is invoked  by the RPMsg driver when data is received. The application must copy the data to the local buffer before returning this callback fucnction.

An example rx callback function declaration is provided under Usage.

### Usage

    void rpmsg_rx_complete (struct rpmsg_channel *rp_chnl, void	*data, int len, void *priv, unsigned long src);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is received.
* data
  IN direction — The buffer containing received data.
* len
  IN direction — The size of data received, in bytes
* priv
  IN direction — Any private data provided during endpoint creation
* src
  IN direction — The address of the endpoint from which data is received

## rpmsg_hold_rx_buffer
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

Calling this function prevents the RPMsg receive buffer from being released
back to the pool of shmem buffers. This API can only be called at rx callback
context (rpmsg_rx_cb_t). With this API, the application doesn't need to copy
the message in rx callback. Instead, the rx buffer base address is saved in
application context and further processed in application process. After the
message is processed, the application can release the rx buffer for future
reuse in vring by calling the rpmsg_release_rx_buffer() function.

### Usage

    void rpmsg_hold_rx_buffer(struct rpmsg_channel *rp_chnl, void *rxbuf);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is received.
* rxbuf
  IN direction — The buffer containing received data.

## rpmsg_release_rx_buffer
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

Releases the rx buffer for future reuse in vring. This API can be called at
process context when the message in rx buffer is processed.

### Usage

    void rpmsg_release_rx_buffer(struct rpmsg_channel *rp_chnl, void *rxbuf);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is received.
* rxbuf
  IN direction — The buffer containing received data.

## rpmsg_get_tx_payload_buffer
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This API can only be called at process context to get the tx buffer in vring.
By this way, the application can directly put its message into the vring tx
buffer without copy from an application buffer. It is the application
responsibility to correctly fill the allocated tx buffer by data and passing
correct parameters to the rpmsg_send_nocopy() or rpmsg_sendto_nocopy() function
to perform data no-copy-send mechanism.

### Usage

    void *rpmsg_get_tx_payload_buffer(struct rpmsg_channel *rp_chnl, uint32_t *size, int wait);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is going to be sent.
* size
  Out direction — Size of the buffer to be sent.
* wait
  IN direction - Whether to wait if there is no buffer found for the first time.

### Return Values
buffer for data to send

## rpmsg_send_offchannel_nocopy
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends txbuf of length len to the remote dst address, and uses
src as the source address. The message will be sent to the remote processor 
which the RPMsg channel belongs to.
The application has to take the responsibility for:
1. tx buffer allocation (rpmsg_get_tx_payload_buffer() )
2. filling the data to be sent into the pre-allocated tx buffer
3. not exceeding the buffer size when filling the data
4. data cache coherency

After the rpmsg_send_offchannel_nocopy() function is issued the tx buffer is
no more owned by the sending task and must not be touched anymore unless the
rpmsg_send_offchannel_nocopy() function fails and returns an error. In that
case the application should try to re-issue the rpmsg_send_offchannel_nocopy()
again and if it is still not possible to send the message and the application
wants to give it up from whatever reasons the rpmsg_release_rx_buffer function
could be called, passing the pointer to the tx buffer to be released as a parameter.

### Usage
    int rpmsg_send_offchannel_nocopy(struct rpmsg_channel *rp_chnl, uint32_t src,
				 uint32_t dst, void *txbuf, int len);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is going to be sent.
* src
  IN direction — The source address of the message
* dst
  IN direction — The destination address of the message
* txbuf
  IN direction - buffer to be sent
* len
  Out direction — Size of the buffer to be sent.

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.

## rpmsg_sendto_nocopy
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends txbuf of length len to the remote dst address. 
The message will be sent to the remote processor which the RPMsg channel
belongs to. The application has to take the responsibility for:
1. tx buffer allocation (rpmsg_get_tx_payload_buffer() )
2. filling the data to be sent into the pre-allocated tx buffer
3. not exceeding the buffer size when filling the data
4. data cache coherency

After the rpmsg_sendto_nocopy() function is issued the tx buffer is no more owned
by the sending task and must not be touched anymore unless the rpmsg_sendto_nocopy()
function fails and returns an error. In that case the application should try to
re-issue the rpmsg_sendto_nocopy() again and if it is still not possible to send
the message and the application wants to give it up from whatever reasons the
rpmsg_release_rx_buffer function could be called, passing the pointer to the tx buffer
to be released as a parameter.

### Usage
    int rpmsg_sendto_nocopy(struct rpmsg_channel *rp_chnl, void *txbuf, int len, uint32_t dst);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is going to be sent.
* dst
  IN direction — The destination address of the message
* txbuf
  IN direction - buffer to be sent
* len
  Out direction — Size of the buffer to be sent.

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.

## rpmsg_send_nocopy
#### Target Files:
* Function definition — lib/include/openamp/rpmsg.h

This function sends txbuf of length len to the remote dst address. 
The message will be sent to the remote processor which the RPMsg channel
belongs to. The application has to take the responsibility for:
1. tx buffer allocation (rpmsg_get_tx_payload_buffer() )
2. filling the data to be sent into the pre-allocated tx buffer
3. not exceeding the buffer size when filling the data
4. data cache coherency

After the rpmsg_send_nocopy() function is issued the tx buffer is no more owned
by the sending task and must not be touched anymore unless the rpmsg_send_nocopy()
function fails and returns an error. In that case the application should try to
re-issue the rpmsg_send_nocopy() again and if it is still not possible to send
the message and the application wants to give it up from whatever reasons the
rpmsg_release_rx_buffer function could be called, passing the pointer to the tx
buffer to be released as a parameter.

### Usage
    int rpmsg_send_nocopy(struct rpmsg_channel *rp_chnl, void *txbuf, int len);

### Arguments
* rp_chnl
  IN direction — The pointer to the RPMsg channel on which data is going to be sent.
* txbuf
  IN direction - buffer to be sent
* len
  Out direction — Size of the buffer to be sent.

### Return Values
* RPMSG_SUCCESS
  The operation completed successfully.
* RPMSG_ERR_PARAM
  An invalid parameter was received.
* RPMSG_ERR_DEV_STATE
  The remote device is in an invalid state. The device is not in a ready state yet.
* RPMSG_ERR_NO_MEM
  An out-of-memory error was received.
