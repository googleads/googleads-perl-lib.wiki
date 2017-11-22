# Introducing a faster SOAP library

As of December 2017, the Perl client library depends on `XML::LibXML` to deserialize SOAP responses. Historically, the Perl client library used `XML::XPath` to deserialize responses. Some memory leaks were identified in `XML::XPath` for large requests, and the `XML::LibXML` resolved these issues. A few initial performance checks were run on this library, and it showed that it's possible to do a large request where:

* Only 10% of the memory of the legacy library is used.
* Only 50-60% of the time is needed for the request when compared to the legacy library.

Overall, the increase in speed and memory usage is a huge win.

# Installing dependencies

Since this is major version change, make sure to install the new `XML::LibXML` dependency by running:

<pre>
perl Build installdeps
</pre>

# Turning on the legacy library

If there are any concerns or issues with using the new SOAP XML library, the legacy SOAP XML library can be turned on by setting `soap.legacy` to true in `adwords.properties`:

<pre>
soap.legacy=1
</pre>