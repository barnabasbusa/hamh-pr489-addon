# Tesla Fleet Telemetry

Runs Tesla's official [fleet-telemetry](https://github.com/teslamotors/fleet-telemetry) receiver
as a Home Assistant add-on. Vehicles stream data over mTLS to port 4443; records are published
to MQTT (`tesla/<VIN>/v/<field>`).

Expects `/share/tesla-telemetry/config.json` plus the server certificate and key referenced in it.
No secrets are stored in this repository.
