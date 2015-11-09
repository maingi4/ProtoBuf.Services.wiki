The code includes a sample project "ProtoBuf.Wcf.Sample" to demonstrate the sample usage. The test project is a sample client.

## Steps for servers:

1) Add an endpoint such as this:
> &lt;endpoint address="http://localhost:12034/TestService.svc"
            binding="protoBufBinding" behaviorConfiguration="protoBinding" bindingConfiguration="test"
            contract="ProtoBuf.Wcf.Sample.ITestService"&gt;
            &lt;/endpoint&gt;

2) The extensions section (under System.ServiceModel) should look like this:
>  &lt;extensions&gt;<br/>
        &lt;bindingExtensions&gt;<br/>
            &lt;add name="protoBufBinding"<br/>
               type="ProtoBuf.Services.Wcf.Bindings.ProtoBufBindingCollectionElement, ProtoBuf.Services.Wcf, Version=2.0.0.0, Culture=neutral" /&gt;<br/>
        &lt;/bindingExtensions&gt;<br/>
      &lt;behaviorExtensions&gt;<br/>
        &lt;add name="protoBufFormatterBehaviour"<br/> type="ProtoBuf.Services.Wcf.Bindings.ProtoBufBindingEndpointBehaviour, ProtoBuf.Services.Wcf" /&gt;
      &lt;/behaviorExtensions&gt;<br/>
    &lt;/extensions&gt;<br/>

3) Optionally you can configure the binding (under the "bindings" section in System.ServiceModel):

>> &lt;protoBufBinding&gt;<br/>
        &lt;binding name="test" closeTimeout="00:10:00" openTimeout="00:10:00" sendTimeout="00:10:00" 
                 maxBufferSize="655360" maxBufferPoolSize="5242880" maxReceivedMessageSize="655360"&gt;<br/>
          <br/>
        &lt;/binding&gt;<br/>
   &lt;/protoBufBinding&gt;<br/>

4) Make sure the host wcf project has references to the nuget package "ProtoBuf.Services.WCF" (https://www.nuget.org/packages/ProtoBuf.Services.WCF/)

## Steps for clients:

Follow the exact same steps as for the server, although the endpoint would be in the "clients" section rather than in the "service" section.

Presto, we are done!