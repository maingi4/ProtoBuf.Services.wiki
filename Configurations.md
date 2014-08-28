For basic configurations and a guide on how to set it up look [here](https://github.com/maingi4/ProtoBuf.Wcf/wiki/Setting-It-Up).

## Binding Configurations

You can configure the binding just like any other binding, the protoBuf binding currently supports http transport only and inherits most of its configurations as well. An example of binding configuration is given below:

>  &lt;protoBufBinding&gt;<br/>
        &lt;binding name="test" closeTimeout="00:10:00" openTimeout="00:10:00" <br/>
                 sendTimeout="00:10:00" maxBufferSize="655360" maxBufferPoolSize="5242880" <br/>
                 maxReceivedMessageSize="655360" compressionType="None"&gt;<br/>
          &lt;operationBehaviours&gt;<br/>
            &lt;add operationName="GetDataUsingBigDataContract" compressionType="Lz4"/&gt;<br/>
          &lt;/operationBehaviours&gt;<br/>
        &lt;/binding&gt;<br/>
      &lt;/protoBufBinding&gt;<br/>

Most of these settings are the same as what you would find in a basicHttpBinding configuration so I'm not gonna explain them in detail, however I am gonna focus on things that you don't find there.

### compressionType

**Available options:** None, Zip, Deflate, Lz4<br/>
**Default:** None<br/>

Compression can be set up in the entire binding and can also be overridden in a operation to operation basis (see example above).<br/>

One important thing to note is that you can choose to set up a different algorithm of compression at any point  in time without changing anything in the client, when compression is setup, the message packet sent to the client has a header telling the type of compression (if any) that the message data uses and hence can seamlessly work without having to change your client. The clients can do exactly the same as well! Important thing to derive from this is that server can decide to compress its reply at any point in time but the incoming request can be set up for compression by the client only, also at any point in time without any changes required at the servers end.<br/>

### Choosing the Compression Algorithm

**None** Means no compression.<br/>
**Zip** Uses the standard gZip algorithm. The packet size is small yet bigger than deflate, use this when global standards is important.<br/>
**Deflate** A .Net variant of the gZip algorithm, its the same except for some header information which is missing and assumed, the resultant packet is smaller than Zip, however this is not a standard.<br/>
**Lz4** Fastest algorithm available, although the size of the packet is more than the two above. The compression and decompression is however around 10x faster and is the **recomended** setting, note however that the client must have reference to the Lz4 assembly (included in the releases) at all times if you intend to turn on compression at any point of time.<br/>

Zip & Deflate are natively supported by .Net and hence requires no additional reference. Lz4 compression requires the corresponding assembly reference in the host project in both server and client.
***

## Would message inspectors and other WCF extensions work with this binding?

Yes. Just do them like you would for any other binding / endpoint.