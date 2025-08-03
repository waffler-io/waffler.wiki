# How does Waffler do all its magic?

By "magic" here, we are talking about implementing the given interface at runtime.


Using the Reflection API to extract all information about the method and the parameters and impose our restrictions in the method signature, like not allowing [union types](https://wiki.php.net/rfc/union_types_v2), and with all this information, the package will generate a class with a random name that implements the given interface.

This class is saved in a folder to be used in future requests and save resources.

All method calls that this generic class receives is forwarded to the internal guzzle http client object, like any client class that a developer would usually make.

