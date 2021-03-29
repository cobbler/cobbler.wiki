# 3.x.x

## 3.3.0

- More automation (CI, AUTHORS file, changelog, etc.) (WIP: [#2599](https://github.com/cobbler/cobbler/pull/2599))
- New Cobbler checks
- Write a tool which reads, modifies and then generates the `signatures.json` file (WIP: [libcobblersignatures](https://github.com/cobbler/libcobblersignatures))
- Remove the Django web interface (done with [#2434](https://github.com/cobbler/cobbler/pull/2434))
- Remove TFTP daemon (done with [#2512](https://github.com/cobbler/cobbler/pull/2512))
- Add UEFI support (WIP: [#2416](https://github.com/cobbler/cobbler/pull/2416))
- Enable more tests to have a higher test coverage
- Fix the documentation (Wiki for developers, cobbler.github.io for admins with guides, manual for using cobbler at readthedocs with explanation of the main concepts)

Related to this release:

- Give Koan some time and improve it related to tech-debt

# 4.x.x
## 4.0.0

- Remove all 2.x.x compatibility code
- Offer the same functionality over a restful-JSON-API as with XMLRPC
- Remove the XMLRPC API
- Create a seperate webinterface with Angular with the new API
- Rip out the CLI-client and make it independent of the main cobbler-server.

# Future TODOs

- Add the pulp integration