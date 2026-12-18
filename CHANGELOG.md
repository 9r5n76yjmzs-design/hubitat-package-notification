# Package Notification - Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-16
App 0.1.0, first release. Tested on a hub with the UniFi Protect Hubitat doorbell driver and Doorbell Display 0.2.0: packages are detected and Doorbell Display shows the door.

### Added
- An extension to the Doorbell Display app. When the chosen UniFi Protect Doorbell reports a package (button 2 pushed), the app runs Push with button 1 on that doorbell, so Doorbell Display shows the door for a package as it does for a ring.
