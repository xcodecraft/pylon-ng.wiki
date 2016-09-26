

## API如何解决跨域问题?



通过拦截器可支持
```php

  class  AccessAllow  extends XInterceptor
  {
      public function _after($xcontext,$request,$response)
      {
          header("Access-Control-Allow-Origin: *");
          header("Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept");
      }
  }
```

bootstrap.php

```php
  XAop::append_by_match_uri(".*", new AccessAllow());

```