# 获得项目的DSN值

# 使用

## 直接使用

bootstrap.php
``` php
$dsn="http://9c38b20d88894ecf8da7b7a00ffdae95:933deb382ba345f1b95f0e0ba0987f14@sentry.pylon.cn/1" ;
RavenSetting::setup($dsn) ;

```

## 在rigger-ng支持下使用

```yaml
      - !R.env
          _name    : "base"
          _res :
              - !R.vars
                  SENTRY_DSN   : "http://35f8fb3d32dd429593d3a4bbf38d9f0b:591f85fa3ad74b1a8693a2a9d0530bdd@status.demo.xcodecraft.cn/5"

# dev,demo 使用base 下的 SENTRY_DSN
      - !R.env
          _name    : "dev"
          _mix     : "define,_local_deploy,base,_base,_dev,speed_min,debug"

      - !R.env
          _name    : "demo"
          _mix     : "define,_safe_deploy,_base,base,_demo,speed_min,debug"

# online 重新设定 SENTRY_DSN
      - !R.env
          _name    : "online"
          _mix     : "define,_safe_deploy,_base,base,_online,speed_max,release"
          _res :
              - !R.vars
                  SENTRY_DSN : "http://0e867af2247a4d10bfa3e0d89b61fa08:a49315d982054ce89f80d699bc21069a@status.xcodecraft.cn/3"
```

bootstrap.php
``` php
RavenSetting::setup(XSetting::ensureEnv("SENTRY_DSN")) ;
```