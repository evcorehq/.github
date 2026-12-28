<div align="center">

# EVCore

**Open source building blocks for electric vehicle charging.**

Engines, tools and libraries for OCPP and OCPI, written from the specification.

![OCPP 1.6, 2.0.1 and 2.1](https://img.shields.io/badge/OCPP-1.6%20%7C%202.0.1%20%7C%202.1-2ea44f)
![OCPI 2.3.0](https://img.shields.io/badge/OCPI-2.3.0-0969da)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

[OCTANE](#octane-test-your-csms) ·
[OCPP engine](#ocpp-engine-build-your-csms-on-it) ·
[OCPP proxy](#ocpp-proxy-one-station-several-systems) ·
[EVCore](#evcore-all-in-one-package) ·
[OCPI](#ocpi-connect-to-other-networks) ·
[Go libraries](#go-libraries)

</div>

A charging station speaks **OCPP** to the system that manages it, the CSMS. That
system speaks **OCPI** to other charging networks, so that drivers can charge
anywhere. We build the software for both, in small pieces. Run them together, or
take only the one you need.

> [!WARNING]
> **Everything here except [OCTANE](#octane-test-your-csms) is still in
> development, and everything can change:** the APIs, the settings, the data
> formats and the names. Try it, read it and tell us what you think, but do not
> build your production on it yet. OCTANE is ready to use today.

## What do you want to do?

| I want to | Use |
| --- | --- |
| Test my CSMS against the OCPP specification | [**octane**](https://github.com/evcorehq/octane) |
| Build a CSMS and not write the OCPP part | [**ocpp**](https://github.com/evcorehq/ocpp) |
| Connect one station to several systems | [**ocpp-proxy**](https://github.com/evcorehq/ocpp-proxy) |
| Run my own charging stations | [**evcore**](https://github.com/evcorehq/evcore) |
| Simulate stations that behave like real ones | [**virtual-evse**](https://github.com/evcorehq/virtual-evse) |
| Read and write OCPP or OCPI messages in Go | [**the libraries**](#go-libraries) |
| Read the OCPP specification as a web page | [**ocpp.md**](https://aasanchez.github.io/ocpp.md/) |

## How it fits together

```mermaid
flowchart TB
    octane["OCTANE<br/>tests the CSMS side"]
    stations["Charging stations<br/>or virtual-evse"]
    proxy["ocpp-proxy<br/>(optional)"]
    others["Support, monitoring<br/>and other systems"]
    engine["OCPP engine<br/>ocpp-gateway and ocpp"]
    csms["CSMS<br/>evcore, or yours"]
    ocpi["OCPI engine<br/>(in progress)"]
    networks["Other charging<br/>networks"]

    stations <-->|OCPP| proxy
    proxy <-->|OCPP| engine
    proxy <-->|OCPP| others
    octane -->|OCPP| engine
    engine <-->|gRPC| csms
    csms <-.-> ocpi
    ocpi <-.->|OCPI| networks
```

## OCTANE: test your CSMS

[octane](https://github.com/evcorehq/octane) plays the charging station. It
connects to your CSMS, runs test stories, and names the requirement that each
wrong answer breaks. Your CSMS needs no change and no test code.

[![The OCTANE terminal interface runs two stories and shows an OCPP message](https://raw.githubusercontent.com/evcorehq/octane/main/docs/assets/tui.gif)](https://evcorehq.github.io/octane/)

- 401 stories for OCPP 1.6, 2.0.1 and 2.1. Each one cites the specification.
- A score from 0 to 1000, and reports in JSON, JUnit, HTML and more.
- A command line, a terminal interface and a GitHub Action.
- [Ready adapters](https://github.com/evcorehq/octane-adapters) for CitrineOS,
  Codetics OCPP, EVtivity and SteVe, and an SDK to write your own.

**[Read the guide](https://evcorehq.github.io/octane/)**

## OCPP engine: build your CSMS on it

[ocpp](https://github.com/evcorehq/ocpp) does the whole CSMS side of OCPP 1.6,
2.0.1 and 2.1, and nothing else. It keeps the connections, the sessions and the
state of the stations. Your CSMS makes the business decisions, such as who may
charge, and talks to the engine over gRPC, in any language.

We test the engine with OCTANE against the certification test cases for a CSMS:

| OCPP version | Test cases passed | Evidence |
| --- | --- | --- |
| 1.6 | 72 of 72 | [Map](https://github.com/evcorehq/ocpp-conformance/blob/main/certification.md) |
| 2.0.1 | 231 of 231, in four profiles | [Map](https://github.com/evcorehq/ocpp-conformance/blob/main/certification-ocpp-2.0.1.md) |
| 2.1 | 314 of 314, in six profiles | [Map](https://github.com/evcorehq/ocpp-conformance/blob/main/certification-ocpp-2.1.md) |

These are our own results for the latest code, not a certificate. Only the Open
Charge Alliance certifies.

**[Start the engine with Docker](https://github.com/evcorehq/ocpp#quick-start)**, or
see a small CSMS built on it: [reference-csms](https://github.com/evcorehq/reference-csms).

## OCPP proxy: one station, several systems

[ocpp-proxy](https://github.com/evcorehq/ocpp-proxy) stands between your stations
and your CSMS, whichever CSMS you use. Other systems, such as support or
monitoring, get a copy of the messages and send only the commands that you allow.

When the main CSMS goes down, the proxy keeps the stations connected and drivers
can still charge with a card that it knows. When the CSMS is back, it gets the
messages that it missed.

**[Try it with two CSMSs](https://github.com/evcorehq/ocpp-proxy/tree/main/examples/two-csms)**

## EVCore: all in one package

[evcore](https://github.com/evcorehq/evcore) is one Linux package to run charging
stations: the OCPP engine, a CSMS with a web site and an API, user accounts, and
the database. It has no release yet. Today it serves OCPP 1.6 and 2.0.1. Tariffs,
OCPI and OCPP 2.1 come next.

**[See what is in the package](https://github.com/evcorehq/evcore#what-is-in-the-package)**

## OCPI: connect to other networks

The OCPI engine follows the same idea: a small core with only the modules that
OCPI requires. Every other module is a separate program, in any language, that
you connect with one line of configuration.

The engine does not run yet. These parts already have code to try:

- [ocpi-contract](https://github.com/evcorehq/ocpi-contract): how a module talks to
  the engine, and a tool that checks your module.
- [ocpi230types](https://github.com/evcorehq/ocpi230types) and
  [ocpi230http](https://github.com/evcorehq/ocpi230http): OCPI 2.3.0 in Go.

Follow the work in [ocpi](https://github.com/evcorehq/ocpi),
[ocpi-gateway](https://github.com/evcorehq/ocpi-gateway) and
[ocpi-sdk-go](https://github.com/evcorehq/ocpi-sdk-go).

## Go libraries

Each library covers one part of the specification. It checks every value against
the rules and returns an error that says what is wrong. The libraries are in
development too, also those with a version above v1.0.0, so pin the version that
you use.

| Protocol | Types | Messages | JSON or HTTP | CSMS side |
| --- | --- | --- | --- | --- |
| OCPP 1.6 | [ocpp16types](https://github.com/evcorehq/ocpp16types) | [ocpp16messages](https://github.com/evcorehq/ocpp16messages) | [ocpp16j](https://github.com/evcorehq/ocpp16j) | [ocpp16](https://github.com/evcorehq/ocpp16) |
| OCPP 2.0.1 | [ocpp201types](https://github.com/evcorehq/ocpp201types) | [ocpp201messages](https://github.com/evcorehq/ocpp201messages) | [ocpp201j](https://github.com/evcorehq/ocpp201j) | [ocpp201](https://github.com/evcorehq/ocpp201) |
| OCPP 2.1 | [ocpp21types](https://github.com/evcorehq/ocpp21types) | [ocpp21messages](https://github.com/evcorehq/ocpp21messages) | [ocpp21j](https://github.com/evcorehq/ocpp21j) | [ocpp21](https://github.com/evcorehq/ocpp21) |
| OCPI 2.3.0 | [ocpi230types](https://github.com/evcorehq/ocpi230types) | Planned | [ocpi230http](https://github.com/evcorehq/ocpi230http) | |

For the connection itself, see [ocppj-ws](https://github.com/evcorehq/ocppj-ws)
(WebSocket), [ocppcore](https://github.com/evcorehq/ocppcore) (sessions) and
[ocppsecurity](https://github.com/evcorehq/ocppsecurity) (security profiles).

## How we work

- **The specification decides.** We add no exceptions for one vendor.
- **Every piece works alone.** Use one library without the rest.
- **Tests are public.** So are the design decisions, in each repository.

## Join in

Did we read the specification wrong? Does your station or CSMS behave in another
way? Open an issue in the repository that it belongs to. Pull requests are welcome
too: each repository has its own guide.

<sub>EVCore is an independent project under the MIT license. It is not affiliated
with the Open Charge Alliance or the EVRoaming Foundation.</sub>
