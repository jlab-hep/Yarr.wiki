  Default config files for Local DB will be created in `${HOME}/.yarr/localdb/etc`
  
  <details><summary>database.json</summary><div>

    ```json
    {
        "hostIp": "127.0.0.1",
        "hostPort": "27017",
        "dbName": "localdb",
        "cachePath": "${HOME}/.yarr/localdb",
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
            "Flex + Bare Module Attachment",
            "Testing"
        ],
        "environment": [
            "vddd_voltage",
            "vddd_current",
            "vdda_voltage",
            "vdda_current",
            "hv_voltage",
            "hv_current",
            "temperature"
        ],
        "component": [
            "Front-end Chip",
            "Front-end Chips Wafer",
            "Hybrid",
            "Module",
            "Sensor Tile",
            "Sensor Wafer"
        ]
    }
    ```
  
  </div></details> 

  <details><summary>address.json</summary><div>

    ```json
    {
        "macAddress": "XX.XX.XX.XX.XX.XX",
        "hostname": "HOSTNAME",
        "institution": "ABC_Laboratory"
    }
    ```

  </div></details>

  <details><summary>${USER}_user.json</summary><div>

    ```json
    {
        "userName": "${USER}",
        "institution": "${HOSTNAME}",
        "userIdentity": "default"
    }
    ```
  </div></details>