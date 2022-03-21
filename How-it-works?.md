# How does Waffler do all its magic?

By "magic" here, we are talking about implementing the given interface at runtime. Well, there is not a "pretty" way to do it, we can achieve this by using the Reflection API and the [eval()](https://www.php.net/manual/pt_BR/function.eval.php) function.


Using the Reflection API to extract all information about the method and the parameters and impose our restrictions in the method signature, like not allowing [union types](https://wiki.php.net/rfc/union_types_v2), and with all this information, we generate an [anoymous class](https://www.php.net/manual/pt_BR/language.oop5.anonymous.php) that implements the given interface [<sup>1</sup>](https://github.com/waffler-io/waffler/blob/25b6ee02c1a9eb4339817c24106a8e14c0d089a8/src/Waffler/Generator/AnonymousClassGenerator.php#L79).
 All method calls that this anoymous class receives is forwarded to the same place, where the methods and all its parameters are read and their Attributes extracted and interpreted to finally perform the request.

Work in progress...

