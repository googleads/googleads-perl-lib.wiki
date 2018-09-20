# Batch Job Handler

The AdWords API [BatchJobService](https://developers.google.com/adwords/api/docs/reference/latest/BatchJobService) schedules large batches of updates to your Google Ads campaigns as asynchronous mutate jobs, and retrieves the status, results or statistics of your recent jobs. Check out the [Batch Processing guide](https://developers.google.com/adwords/api/docs/guides/batch-jobs) for more information on the kinds of operations that can be uploaded in bulk. 

Perl provides [BatchJobHandler.pm](https://github.com/googleads/googleads-perl-lib/blob/master/lib/Google/Ads/AdWords/Utilities/BatchJobHandler.pm) to interface with the [BatchJobService](https://developers.google.com/adwords/api/docs/reference/latest/BatchJobService). It wrappers all the business logic for uploading operations and downloading results.

`BatchJobHandler.pm` provides these methods:
* **upload_operations** Upload a list of operations. Use this method if you have a list of operations that you want to sent in one call.
* **upload_incremental_operations** Upload a list of operations incrementally. Send operations to the upload URL
as the operations are available. The operations will not be executed until the boolean is set indicating that it's the last request. Use this method if you want to send the operations in batches. For example, you may want to a huge number of keywords. In that case, you may only want to send a few MB worth of operations at a time.
* **download_response** Returns an object containing the result of the batch job. This is retrieved
via the download URL provided in the batch job. On failure, a BatchJobHandlerError will be returned.

We have two examples in the client library:
* `add_complete_campaign_using_batch_job.pl` can be found in the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples) under `campaign_management`. This example uses the `upload_operations` and `download_response` methods.
* `add_keywords_using_incremental_batch_job.pl` can be found in the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples) under `advanced_operations`. This example uses the `upload_incremental_operations` and `download_response` methods.

# Page Processor

In order to avoid the task of writing code that pages properly through results (such as campaigns), the client library now provides the [PageProcessor.pm](https://github.com/googleads/googleads-perl-lib/blob/master/lib/Google/Ads/AdWords/Utilities/PageProcessor.pm) with subroutines that can:
* Retrieve all the entries as an array.
* Process each entry that is returned by passing in a subroutine that will be executed for each entry.

Check out the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples) in the library to see how the page processing can simplify your code.

# Report Download Handler

Reports can now be downloaded via [ReportDownloadHandler.pm] (https://github.com/googleads/googleads-perl-lib/blob/master/lib/Google/Ads/Common/ReportDownloadHandler.pm) as a file, a string, or a stream.

To take advantage of this feature, retrieve the ReportHandler in your code. See download_criteria_report.pl in the [examples](https://github.com/googleads/googleads-perl-lib/tree/master/examples). 

```perl
my $report_handler =
    Google::Ads::Common::ReportUtils::get_report_handler($report_definition,
    $client);
```
 
Then choose the subroutine that matches how you would like to download the report.
* As a file where $output_file is the full path to the file location e.g. **/tmp/myreport.csv**:

```perl
my $result = $report_handler->save($output_file);
```

* As a string:

```perl
my $result = $report_handler->get_as_string();
```

* As a stream:

```perl
  my $final_data = undef;
  my $result     = $report_handler->process_contents(
    sub {
      my ($data, $response, $protocol) = @_;
      $final_data .= $data;
    });
  print $final_data;
```