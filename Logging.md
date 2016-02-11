# Enable Logging

The client library uses a custom class for all logging purposes and is exposed
through the `Google::Ads:AdWords::Logging` module. This class relies in the
`Log::Log4perl` module for all its logging tasks and provides a default
configuration within the module which can be overriden by proving a
`log4perl.conf` file in your home directory.

There are two loggers within this class described below.

  - **AWAPI_LIB_LOG:** Logs all requests from the client library along with
    information such as the timestamp, authentication, service, method,
    request Id, response time, operations and units count. The default behavior
    is to log this information to `~/logs/aw_api_lib` relative to your project's
    home directory.

  - **SOAP_XML_LOG:** Logs all incoming and outgoing SOAP requests/responses. The
    default behavior is to log this information to `~/logs/soap_xml.log`
    relative to your project's home directory. Sensitive information, such as
    authentication tokens, will be stripped.

Logging can be enabled using the following methods.

  - `Google::Ads::AdWords::Logging::enable_all_logging();` - Enables logging both
    loggers.

  - `Google::Ads::AdWords::Logging::enable_soap_logging();` - Only enables logging
    of SOAP traffic.

  - `Google::Ads::AdWords::Logging::enable_awapi_logging();` - Only enables
    logging of API requests.

You can use the methods of the Logger class directly for even more control over
how requests are logged.