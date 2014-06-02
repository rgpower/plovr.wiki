# plovr: a Closure build tool

### thanks to [Michael Bolin](https://github.com/bolinfest) et al for plovr.

## plovr + reverse proxy + cors + parallel unit tests

This is a custom plovr build that is tailored to the needs of celtx.com developers.  I place it here publicly in case there might be some useful parts for others.

## Here are some parts that others may find useful

### [CORS + X-Forwarded... reverse proxy support](/rgpower/plovr/tree/reverse-proxy-and-cors)

This allows plovr to be placed behind a reverse proxy and also enable CORS.  Paths returned by plovr for inputs
and module dependencies will have their hostname, protocol, and port fully controlled by the reverse proxy headers:

* X-Forwarded-Host
* X-Forwarded-Proto
* X-Forwarded-Port

Also, for ease of CORS development, plovr will serve the following response headers:

* Access-Control-Allow-Origin: *
* Access-Control-Allow-Methods: *

The idea then is to place plovr behind a reverse proxy (for e.g. nginx) and configure it similar to the following:

```nginx
    # reverse proxy snippet
    proxy_set_header Host $http_host;    
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;    
    proxy_set_header X-Forwarded-Port $server_port;    
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
    
    # root plovr module    
    location /js/root.js {    
        proxy_pass http://localhost:9810/compile?id=myapp;  
    }  
    # plovr input endpoint   
    location /input/ {    
        proxy_pass http://localhost:9810/input/;    
    }
    # plovr module endpoint
    location /module/ {    
        proxy_pass http://localhost:9810/module/;    
    }
    # everything else...    
    location / {    
        alias /home/foo/wip/static_website/;    
        # send upstream unless we have a local match    
        try_files $uri $uri/ $uri/index.html @upstream;    
    }    
    # fallback location for non-local resources    
    location @upstream {    
        proxy_pass https://rest.endpoint.com;
    } 
```

### [XLF translation support for Soy Templates](/rgpower/plovr/tree/soy-translation)

This allows plovr to serve localized templates, even in RAW mode.

```javascript
// plovr.cfg
// For this example, plovr will look for the file named es-ES.xlf inside the folder
// named xlf_translations_in_this_folder
{
  "mode": "SIMPLE",
  // directory in which to find xlf translations
  "translations": "xlf_translations_in_this_folder/",
  "language": "es-ES",
  // ... modules, inputs, paths etc...
}
```

### [Configurable WebDriver with unit test auto-discovery for modules](/rgpower/plovr/tree/webdriver-enhancements)

This allows plovr to supply capability info to WebDriver.  Also plovr will search for module-related unit tests
in any directories that contain module inputs for files that have names that end in _test.js

```javascript
{
"test-drivers": [
    {
      "class": "org.openqa.selenium.phantomjs.PhantomJSDriver",
      // REDUCE LOGGING OUTPUT
      "capabilities": {
        "phantomjs.cli.args": [
          "--webdriver-loglevel=WARN"
        ]
      }
    }
  ],
}
```

### [Configurable warnings](/rgpower/plovr/tree/suppress-warnings)

This allows to plovr to filter out warnings for specific files/path via regex pattern.  For example, warnings
from the closure-library itself.

```javascript
"warning-exclude-paths": [
    "^/closure/goog/testing/stacktrace.js",
    "^/closure/goog/iter/iter.js",
    "^/closure/goog/labs/promise/promise.js",
    "^/closure/goog/labs/promise/thenable.js",
    // transitive dependencies seem to resolved more fully...
    ".*?/closure/goog/mochikit/async/deferred.js"
  ],
```

### [Multi-threaded unit test execution](/rgpower/plovr/tree/multi-thread-tests)

This allows plor to run unit tests with some parallelism.  Seems to speed up test execution quite a bit.
