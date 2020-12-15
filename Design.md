# Goals

* Determine whether a set of services is online
* Output service status in format(s) easily consumable from a webpage
* Minimal run-time dependencies
* Status checks:
  * Can establish TCP connection
  * HTTP GET/POST, check response status
  * HTTP GET/POST, search for string in response

# Operation

Initial goal should be a one-shot command line tool.  Provide an option to loop forever, polling every N seconds.

Tool could load previous state from the output file for tracking how long a service has been up or down.

# Configuration

* Service definition list (1+)
  * Name
  * Description (optional)
  * Tag list (optional, could be used for grouping on web page)
  * Check list (1+)
    * Name
    * Type (TCP, HTTP, etc)
    * Type specific config
  * Host list (1+)

For a particular service, each configured check will be performed on each configured host.

# Output

The output will assume the consumer has no knowledge of the input configuration.

* Service list
  * Name
  * Description
  * Tag list
  * Overall status: up, down, partial
  * Host list
    * Failing check name list