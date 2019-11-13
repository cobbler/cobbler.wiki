As a project owner I propose the following long-term-roadmap for the cobbler-project:

# 3.x.x

## 3.1.0

- Bugfixes
- Cross-Distro-Specfile
- Fix the documentation (Wiki for developers, cobbler.github.io for admins with guides, manual for using cobbler at readthedocs with explanation of the main concepts)

## 3.2.0 

- Write a tool which reads, modifies and then generates the `signatures.json` file.
- Add the pulp integration
- Enable more tests to have a higher test coverage

## 3.3.0

- Get rid of the future and past compatibility layer

## 3.4.0

- Rip cobbler-web out of the main package

## 3.5.0

- Give Koan some time and improve it

## 3.6.0

- Rip out the cli-client and make it independent of the main cobbler-server.

# 4.0.0

- Remove all 2.x.x compatibility code
- Offer the same functionality over a restful-json-api as with xmlrpc
- Develop possible new apis only via the new one or for both
- Rework the web-interface completely to make it look modern