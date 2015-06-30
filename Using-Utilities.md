Page Processor
============

In order to avoid the task of writing code that pages properly through results (such as campaigns), the client library now provides the [PageProcessor.pm](https://github.com/googleads/googleads-perl-lib/blob/master/lib/Google/Ads/AdWords/Utilities/PageProcessor.pm) with subroutines that can:
* Retrieve all the entries as an array.
* Process each entry that is returned by passing in a subroutine that will be executed for each entry.

Check out the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples) in the library to see how the page processing can simplify your code.

Report Download Handler
============

Reports can now be downloaded via [ReportDownloadHandler.pm] (https://github.com/googleads/googleads-perl-lib/blob/master/lib/Google/Ads/Common/ReportDownloadHandler.pm) as a file, a string, or a stream.

To take advantage of this feature, retrieve the ReportHandler in your code. See download_criteria_report.pl in the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples). 

`  my $report_handler =`
    `Google::Ads::Common::ReportUtils::get_report_handler($report_definition,`
    `$client);`
 
Then choose the subroutine that matches how you would like to download the report.
* As a file where $output_file is the full path to the file location e.g. **/tmp/myreport.csv**:

`my $result = $report_handler->save($output_file);`

* As a string:

`my $result = $report_handler->get_as_string();`

* As a stream:

`  my $final_data = undef;`
  `my $result     = $report_handler->process_contents(`
    `sub {`
      `my ($data, $response, $protocol) = @_;`
      `$final_data .= $data;`
    `});`
  `print $final_data;`