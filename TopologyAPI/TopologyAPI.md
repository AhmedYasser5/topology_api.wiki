It uses [`class Topology`](http://github.com/AhmedYasser5/topology_api/wiki/Topology) and [`class Device`](http://github.com/AhmedYasser5/topology_api/wiki/Device) to deal with JSON files that contain topologies.

The topologies should be represented in JSON files with the following conditions satisfied:
  1. `id` or `type` should be at the top of the topology or device.
  1. Every topology and device has an `id`.
  1. The device will definitely have a `type`. It can be mentioned first, or after `id`.
  1. Topologies do not have any type, properties, or netlists.
  1. Only one topology is represented per a single JSON file.

Queries in the class are done in constant time because of the use of hashes.
Topologies having the same `id` cannot be read together.
