## How it all works

The channel works by taking the server as the source of truth for serialization, the client when started for the first time sends a metadata request to the server (automatically) which the server responds with the metadata (also automatic) which tells the client how to serialize and deserialize its data. This meta data is cached for later use by both the server and the client between application restarts.

The first request is a bit slow as the additional meta data request is made for each operation contract. The rest are mind blowing faster.

![Flowchart](http://i60.tinypic.com/2uop5s6.jpg)