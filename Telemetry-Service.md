votelib includes routines for reporting telemetry data to a remote telemetry service.

The telemetry service accepts telemetry data from votelib and stores it in a remote datastore. Usage data is synchronously reported from votelib after any voting method is used. Data consistency is maintained at the datastore-level and is not a concern of the service, aside from using transactions where applicable.

It is:
* self-contained: the service is released and deployed via container to a remote Docker container runtime instance.
* lightweight: the service exposes an HTTP API for to facilitate telemetry reporting.
* implementation-independent: the telemetry database is operated independently of the telemetry service and is specified through service configuration, not hardcoded.
* independently deployable: releasing and deploying the service via container allows flexibility in how and where we deploy the service.
* business-oriented: telemetry allows us to understand usage patterns of votelib, which allows us to make intelligent improvements.

![](https://www.planttext.com/api/plantuml/img/RP5DQyCm38Rl-XN2zzosomwZq37OOL3MZxiRgwcPOmrP2OpI_rx7IHCwfeCHhwH7h_0ggHNjsW2GldtyiM9R5AhLnYOGNW1p27VHhLaY2Ju_mHN0rig2-qG2IxFfMIduevd6Jfb5kAD0BQdyZXe7bodcmEfZWv-aPtR9e4tOZlaqF4JD8MIwvvZmVRFR_5lu-3eK_JhugWDt3jVb7JcHNNOscy0jIKzI5ixYLlhIwwpQeqs4RrCo88SZiNh5wJYuswoojjosB7ZGCnbVqEoJRQZW3JpKAl7DMVF4lF6UO1Nef7zO02kABl_M3G00)

# Endpoints

Service address: `143.244.222.9`

## POST /record
Records a single usage of votelib.

**Authentication**: None

**Parameters**:
* method (string): voting method used
* size (int): size of the dataset
* duration_ms (int): computation duration in milliseconds

**Codes**:
* 200: usage data recorded successfully
* 400: request was malformed or invalid
* 405: invalid HTTP method, be sure to use POST

## GET /data

Returns a JSON object of usage data.

**Authentication**: Required

## GET /drop
Deletes all telemetry data.

**Authentication**: Required


# Diagram definition

```
@startuml

skinparam rectangle {
    roundCorner 54
}

actor User
rectangle "votelib" {
    frame Telemetry
    folder "Voting Methods" as methods {
        collections FPTP
        collections IRV
    }
}

cloud Cloud {
    node "Telemetry Server" as TelemetrySrv
    database Database
}

User -> votelib
methods --> Telemetry
Telemetry --> TelemetrySrv : "Usage data"
TelemetrySrv -right-> Database
Database -left-> TelemetrySrv

@enduml
```