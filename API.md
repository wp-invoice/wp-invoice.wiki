XML-RPC based API for interacting with the internal WP-Invoice API.

Original WordPress XML-RPC API (http://codex.wordpress.org/XML-RPC_WordPress_API)

Extending (http://codex.wordpress.org/XML-RPC_Extending)

***

### XML-RPC Method

There is a single XML-RPC method **`wp.invoice`** which is in fact used as something like NAMESPACE. Three different arguments should be passed during request to this method in following order:

1. [Internal Method Name](/UsabilityDynamics/wp-invoice/wiki/API#internal-methods)
2. [Credentials](/UsabilityDynamics/wp-invoice/wiki/API#credentials)
3. Internal Method Arguments

***

### Internal Methods

Current API is new and we are going to add new methods for some time.

##### Create Invoice
Allows to create invoices from the information passed.

Method: `create_invoice`

##### Get Invoice
Returns invoice object by passed ID.

Method: `get_invoice`

##### Delete Invoice
Deletes invoice object by passed ID and returns boolean.

Method: `delete_invoice`

***

### Credentials

Credentials are simply WordPress login and password of WordPress user.