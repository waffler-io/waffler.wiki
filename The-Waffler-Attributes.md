# The package Attributes
This package provides a set of [PHP 8 Attributes](https://www.php.net/manual/pt_BR/language.attributes.overview.php) for you. The objective of this attributes is to provide functionality to your runtime generated interface implementation.

## All Attributes list

This section will list all available Attributes in this package. They are divided in four subtypes:
- Verbs
- Request
- Auth
- Utils

### Verbs
This kind of attribute tells waffler the [Request Verb](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods) and the Request Path that will be performed when the method is invoked. See the example below.

```php
interface A
{
   #[Get('/foo/bar')]
    public function foo(): void;
}
```

The method `foo` has a `Get` attribute. When the developer call this method, waffler will perform a `GET <base_uri>/foo/bar` request.
All the verb attributes are available under the namespace `Waffler\Attributes\Verbs`.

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
This kind of attribute is related to the data to be sent in the request. Let's see an practical example:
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

There are 14 Request Attributes and they are under the `Waffler\Attributes\Request` namespace.

- `Body` Indicates which parameter is the body of the request and optionally the mime type. The annotated parameter must be a `string`.
- `FormData` Indicates which parameter is the [form data](https://docs.guzzlephp.org/en/stable/request-options.html#form-params) of the request. The annotated parameter must be a `array`.
- `FormParam` Indicates which parameter is a value of an form data key. You can say the name of the key in the Attribute constructor. The type of the annotated parameter can be any scalar type.
- `HeaderParam` Similar to `FormParam` but for request headers. The type of the annotated parameter must be a `string`
- `Headers` Similar to `FormData` but for request headers. The type of the annotated parameter must be a `array`.
- `Json` Similar to `Body`, but send the given array as a json body. The type of annotated parameter must be a `array`.
- `JsonParam` Similar to `HeaderParam` but for the json body. The value of the annotated parameter will be set in the key provided in the `JsonParam` constructor. The constructor argument accept a string which is the name of the json key and supports the "dot notation".
- `Multipart` Similar to `FormData`, see [guzzle http client documentation](https://docs.guzzlephp.org/en/stable/request-options.html#multipart)
- `Path` This is the only Attribute under this namespace that is used not by parameters but by the Method or the Interface. This Attribute is similar to the "Verbs" attributes but with no verb associated to it. It is useful for setting the an base uri for all methods or using in junction with another Attributes. Se an example of usage in the examples folder.
- `PathParam` This attributes indicates which parameter is the value for an placeholder in the request url. The placeholder can be any string enclosed withing brackets `{}`.

... Work in progress.