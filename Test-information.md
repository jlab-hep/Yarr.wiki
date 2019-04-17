# info.json

Make it to suit test environment. (ref. `Yarr/src/configs/testRunInfo.json`)

```
{
    "assembly": {
        "stage": "Testing",                    # assembly stage of this module
    },
    "environments": [
        {
            "key": "lv",                        # key word of the environment item
            "path": "/tmp/lv.dat",              # path to the environment dat file
            "description": "Low voltage [V]"    # description + unit
        },
        {
            "key": "lv_current",                      # key word of the environment item
            "value": "1.0",                           # value of the environment item
            "description": "Low voltage current [A]"  # description + unit
        }
    ]
}
```

* assembly.stage
  The assembly stage of this module.
  Put the keyword from the list:

  ${HOME}/.yarr/database.json)
  ```
  {
      "stage": [
          "Bare Module",
          "Wire Bonded",
          "Potted",
          "Final Electrical",
          "Complete",
          "Loaded",
          "Parylene",
          "Initial Electrical",
          "Thermal Cycling",
          "Flex + Bare Module Attachment"
      ]
  }
  ```