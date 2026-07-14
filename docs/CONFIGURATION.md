# Configuration

## 🔧 Configuration Options

### Main Configuration (`pv-inverter.yaml`)

| Parameter                 | Description                                       | Default                  | Required |
|---------------------------|---------------------------------------------------|--------------------------|----------|
| `name`                    | Device name in ESPHome                            | depends on inverter type | No       |
| `friendly_name`           | Friendly device name                              | depends on inverter type | No       |
| `device_description`      | Device description                                | depends on inverter type | No       |
| `modbus_controller_id`    | Modbus controller ID                              | depends on inverter type | No       |
| `modbus_inverter_address` | Modbus address of your inverter                   | `0x01`                   | No       |
| `baud_rate`               | Baud rate for Modbus communication                | `9600`                   | No       |
| `update_interval`         | How often sensor values are updated from inverter | `5s`                     | No       |

### Network Configuration

| Parameter       | Description                                               | Default                 | Required |
|-----------------|-----------------------------------------------------------|-------------------------|----------|
| `network`       | Select network type                                       | `wifi`                  | No       |
| `ethernet_type` | Select LAN module. Available when `network: ethernet`     | `LAN8720`               | No       |
| `ip_mode`       | How you want to set IP address                            | `dhcp`                  | No       |
| `ip_address`    | Set ESP32 address IP. Available when `ip_mode: static`    | None                    | Yes      |
| `gateway`       | Set gateway address IP. Available when `ip_mode: static`  | None                    | Yes      |
| `subnet`        | Set subnet address IP. Available when `ip_mode: static`   | `255.255.255.0`         | No       |
| `dns1`          | Set DNS 1 address IP. Available when `ip_mode: static`    | Copy value of `gateway` | No       |
| `dns2`          | Set DNS 2 address IP. Available when `ip_mode: static`    | `0.0.0.0`               | No       |


### Inverter Configuration

| Parameter                                 | Description                                         | Default                  | Required | Supported Inverters |
|-------------------------------------------|-----------------------------------------------------|--------------------------|----------|---------------------|
| `broke_connection_mode_delay`                         | Delay before activating safe mode when disconnected | `600s`                   | No       | All (1P/3P)         |
| `default_maximum_battery_charge_current`  | Maximum battery charge current in safe mode         | depends on inverter type | No       | All (1P/3P)         |
| `default_max_sell_power`                  | Maximum power export in safe mode                   | depends on inverter type | No       | All (1P/3P)         |
| `default_system_work_mode`                | System work mode in safe mode                       | `"Zero Export To Load"`  | No       | All (1P/3P)         |
| `default_solar_sell`                      | Solar selling state in safe mode                    | `"on"`                   | No       | All (1P/3P)         |
| `default_force_off_grid`                  | Force Off Grid switch state in safe mode            | `"off"`                  | No       | 3P only (LP/HP)     |
| `enable_sync_time`                        | Enable time synchronization with Home Assistant     | `false`                  | No       | 3P only (LP/HP)     |

## Default Hardware Configuration

### UART:
- **Pinout**: `GPIO04`(TX), `GPIO36`(RX)
- **Baud Rate**: `9600`
- **Board**: ESP32-DevKit v1 (configurable)
- **Flow Control**: Optional GPIO32 (optional)

### Ethernet
- **RMII**: 
    - **Pinout**: `GPIO23`(MDC), `GPIO18`(MDIO), `GPIO19`(TX0), `GPIO22`(TX1), `GPIO21`(TX_EN), `GPIO25`(RX0), `GPIO26`(RX1), `GPIO27`(CRS_DV/CRS)
    - **LAN modems**: `LAN8720`

## 🔄 Updates

The configuration automatically updates packages from this repository every 12 hours. To force an update:
1. In ESPHome dashboard, click "CLEAN BUILD FILES" on your device
2. Click "INSTALL" to rebuild with latest packages
