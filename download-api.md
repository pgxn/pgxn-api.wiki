Download API
============

* **Name:** `download`
* **Returns:** `application/zip`
* **URI Template Variables:** `{dist}`, `{version}`
* **Availability:** Mirror Server, API Server

Returns a distribution download zip file. Use requires that the distribution
name and version be known; these can be retrieved from the following APIs:

* [[meta|meta-api]]
* [[dist|dist-api]]
* [[extension|extension-api]]
* [[user|user-api]]
* [[tag|tag-api]]

Perl Example
------------

Assuming you have retrieved the JSON document from the [[index API|index-api]]
and stored the data in the `$table` hash, you can fetch version 1.1.0 of the
"pair" distribution like so:

```perl
use URI::Template;
use HTTP::Tiny;
my $tmpl = URI::Template->new($table->{download});
my $uri = $tmpl->process({
    dist    => 'pair',
    version => '1.1.0',
});

my $req  = HTTP::Tiny->new;
my $res  = $req->get('https://master.pgxn.org' . $uri);
my $file = 'pair-1.1.0.zip';

open my $fh, '>:raw', $file or die "Cannot open $file: $!\n";
print $fh $res->{content};
close $fh or die "Cannot close $file: $!\n";
```
