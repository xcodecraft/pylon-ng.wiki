

```yaml

            - !R.using
                path  : "${PYLON}/rigger/pylon.yaml"
                modul : "phpunit"
                args  : !R.vars
                    TEST_INCLUDE: "${MODULES}"
```