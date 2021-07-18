## Zone Player
Sonos is a multi-room audio system, consisting of one or more zone players, smart speakers that connect to your home network.
Unlike a traditional speaker that requires a controller to send a music stream, a zone player actively connects to a music stream itself.
The controller is needed only to instruct the zone player, after which the zone player executes these instructions autonomously.
A Sonos controller is relatively dumb, configuring itself dynamically using the information provided by the zone player.

To see the capabilities of a zone player, use:
```
$ zp -H xx.xx.xx.xx info
```
where `xx.xx.xx.xx` is the IPv4 address of the zone player.

## Zone
Zone players are organised in **zones**, rooms with bonded smart speakers that act as one.
A zone consists of a single zone player, a stereo pair, or a home theatre with surround players, optionally expanded with a Sub.
A zone is controlled through its **master** zone player.
This is the only zone player in the zone that's visible in the Sonos app.
The other, hidden, zone players are **slaves** (stereo pair) or **satellites** (home theatre).
Typically the zone setup is static, and changes only when you rearrange your rooms, or acquire more zone players.
Technically, a Sonos Boost or Sonos Bridge is also a zone, but with a hidden master.

To see the topology of zones and zone players, use:
```
zp -H xx.xx.xx.xx topology
```

## Zone Group
Zones can be joined to form a zone group, rooms that play the same music synchronised.
The group is controlled by its **coordinator** (or rather: by the master zone player of the coordinator zone).
The coordinator connects to the music stream.
The members (or rather: the master zone players of the member zones) connect to the coordinator.
Unlike zones, the group setup is dynamic, and changes regularly.

To see the groups, look at the inappropriately named _Rooms_ view in the Sonos app.
Unlike the _Room Settings_, which actually shows the zones, the _Rooms_ view shows the zone groups.
Technically, a standalone zone is a zone group consisting of only a coordinator zone.

## Household
Zone players, zones, and zone groups belong to a Sonos **household**.
A household supports up to 32 zone players.
These zone players form a mesh network, op top of your home network.
The configuration of music sources (library and services) and favourites is synced over all zone players in the household.
All zone players in a household need to be on the same firmware version.

Zone players can only be organised into stereo pairs or home theatre setups with other zone players from the same household; all zone players in the same zone belong to the same household.
Zones can only be grouped with other zones from the same household; all zones in a zone group belong to the same household.

The Sonos app connects to one household at a time.
Since the topology, music sources, and favourites are synced across all zone players in a household, the app randomly picks an **associated** zone player to report these.



## Universal Plug and Play
### Discovery
Technically, a zone player follows the Universal Plug and Play protocol.

To search for zone players, use:
```
$ npx upnp -z
```
To monitor zone player device announcements, use:
```
$ npx upnp -dz
```

### Device Description
Each zone player implements a web server on port 1400.
This web server is used to control the zone player and to document its API.

The UPnP device announcement contains a link to the device description, in `/xml/device_description.xml`, which lists the devices and services the zone player provides.
Each zone player provides up to three devices: a `ZonePlayer`, a `MediaServer`, and a `MediaRenderer`.
The `MediaRenderer` handles connecting to and playing music streams.
The `MediaServer` provides a directory of available music streams, like your music library and favourites.
The `ZonePlayer` handles the interaction with other zone players, setting up music services, and alarms.

To view the device description, translated to JSON, use:
```
$ zp -H xx.xx.xx.xx description
```

### Services
Each device provides a number of services, described in the corresponding service control point definition (SCDP), in `/xml/`_service_`1.xml`.
Each service provides a control endpoint, `/`_device_`/`_service_`/Control` for sending SOAP actions, and an event subscription endpoint, `/`_device_`/`_service_`/Event` for subscribing to event notifications.
A controller needs to provide a web server to receive these event notifications.

To view the device description including the service control point definitions, translated to JSON, use:
```
$ zp -H xx.xx.xx.xx description -S
```

Like the Sonos app, `homebridge-zp` subscribes to the zone players, to show real-time updates of the zone player state.
It uses the following services:

Device          | Service                 | Used for
--------------- | ----------------------- | --------
`ZonePlayer`    | `AlarmClock`            | Managing alarms.
`ZonePlayer`    | `DeviceProperties`      | Managing LED and physical button lock state.
`ZonePlayer`    | `GroupManagement`       | Discovering zone groups.
`ZonePlayer`    | `ZoneGroupTopology`     | Discovering the topology (stereo pairs, home theatre setups).
`MediaRenderer` | `AVTransport`           | Controlling the input per zone group, including joining/leaving groups.
`MediaRenderer` | `GroupRenderingControl` | Controlling volume per zone group.
`MediaRenderer` | `RenderingControl`      | Controlling volume and equaliser settings per zone.
`MediaServer`   | `ContentDirectory`      | Discovering Sonos favourites.
 
To see which services by which zone players `homebridge-zp` has subscribed to, look for a line in the Homebridge log:
```
[7/30/2019, 5:36:51 PM] [ZP] listening on http://192.168.xx.xx:57532/notify
```
and open that URL in your web browser.

To see which SOAP actions `homebridge-zp` sends to each zone player, and which events it receives, run Homebridge with debugging enabled (`homebridge -D`).

To see the payload, translated to JSON, of the SOAP actions issued by `homebridge-zp` or by `zp`, set the `DEBUG` environment variable to `ZpClient:request:*`.
To see the the payload in the original XML, set `DEBUG` to `ZpClient:http:*`.
 
To monitor the events a zone player issues, run:
```
$ zp -H xx.xx.xx.xx eventlog
```
