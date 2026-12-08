# Navien Water Heater Custom Integration
Control and monitor the state of Navien water heaters which are connected to the Navien cloud portal via a [NaviLink or NaviLink Lite](https://www.navieninc.com/accessories/navilink) control system.

> ⚠️ **WARNING: This code is in-development and may not be stable.**
> 
> This is a development fork of the Navien Water Heater integration. For the stable, production-ready version, please use the [original repository](https://github.com/nikshriv/hass_navien_water_heater) maintained by nikshriv.

This fork attempts to implement NWP500 support.

## Cloud connection recovery

The integration reconnects automatically, backing off from 15 seconds to 5 minutes and logging in again after every third failure in a row. A connection counts as lost when the cloud reports it offline, a request fails, or three polls in a row go unanswered. Each failure is logged as a warning starting `NaviLink gateway`. If setup can't connect, Home Assistant retries it.
