FROM tesla/fleet-telemetry:v0.10.1
# Config, TLS cert/key and MQTT credentials live outside the image in /share/tesla-telemetry
USER root
CMD ["/fleet-telemetry", "-config", "/share/tesla-telemetry/config.json"]
