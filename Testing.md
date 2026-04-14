```
export VUFIND_HOME=/usr/local/vufind
export VUFIND_LOCAL_DIR="/$VUFIND_HOME/local"
export SOLR_PORT=8983

$VUFIND_HOME/vendor/bin/phing -Dmysqlrootuser=admin -Dmysqlrootpass=vufind -Dmink_driver="chrome" -Dextra_shutdown_cleanup="sudo chown -R $USER: $VUFIND_LOCAL_DIR/cache" -Dphpunit_extra_params=--display-skipped -Dscreenshot_dir=/var/tmp/vufind -Dvufindurl=http://localhost/vufind_test phpunit
[...]
............................................................. 3172 / 3856 ( 82%)
......................................................
RETRY findCssAndGetText after exception in VuFindTest\Mink\AccountActionsTest::testRecoverILSPassword with data set #2 (try 1): Tag matching xpath "//DIV[@id="modal"]/DIV[1]/DIV[1]/DIV[1]/DIV[2]" not found.

+--[ HTTP/1.1 200 | http://localhost/vufind_test/ | ChromeDriver ]
|
|  <head>
|          <meta name="viewport" content="width=device-width,initial-scale=1.0">
|      <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
|  <meta name="Generator" content="VuFind 11.0.2">    
|      <title>Search Home :: Library Catalog</title>                <link href="/vufind_test/themes/root/images/vufind-favicon.ico?_=1774882391" rel="icon" type="image/x-icon">
|  <link href="/vufind_test/Search/OpenSearch?method=describe" rel="search" type="application/opensearchdescription+xml" title="Library Catalog Search">
|  <link href="/vufind_test/themes/sandal5/css/compiled.css?_=1775022563" media="all" rel="stylesheet" type="text/css">
|  <link href="/vufind_test/themes/bootstrap5/css/print.css?_=1774882391" media="print" rel="stylesheet" type="text/css">
|  
|  <script nonce="">
|      //<!--
|      var userIsLoggedIn = false;
|      //-->
|  </script>
|  <script nonce="" src="/vufind_test/themes/bootstrap5/js/polyfills.js?_=1774882391"></script>
|  <script nonce="" src="/vufind_test/themes/bootstrap5/...
|  
....... 3233 / 3856 ( 83%)
............................................................. 3294 / 3856 ( 85%)
............................................................. 3355 / 3856 ( 87%)
............................................................. 3416 / 3856 ( 88%)
............................................................. 3477 / 3856 ( 90%)
............................................................. 3538 / 3856 ( 91%)
............................................................. 3599 / 3856 ( 93%)
............................................................. 3660 / 3856 ( 94%)
..............................IIIIISII....II................. 3721 / 3856 ( 96%)
............................................................. 3782 / 3856 ( 98%)
............................................................. 3843 / 3856 ( 99%)
.............                                                 3856 / 3856 (100%)

Time: 13:25.149, Memory: 291.00 MB

There was 1 skipped test:

1) VuFindTest\Mink\OnlinePaymentTest::testLastPaymentInfo
This test depends on "VuFindTest\Mink\OnlinePaymentTest::testNotify" to pass

OK, but there were issues!
Tests: 3856, Assertions: 29563, Skipped: 1, Incomplete: 9.

Generating code coverage report in PHP format ... done [00:00.098]
phpcov 10.0.1 by Sebastian Bergmann.

Generating code coverage report in Clover XML format ... done
Generating code coverage report in HTML format ... done
   [delete] Deleting 1 files from /tmp/build/vufind/reports/coverage/tmp

BUILD FINISHED

Total time: 13 minutes  36.23 seconds
```

After running the tests, some results are available in /tmp/build/vufind/reports: coverage/index.html (open in web browser to see code coverage), phpunit.xml (with details on all test results).