# 拦截器

## 接口

``` php
abstract class XInterceptor
{
    public function _before($xcontext,$request,$response) {}
    public function _after($xcontext,$request,$response) {}
    public function _exception($e,$xcontext,$request,$response) {}
}
```


##  拦截器调用原理

``` php

$itc = getInterceptor() ;
try {
    $itc->_before() ;
    some_service();
}
catch(Exception $e) {
    $itc->_exception() ;
}
$itc->_after() ;

```