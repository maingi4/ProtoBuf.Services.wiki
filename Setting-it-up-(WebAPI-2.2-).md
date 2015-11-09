## Server

1) Make sure the host WebAPI project has a reference to the nuget package "ProtoBuf.Services.WebAPI" (https://www.nuget.org/packages/ProtoBuf.Services.WebAPI/).

2) Where you define your routes, by default in the "WebApiConfig" class, add the following line of code:

`ProtoConfigurator.ConfigureProtoServices(config, new ProtoBufConfig("1234567891234567"));`

Where the large number above is the encryption key used for header name passing for meta data exchange between clients and servers. You should typically get that from the config file. The key length must abide by TripleDes encryption standards.

_Make sure the above code is above the default route specification._

3) If you want to use the dynamic compression feature of IIS, do the following steps:
   a) Open IIS and select the root node (server node) in the left pane.
   b) In the center pane, go to the "Configuration Editor" in the "Management" section.
   c) From the "Section" dropdown above expand the "system.webServer" section and select "httpCompression".
   d) In dynamicTypes click on the "..." button to open list editor.
   e) click on "add" in the right pane.
   f) Select "enabled" to "true" in the bottom pane and in the "mimeType" enter "application/protoBuf".
   g) Close the list editor and click on "Apply" from the right pane.

Thats it for the server side of changes.

## Client

1) Add the nuget package "ProtoBuf.Services.WebAPI.Client" (https://www.nuget.org/packages/ProtoBuf.Services.WebAPI.Client)

2) In the code use it like so:

`var client = new ProtoBufWebClient();`
 
            `var response = client.SendRequest<List<SampleModel>>(`
                `new ProtoRequest("http://www.example.com/api/controller", <request object, null if NA>, "GET")`
                    `{`
                        `RequestHeaders = new Dictionary<string, string>()`
                                             `{`
                                                 `{"accept-encoding", "gzip"}`
                                             `}`
                    `});`

_Note that the "accept-encoding" header is optional, use as you would use it in any other cases, e.g. for small response packets gzip sometimes slows it further but for large response packets it will greatly benefit depending upon the latency between the client and the server._

3) You can access the response headers after the above call if needed by:

`var responseHeaders = client.ResponseHeaders;`

_Note that the client is not thread-safe, you can use multiple clients at once, but don't use the same client in a mult-threaded code, the response headers might get mixed up._