# How Waffler do all this magic?

By "magic" here, we are talking about implementing the given interface at runtime. Well, PHP doesn't provide a "pretty" way of doing this, we can achieve this by using the Reflection API and the [eval()](https://www.php.net/manual/pt_BR/function.eval.php) function.

With the Reflection API, we extract all information about the method and the parameters, impose our restrictions in the method signature like not allowing [union types](), and with all this information, we generate an anoymous class that implements the given interface. All method calls that this anoymous class receives is forwarded to the same place, where the methods and all its parameters are read and their Attributes extracted and interpreted to finally perform the request.

Work in progress...

