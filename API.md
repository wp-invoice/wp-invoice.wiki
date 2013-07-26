XML-RPC based API for interacting with the internal WP-Invoice API.
***

### XML-RPC Method

There is a single XML-RPC method **`wp.invoice`** which is in fact used as something like NAMESPACE. Three different arguments should be passed during requesting this method in following order:

1. [Internal Method Name](https://github.com/UsabilityDynamics/wp-invoice/wiki/#available-methods)
2. Credentials
3. Internal Method Arguments

### Available Methods