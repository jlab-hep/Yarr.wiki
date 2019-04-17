# connectivity.json

<details><summary>connectivity.json </summary><div>

```
{
    "module": {
        "serialNumber": "'module-serial-number'",
        "componentType": "Module"
    },
    "chipType": "RD53A",
    "chips": [
        {
            "serialNumber": "'module-serial-number'_chip1",
            "componentType": "Front-end Chip",
            "chipId": 1,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip1.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'
        },
        {
            "serialNumber": "'module-serial-number'_chip2",
            "componentType": "Front-end Chip",
            "chipId": 2,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip2.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+1
        },
        {
            "serialNumber": "'module-serial-number'_chip3",
            "componentType": "Front-end Chip",
            "chipId": 3,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip3.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+2
        },
        {
            "serialNumber": "'module-serial-number'_chip4",
            "componentType": "Front-end Chip",
            "chipId": 4,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip4.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+3
        }
    ]
}
```
</div></details>

Check these points:

* Module information

  ```
      "module": {
          "serialNumber": "'module-serial-number'",
          "componentType": "Module"
      }
  ```

