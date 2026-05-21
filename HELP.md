# MAPT_NAT_PI Script Usage Guide

This document describes the main scripts in the NAT Pi directory and how they are used to set up the MAP-T NAT Pi as described in the network topology.

## Main Setup Flow

1. **installer.sh**
   - Installs all required packages and dependencies for NAT Pi operation.
   - Must be run as root/sudo.
   - Usage: `sudo bash installer.sh`

2. **managed_services.sh**
   - Registers and starts the `app-pi` (Flask web UI) and `watchdog-br-pi` systemd services.
   - Usage: `bash managed_services.sh`

3. **generate_config.sh**
   - Detects interfaces, sets up IPv4/IPv6 subnets, and generates configuration for DHCP, RADVD, and netplan. Also applies the network configuration.
   - Usage: `bash generate_config.sh`

4. **scheduler_cron.sh**
   - Installs recurring cron jobs (at-boot config generation, service health check, IPv6 neighbour-table cleanup).
   - Usage: `bash scheduler_cron.sh`

## Other Scripts
- Helpers for interface detection, service management, and health checks (see script comments for details).

## Typical Setup Sequence
1. `bash installer.sh` — install all required packages (first time only; must run as root/sudo).
2. `bash managed_services.sh` — register and start app-pi and watchdog systemd services.
3. `bash generate_config.sh` — detect interfaces, generate config, and apply network configuration.
4. `bash scheduler_cron.sh` — install recurring cron jobs.
5. Use health check scripts as needed to monitor and maintain the setup.

> **Important:** The `enx` (USB-to-Ethernet) LAN interface must be **physically connected to the BR Pi** before running the setup scripts so that the interface comes up and IP delegation works correctly.

## Configuration Note

In `config_ui.json`, the `mac` field for each device must be set to the WAN (erouter0) MAC address of the CPE device that is connected to the BR Pi LAN interface. This is required for correct DHCPv6 reservation and MAP-T mapping.

## Cronjob Automation

The `scheduler_cron.sh` script manages recurring tasks using cron. It ensures the following jobs are present in the crontab:

- `@reboot (sleep 110; /bin/bash $SCRIPT_DIR/generate_config.sh) >> $SCRIPT_DIR/zboot_logs.log 2>&1`
   - Runs `generate_config.sh` at boot after a delay, logging output.
- `* * * * * /bin/bash $SCRIPT_DIR/clean_ip6_neigh.sh`
   - Cleans IPv6 neighbor table every minute.
- `*/15 * * * * /bin/bash $SCRIPT_DIR/service_health_check.sh >> $SCRIPT_DIR/zboot_logs.log 2>&1`
   - Runs service health check every 15 minutes, logging output.

To apply or update these cronjobs, run:

      bash scheduler_cron.sh

This will update the crontab for the current user and ensure all required jobs are present.
