
bootstrap.php  是框架启动后，第一个执行的PHP文件

示例： 
```php
  XCC\XSdkEnv::init();
  AliSdkEnv::init();
  MaraSdkEnv::init();
  XAop::append_by_match_uri(".*", new AccessAllow());
```