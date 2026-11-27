# Future TODOs

- Define which distributions we officially support (packages are currently built and tested for openSUSE Tumbleweed, openSUSE Leap 16, Fedora 43, Rocky Linux 10 and Debian 13)
- Decide about the future of the XML-RPC API --> has to be discussed with SUMA
- Add the pulp integration

# 5.x.x

## 5.0.0

- Rewrite the server in Go (decided in favour of Go instead of Rust)
- Offer a restful-JSON-API (moved from 4.0.0)
- Store the data in a relational database instead of JSON files
- Proper Kubernetes support

# 4.x.x

## Next 4.x.x releases

- Bugfixes
- Automatically mount ISO images ([#2789](https://github.com/cobbler/cobbler/issues/2789))

## [4.0.0](https://github.com/cobbler/cobbler/releases/tag/v4.0.0)

Released on 2026-11-27. The planned 3.4.0 release was renamed to 4.0.0 due to its many breaking changes, and the work planned for 3.5.0 was included as well.

- Include the new [web interface](https://github.com/cobbler/cobbler-web): A separate Angular application that is released independently and uses the XML-RPC API
- Manage the `signatures.json` file with [libcobblersignatures](https://github.com/cobbler/libcobblersignatures), Cobbler no longer bundles its own copy of the file
- Rip out the CLI-client and make it independent of the main cobbler-server: [cobbler-cli](https://github.com/cobbler/cli) based on [cobblerclient](https://github.com/cobbler/cobblerclient)
- Code cleanup: UIDs as primary keys, dedicated network interface and template items, refactored item base class, split autoinstall generators and refactored kernel command line
- Give [Koan](https://github.com/cobbler/koan) some time: First releases in five years, a lot more tests, requires Cobbler 4.0.0
- Prebuilt containers on the GitHub Container Registry and [Helm charts](https://github.com/cobbler/charts)
- Automatic settings migration for upgrades (`modules.conf` is now part of `settings.yaml`), also available via `cobbler-settings migrate`
- Fix the documentation: Overhauled manual at readthedocs and deployment guides on cobbler.github.io
- Higher test coverage and a benchmark CI
- A few new and improved Cobbler checks (`cobbler check`)
- Support for Agama and for Ubuntu via cloud-init
- Remove the built-in configuration management
- Require Python 3.11 or newer

Not done in 4.0.0:

- The 2.x.x compatibility code is still present, so 2.x.x installations can still be migrated
- The restful-JSON-API moved to 5.0.0
- The XML-RPC API was not removed

# 3.x.x

## 3.3.11

- Bugfixes that are already present on the `release33` branch

## 3.2.4

- Last release of the 3.2.x series
