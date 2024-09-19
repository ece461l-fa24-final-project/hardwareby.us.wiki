# Team Members
Andrew Britt
Joss Bonner
Isaac Nudelman
Simon Yarmo
Alec Henderson

# Collaboration
Github Discussions/Wikis and texting.

# Sprint Cadence
1 week

# Implementation Methodology
Agile

# Toolchain
React frontend, [Gleam](https://gleam.run) + [Wisp](https://gleam-wisp.github.io/wisp/) + Sqlite backend.
Deployed on an Oracle A1 server.

# High Level Sketch
```mermaid
flowchart TD
    Start --> A
    A[Login View] -->|auth token|B[Projects View]
    A <--> Auth[(Auth)]
    A <--> C[Signup Dialog]
    C --> CreateUser[(Create user)]
    B <--> D[New Project Dialog]
    D --> CreateProject[(Create Project)]
    B -->|projectid & auth token|E[Project View]
    F[(Hardware Capacity)] --> E
    G[(Hardware Availability)] --> E
    E <--> H[(Hardware Check In/Out)]
```