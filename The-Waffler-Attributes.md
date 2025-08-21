# The package Attributes
This package provides a set of [PHP 8 Attributes](https://www.php.net/manual/pt_BR/language.attributes.overview.php) for you. The objective of this attributes is to provide functionality to your runtime generated interface implementation.

## All Attributes list

This section will list all available Attributes in this package. They are divided in four subtypes:
- Verbs
- Request
- Auth
- Utils

### Verbs
This kind of attribute tells Waffler what is the [Request Verb](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods) and the Request Path that will be used perform the request. See the example below.

```php
interface A
{
   #[Get('/foo/bar')]
    public function foo(): void;
}
```

The method `foo` has a `Get` attribute. When the developer call this method, waffler will perform a `GET <base_uri>/foo/bar` request.
All the verb attributes are available under the namespace `Waffler\Components\Attributes\Verbs`.

The available attributes under this namespace are:
- Get
- Head
- Options
- Post
- Put
- Patch
- Delete

You can set values in the request URL. Request URL are not static values, you will see more in the next section about Request Attributes.

### Request
This kind of attribute is related to the data thath is sent in the request. Let's see a practical example:
Look the interface bellow, is an empty, regular PHP 8 interface. Waffler has no information about how the methods and parameters
interacts with the request.

```php
interface UsersApi
{
    public function createUser(array $body): array;

    public function getUserById(int $id): array;
}
```

But to change this, we need to add the necessary attributes.
```php
interface UsersApi
{
    #[Post('/users')]
    public function createUser(#[Json] array $body): array;

    #[Get('/users/{id}']
    public function getUserById(#[PathParam('id')] int $id): array;
}
```

Now the package has information about how the parameters interacts with the request. In the method `createUser`, the `$body` parameter is the json that will go in the body of the request. In the method `getUserById`, the `$id` parameter is the value that will replace the `{id}` placeholder in the path of the request URL.

There are 14 Request Attributes available in the `Waffler\Component\Attributes\Request` namespace.

- `Body` Indicates which parameter is the body of the request and optionally the mime type. The annotated parameter must be a `string`.

- `FormData` Indicates which parameter is the [form data](https://docs.guzzlephp.org/en/stable/request-options.html#form-params) of the request. The annotated parameter must be an `array`.

- `FormParam` Indicates which parameter is a value of an form data key. You can provide the name of the key in the Attribute constructor. The type of the annotated parameter can be any `scalar` types or `array<string, mixed>`.

- `HeaderParam` Similar to `FormParam` but for request headers. The type of the annotated parameter must be a `string`

- `Headers` Similar to `FormData` but for request headers. The type of the annotated parameter must be a `array<string, string|array<string>>`.

- `Json` Similar to `Body`, but send the given array as a json body. The type of annotated parameter must be a `array`.

- `JsonParam` Similar to `HeaderParam` but for the json body. The Attribute constructor accept a string which is the name of the json key and supports the "dot notation".

- `Multipart` Similar to `FormData`, see [guzzle http client documentation](https://docs.guzzlephp.org/en/stable/request-options.html#multipart)

- `Path` This is the only Attribute under this namespace that is used not by parameters but by the Method or the Interface. This Attribute is similar to the "Verbs" attributes but with no verb associated to it. It is useful for setting the base uri for all methods or using together with another Attributes. Se an example of usage by clicking [here](https://github.com/waffler-io/waffler/blob/main/examples/nested_resources.php).

- `PathParam` This attribute indicates which parameter is the value for an placeholder in the request url. The placeholder can be any string enclosed within brackets `{}`.

- `Produces` This attribute is used to annotate the method. It sets the `Accept` header.

- `Query` Similar to `Json` attribute, but for the query strings. The type of the parameter must be an `array<string, string>`.

- `QueryParam` Similar to `HeaderParam` but for the query string. The key of the query parameter is provided in the constructor of the `QueryParam` attribute.

- `Timeout` This attribute is used to annotate the method. It sets the Request Timeout in miliseconds.

### Utils
This kind of attribute instructs Waffler to perform certain behaviour when the method is called. There are only 4 utility attributes and they are under the `Waffler\Component\Attributes\Utils` namespace.

- `NestedResource` This utility attribute are a very special one. It instructs Waffler to consider the method return type as another Client interface. This means that when you invoke the method with this annotation, rather than performing a request, it will return another interface instance with the "parent" interface configuration (same `base_uri`, etc...). You can see an working example by clicking [here](https://github.com/waffler-io/waffler/blob/main/examples/nested_resources.php).

- `RawOptions` With this utility attribute, you can provide any Guzzle HTTP Options directly. The type of the annotated parameter must be an `array<string, mixed>`.

- `Suppress` With this utility attribute, you can tell Waffler that it must not throw `4XX` or `5XX` Guzzle Http errors. It must try to cast the response of these errors as usual.

- `Unwrap` This utility attribute is useful when you have json responses that is wrapped inside layers of objects that you don't need, for example: 
 ```json
 {
   "status": "ok",
   "data": {}
 }
 ```
 Let's imagine in this example that the only part we need is the `data`, if you method has `#[Unwrap('data')]`, the method return value will be only this part of the body.

### Auth
This kind of attributes provides a set of attributes that reduces common thing you would probably do when providing authorization parameters. There are 4 attributes under the `Waffler\Component\Attributes\Auth` namespace, and they are:

See [auth](https://docs.guzzlephp.org/en/stable/request-options.html#auth) on Guzzle's documentation.

- `Bearer` Indicates that the parameter value is an bearer token.  The annotated parameter must be a `string`

- `Basic` The annotated parameter must be an `array<string>`

- `Digest` The annotated parameter must be an `array<string>`

- `Ntml` The annotated parameter must be an `array<string>`