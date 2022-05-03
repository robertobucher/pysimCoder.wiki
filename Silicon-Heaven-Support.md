[Silicon Heaven](https://github.com/silicon-heaven) (SHV) is an open source infrastructure developed at Czech company [Elektroline](https://www.elektroline.cz/homepage.php). It implements ChainPack, an open remote procedure call protocol (RPC) for data serialization which is used in company's systems around the Europe.

The support of SHV will be introduced to pysimCoder in the upcoming days. It allows the user the runtime monitoring and tuning of model parameters and the introspection of designed diagram. This wiki page can be used as a step by step manual how to successfully run pysimCoder
application with implemented SHV infrastructure.

## General SHV Introduction

Apart from ChainPack, SHV offers repositories [shvspy](https://github.com/silicon-heaven/shvspy) and [shvapp](https://github.com/silicon-heaven/shvapp). The second mentioned implements an application called **shvbroker**. This broker acts as a server in our system and sends
requests to the clients (for example our pysimCoder application). shvspy is a GUI tool from which user can connect to the broker and control is (i.e. send requests and interact with the client from GUI interface). The communication is done over TCP.

Data, in our case pysimCoder's blocks, their parameters, inputs and outputs, are represented in form of the tree with the following format.

* project name
  * blocks
    * block 1
      * inputs
        * input 1
      * outputs
        * output 1
      * parameters
        * double 1
    * block 2

Only double parameters are currently supported. Most of the parameters have their name assigned however some exceptions may occur. In that case the parameters use the naming double0, double1 etc.

Broker interacts with the clients with so called methods (for ChainPack data format please see SHV documentation). Each item in a tree has to support two methods: **dir** and **ls**. The first one returns the list of supported methods, the second one the list of item's children. Parameters/inputs/outputs also support methods **get**, **set** and **typeName** or just **get** and **typeName** if they are read only (parameters are read-write, block's inputs/outputs read only). Those methods can be easily called from shvspy application.