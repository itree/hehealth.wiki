# HE Health API

## API Reference

The HE Health API is organized around REST. Our API is designed to have predictable, resource-oriented URLs and to use HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which can be understood by off-the-shelf HTTP clients, and we support cross-origin resource sharing to allow you to interact securely with our API from a client-side web application (though you should remember that you should never expose your secret API key in any public website's client-side code). JSON will be returned in all responses from the API, including errors. 



## Authentication

You authenticate to the HE Health API by providing one of your API keys in the request.  You can have multiple API keys active at one time. Your API keys carry many privileges, (ie. add and tag your sensor data) so be sure to keep them secret!

Authentication to the API occurs via HTTP Basic Auth. Provide your API key as the basic auth username. You do not need to provide a password.

All API requests must be made over HTTPS. Calls made over plain HTTP will fail. You must authenticate for all requests.



## Errors

Stripe uses conventional HTTP response codes to indicate success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that resulted from the provided information (e.g. a required parameter was missing, a charge failed, etc.), and codes in the 5xx range indicate an error with Stripe's servers.

Not all errors map cleanly onto HTTP response codes, however. When a request is valid but does not complete successfully (e.g. a card is declined), we return a 402 error code.


>Attributes

* `type`
The type of error returned. Can be `invalid_request_error`, `api_error`.

* `message` 
optional
A human-readable message giving more details about the error. For card errors, these messages can be shown to your users.

* `code` 
optional
For card errors, a short string from amongst those listed on the right describing the kind of card error that occurred.

* `param` 
optional
The parameter the error relates to if the error is parameter-specific. You can use this to display a message near the correct form field, for example.


## Methods

* `submit` 
> Attributes
>> * `created` timestamp  
>> * `left1`  °C   
>> * `right1`  °C   
>> * `left2`  °C   
>> * `right2`  °C   
>> * `left3`  °C   
>> * `right3`  °C   
>> * `left4`  °C   
>> * `right4`  °C   
>> * `left5`  °C   
>> * `right5`  °C   
>> * `left6`  °C   
>> * `right6`  °C   