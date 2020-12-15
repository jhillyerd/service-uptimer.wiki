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
  * Service name
  * Service description (optional)
  * Service tags (optional, could be used for grouping on web page)
  * Service check list (1+)
    * Service check type
    * Service check config
  * Service host list (1+)

# Output