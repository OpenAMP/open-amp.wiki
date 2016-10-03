RPMsg API usage is illustrated using a simple echo application. The assumptions are as follows:
* The application software on the master processor uses remoteproc to load and execute an echo application (remote firmware) on the remote processor
* After the remote application is running, an rpmsg channel is established between the remote and master applications
* Any message sent by the master application to the remote application using rpmsg APIs is echoed back to the master application

This example should serve as a reference for most typical use cases – where the master software context would bring up the remote context, establish communication channel with it, and start the IPC to offload the computation to the remote context.

# RPMsg API Usage From the Master Software Context
After bringing up the remote context, the user application is free to use rpmsg APIs for IPC with remote context from that point onward.

Instructions for bringing up the remote context are present in “remoteproc API Usage” on page 20.

The following example showcases a sample master application that sends messages to a remote, using the rpmsg_send API, then waits for an echo from the remote.
`
    #include "open_amp.h"
    
    /* Application provided callbacks */
    void rpmsg_channel_created( struct rpmsg_channel *rp_chnl );
    void rpmsg_channel_deleted( struct rpmsg_channel *rp_chnl );
    void rpmsg_rx_cb_t( struct rpmsg_channel *rp_chnl,
    void *data,
    int len,
    void * priv,
    unsigned long src );
    
    /* Globals */
    struct rpmsg_channel *app_rp_chnl;
    char remote_fw_name []= "remote_firmware";
    char s_buff[256];
    char r_buff[256];
    
    int main( int argc , void *argv ) {
    
    struct remote_proc *proc;
    int	idx ,i,ret;
    
    /* Initialize Remoteproc */
    ret = remoteproc_init((void *) remote_fw_name,
    rpmsg_channel_created,
    rpmsg_channel_deleted,
    rpmsg_rx_cb_t, &proc);
    
    /* Boot remote firmware */
    if(!ret && (proc))
    ret = remoteproc_boot(proc);
    
    if(!ret)
    {
    /* Block waiting for invocation of rpmsg channel created callback.
    */
    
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
    }
    
    /* Shut down the remote processor and de-initialize the system */
    remoteproc_shutdown(proc);
    remoteproc_deinit(proc);
    }
    
    void rpmsg_channel_created(struct rpmsg_channel *rp_chnl) {
    
    app_rp_chnl = rp_chnl;
    
    /* Release the context blocked on rpmsg channel creation callback invocation */
    }
    
    void rpmsg_channel_deleted(struct rpmsg_channel *rp_chnl) {
    
    /* Clean up application resources used by rpmsg */
    }
    
    void rpmsg_rx_cb_t(struct rpmsg_channel *rp_chnl, void *data, int len,
    void * priv,
    unsigned long src) {
    
    /* Copy received data to application buffer */
    memcpy(r_buff,data,len);
    
    /* Release the context blocked on rpmsg rx callback invocation */
    }
`