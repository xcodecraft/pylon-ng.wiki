## pylon_web

``` yaml
              - !R.using
                  path  : "${PYLON}/rigger/pylon.yaml"
                  modul : "pylon_web"
                  args  : !R.vars
                      MOD_TAG     : "api"
                      MOD_ENTRY   : "${PRJ_ROOT}/src/sys_${SYS_NAME}"
                      MOD_INCLUDE : "${PRJ_ROOT}/src/sys_${SYS_NAME}:${BASE_INCLUDE}"

```

## phpunit

```yaml
      -  !R.system
          _name : "test"
          _res  :
              - !R.using
                  path  : "${PYLON}/rigger/pylon.yaml"
                  modul : "phpunit"
                  args  : !R.vars
                      TEST_INCLUDE : "${PRJ_ROOT}/test:${PRJ_ROOT}/src:${BASE_INCLUDE}"
```