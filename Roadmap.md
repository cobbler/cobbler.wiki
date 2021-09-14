# 3.x.x

## [3.3.0](https://github.com/cobbler/cobbler/projects/4)

- ~Replace mkgrub.sh script (done with [#2739](https://github.com/cobbler/cobbler/pull/2739))~
- ~Migration scripts to update Cobbler more easily (done [#2747](https://github.com/cobbler/cobbler/pull/2747))~
- ~More automation (CI, changelog, etc.) (done with [#2599](https://github.com/cobbler/cobbler/pull/2599))~
- ~Remove the Django web interface (done with [#2434](https://github.com/cobbler/cobbler/pull/2434))~
- ~Remove TFTP daemon (done with [#2512](https://github.com/cobbler/cobbler/pull/2512))~
- ~Improved sync with DHCP/DNS/systems only (done with [#2601](https://github.com/cobbler/cobbler/pull/2601), [#2615](https://github.com/cobbler/cobbler/pull/2615), [#2610](https://github.com/cobbler/cobbler/pull/2610))~
- ~Multi level boot menu (done with [#2575](https://github.com/cobbler/cobbler/pull/2575))~
- ~Add (initial) DHCPv6 support (done with [#2539](https://github.com/cobbler/cobbler/pull/2539))~
- ~Pre-work for our code cleanup with 3.4.0 (done with [2433](https://github.com/cobbler/cobbler/pull/2433))~

## [3.3.1](https://github.com/cobbler/cobbler/projects/15)

- Add UEFI support (WIP: [#2416](https://github.com/cobbler/cobbler/pull/2416))
- Code cleanup ([#2624](https://github.com/cobbler/cobbler/issues/2624), [#2593](https://github.com/cobbler/cobbler/issues/2593) , [#2574](https://github.com/cobbler/cobbler/issues/2574))

## [3.4.0](https://github.com/cobbler/cobbler/projects/3)
- Include the new [web interface](https://github.com/cobbler/cobbler-web)
- Write a tool which reads, modifies and then generates the `signatures.json` file (WIP: [libcobblersignatures](https://github.com/cobbler/libcobblersignatures))
- New/improved Cobbler checks (`cobbler check`)
- Fix the documentation (Wiki for developers, cobbler.github.io for admins with guides, manual for using cobbler at readthedocs with explanation of the main concepts)
- Enable more tests to have a higher test coverage

## [3.5.0](https://github.com/cobbler/cobbler/projects/17)
- Give Koan some time and improve it related to tech-debt

# 4.x.x
## [4.0.0](https://github.com/cobbler/cobbler/projects/5)

- Remove all 2.x.x compatibility code
- Offer the same functionality over a restful-JSON-API as with XMLRPC
- Remove the XMLRPC API --> has to be discussed with SUMA
- Create a seperate webinterface with Angular with the new API
- Rip out the CLI-client and make it independent of the main cobbler-server.

# Future TODOs

- Define which distributions we officially support
- Create a prebuilt container for testing/development
- Write a migration script for upgrades (modules.conf, settings.yaml and getter/setter changes in the different versions)
- Add the pulp integration