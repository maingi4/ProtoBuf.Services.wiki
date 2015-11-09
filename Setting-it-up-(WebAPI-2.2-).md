1) Make sure the host WebAPI project has a reference to the nuget package "ProtoBuf.Services.WebAPI" (https://www.nuget.org/packages/ProtoBuf.Services.WebAPI/).

2) Where you define your routes, by default in the "WebApiConfig" class, add the following line of code:

`ProtoConfigurator.ConfigureProtoServices(config, new ProtoBufConfig("1234567891234567"));`

Where the large number above is the encryption key used for header name passing for meta data exchange between clients and servers. You should typically get that from the config file. The key length must abide by TripleDes encryption standards.

**Make sure the above code is above the default route specification.**

3) If you want to use the dynamic compression feature of IIS, do the following steps:
   a) Open IIS and select the root node (server node) in the left pane.
   b) In the center pane, go to the "Configuration Editor" in the "Management" section.
   c) From the "Section" dropdown above expand the "system.webServer" section and select "httpCompression".
   d) In dynamicTypes click on the "..." button to open list editor.
   e) click on "add" in the right pane.
   f) Select "enabled" to "true" in the bottom pane and in the "mimeType" enter "application/protoBuf".
   g) Close the list editor and click on "Apply" from the right pane.

Thats it for the server side of changes.