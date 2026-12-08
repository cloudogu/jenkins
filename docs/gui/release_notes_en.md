# Release Notes

Below you will find the release notes for the Jenkins Dogu.

Technical details on a release can be found in the corresponding [Changelog](https://docs.cloudogu.com/en/ecosystem/operations-manual/dogus/jenkins/changelog).

## [Unreleased]
### Changed
- On startup, the default plugins Subversion, Pipeline: Groovy and Script Security are updated automatically if their installed version is vulnerable. Jenkins restarts once afterwards.
  - The update requires access to the Jenkins update center.

### Security
- Fix vulnerability [CVE-2026-136834](https://nvd.nist.gov/vuln/detail/CVE-2026-136834) (Pipeline: Groovy Plugin)
- Fix vulnerability [CVE-2026-136835](https://nvd.nist.gov/vuln/detail/CVE-2026-136835) (Script Security Plugin)
- Fix vulnerability [CVE-2026-136838](https://nvd.nist.gov/vuln/detail/CVE-2026-136838) ([CVE-2026-136839](https://nvd.nist.gov/vuln/detail/CVE-2026-136839)) (Subversion Plugin)

## [v2.580.3-1] - 2026-12-08
### Changed
- Update Jenkins to v2.580.3

### Security
- Fix vulnerabilities from the [Jenkins Security Advisory 2026-10-28](https://www.jenkins.io/security/advisory/2026-10-28/)

## [v2.580.1-3] - 2026-11-19
### Changed
- The additional JDKs for builds have been updated to v11.0.33.1, v17.0.21.1 and v25.0.5.1

### Security
- Fix vulnerability [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) (Java4Shell)

## [v2.580.1-2] - 2026-10-20
### Added
- When Kubernetes pods are used as build pods in Jenkins and a global proxy is configured in CES,
  the proxy URL is made available in the build pods via the HTTP_PROXY and HTTPS_PROXY environment variables.
  - Proxies with authentication are not supported

## [v2.580.1-1] - 2026-10-12
### Changed
- Update Jenkins to v2.580.1

## [v2.568.3-2] - 2026-10-05
### Fixed
- Java 21 is used as the default java version inside the container again.

## [v2.568.3-1] - 2026-09-22
### Changed
- Update Jenkins to v2.568.3

### Security
- Fix vulnerability [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [v2.568.2-2] - 2026-09-02
### Changed
- The documentation of old version was removed. References to Classic CES were replaced by MN CES.

## [v2.568.2-1] - 2026-08-11
### Changed
* Upgrade Jenkins to 2.568.2

### [Security](https://www.jenkins.io/security/advisory/2026-08-05/)
- Fix [CVE-2026-70426](https://nvd.nist.gov/vuln/detail/CVE-2026-70426)
- Fix [CVE-2026-70427](https://nvd.nist.gov/vuln/detail/CVE-2026-70427)
- Fix [CVE-2026-70428](https://nvd.nist.gov/vuln/detail/CVE-2026-70428)
- Fix [CVE-2026-70429](https://nvd.nist.gov/vuln/detail/CVE-2026-70429)
- Fix [CVE-2026-70430](https://nvd.nist.gov/vuln/detail/CVE-2026-70430)

## [v2.555.3-3] - 2026-08-05
### Fixed
- Java 21 is used as the default java version again.

## [v2.555.3-2] - 2026-07-16
### Changed
- Only technical changes were made in this Dogu. For more details, see the changelog.

## [v2.555.3-1] - 2026-07-06
### Changed
- Upgrade Jenkins to v2.555.3

## [v2.555.1-3] - 2026-06-08
### Changed
* Persistent storage of pod templates in the Kubernetes plugin
* Updated OpenJDK 11 for tooling to version 11.0.31_p11-r0
* Updated OpenJDK 17 for tooling to version 17.0.19_p10-r0
* Updated OpenJDK 25 for tooling to version 25.0.3_p9-r1

## [v2.555.1-1] - 2026-04-23
### Changed
- Upgrade Jenkins to v2.555.1
### Security
- Vulnerability fixed: [CVE-2026-22732](https://nvd.nist.gov/vuln/detail/CVE-2026-22732)

## [v2.541.3-1] - 2026-03-26
### Changed
- Upgrade Jenkins to v2.541.3
### Security
- Vulnerability fixed: [CVE-2026-33001](https://avd.aquasec.com/nvd/cve-2026-33001/)

## [v2.528.3-9] - 2026-03-12
### Added
* [#263] A configuration option `agent_kubernetes_docker_image` has been added.
This configuration allows the container image of the agent pods in Kubernetes to be overwritten.
If it is not set, the default image of the Kubernetes plugin is used.

## [v2.528.3-8] - 2026-02-17
### Changed
* [#261] Update Java base-image to `21.0.10-4`

## [v2.528.3-7] - 2026-02-13
### Changed
* [#259] Update Java base-image to `21.0.10-3`
### Security
* [#259] CVE fixed [cve-2025-68121](https://nvd.nist.gov/vuln/detail/cve-2025-68121)

## [v2.528.3-6] - 2026-02-06
### Changed
* Update Java base-image to `21.0.10-2`
* Update OpenJDK 17 tooling to version `17.0.18_p8-r0`
* Update OpenJDK 11 tooling to version `11.0.30_p7-r0`

### Security
* [#254] CVE fixed [cve-2026-24515](https://avd.aquasec.com/nvd/2026/cve-2026-24515/)

## [v2.528.3-5] - 2026-01-29
### Security
* [#252] CVE fixed [cve-2025-15467](https://avd.aquasec.com/nvd/2025/cve-2025-15467/)

## [v2.528.3-4] - 2026-01-21
### Added
* Integration for starting Jenkins agents on Kubernetes

## [v2.528.3-3] - 2026-01-15
### Changed
* Only technical changes were made to Dogu. Details are listed in the changelog.

## [v2.528.3-2] - 2026-01-13
### Changed
* Update Java base-image to `21.0.9-2`
* Add OpenJDK 17 tooling with version `17.0.17_p10-r0`
* Update OpenJDK 11 tooling to version `11.0.29_p7-r0`

## [v2.528.3-1] - 2025-12-12
### Changed
* The Dogu now provides the Jenkins version 2.528.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.528.3).
* Removal of the optional OpenJDK 17 version `17.0.17_p10`
* Updated the optional OpenJDK 11 to version`11.0.28_p6-r0`

## [v2.528.1-2] - 2025-11-06
### Changed
* Add the optional OpenJDK 17 in version `17.0.17_p10`
* Update the optional OpenJDK 11 to version `11.0.29_p7`

## [v2.528.1-1] - 2025-10-20
### Changed
* The Dogu now provides the Jenkins version 2.528.1. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.528.1).

## [v2.516.3-2] - 2025-10-14
### Changed
* Only technical changes were made in this Dogu. For more details, see the changelog.

## [v2.516.3-1] - 2025-09-19
### Changed
* The Dogu now provides the Jenkins version 2.516.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.516.3).

## [v2.516.2-1] - 2025-08-21
### Changed
* The Dogu now provides the Jenkins version 2.516.2. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.516.2).

## [v2.516.1-1] - 2025-08-04
### Changed
* The Dogu now provides the Jenkins version 2.516.1. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.516.1).

## [v2.504.3-2] - 2025-07-31
### Changed
* Project-based matrix access control is always applied when the Dogu is restarted.
  * If a different access control than the project matrix is defined in the Jenkins configuration, it will be restored upon a Dogu restart.
  * The admin group defined in the system is granted administrator rights in Jenkins.

## [v2.504.3-1] - 2025-07-01
### Changed
* The Dogu now provides the Jenkins version 2.504.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.504.3).

## [v2.504.2-1] - 2025-06-06
### Changed
* The Dogu now provides the Jenkins version 2.504.2. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.504.2/).

## [v2.504.1-1] - 2025-05-19
### Changed
* The Dogu now provides the Jenkins version 2.504.1. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog/2.504.1/).

## [v2.492.3-5] - 2025-04-24
### Changed
- Usage of memory and CPU was optimized for the Kubernetes Mutlinode environment.

## [v2.492.3-4] - 2025-04-15
### Added
* The dogu can handle proxy exclusions, configurable via global config `proxy/no_proxy_hosts`.

## [v2.492.3-3] - 2025-04-11
### Changed
* Additional loggers are now managed together in a unified configuration-entry
    * logging/additional_loggers: { "logger-path": "level"}

## [v2.492.3-2] - 2025-04-10 - Discontinued Release
### Changed
* Additional loggers are now managed together in a unified configuration-entry
  * logging/additional_loggers: { "logger-path": "level"}

## [v2.492.3-1] - 2025-04-10
### Changed
* The Dogu now provides the Jenkins version 2.492.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.492.3/).
### Security
- [Jenkins Security Advisory](https://www.jenkins.io/security/advisory/2025-04-02)
- Fix [CVE-2024-3622](https://nvd.nist.gov/vuln/detail/CVE-2024-3622) 
- Fix [CVE-2024-3623](https://nvd.nist.gov/vuln/detail/CVE-2024-3623) 
- Fix [CVE-2024-3624](https://nvd.nist.gov/vuln/detail/CVE-2024-3624)
- Fix [CVE-2024-3625](https://nvd.nist.gov/vuln/detail/CVE-2024-3625)
- Fix [CVE-2024-3626](https://nvd.nist.gov/vuln/detail/CVE-2024-3626)
- Fix [CVE-2024-3627](https://nvd.nist.gov/vuln/detail/CVE-2024-3627)

## [v2.492.2-1] - 2025-04-09
### Changed
* The Dogu now provides the Jenkins version 2.492.2. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.492.2/).

## [v2.492.1-0] - 2025-03-26
### Changed
* The Dogu now provides the Jenkins version 2.492.1. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.492.1/).

## [v2.479.3-2] - 2025-02-21
### Changed
* Default-Plugins can not be added to the blocklist
* Use OpenJDK 11.0.26-p4-r0 from Alpine for migrationscripts

## [v2.479.3-1] - 2025-02-04
* The Dogu now provides the Jenkins version 2.479.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.479.3/).
* Migration-script for upgrading CAS-Plugin to 1.7.0 before Jenkins-Service-Start

## [v2.479.2-2] - 2025-01-22
* The CAS-Plugin has to be at least version 1.7.0.

## [v2.479.2-1] - 2025-01-14
* The Dogu now provides the Jenkins version 2.479.2. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.479.2/).
* Update Maven-Installation to version 3.9.9

## [v2.462.3-3] - 2024-12-23
### Changed
* The internal makefiles have been updated to standardize the versioning of the release notes.
* A version check has been added for the CAS dogu, as Jenkins since version v2.462.3-1 needs the CAS dogu in version >=7.0.5.1-4 to create service accounts

## 2.462.3-2
* Fixed a bug where the entries from the Dogu configuration for updateSiteUrl were not applied to Jenkins.
* Fixed a bug where multiple entries for JDK 17 exists in the Jenkins tools.
* The OpenJDK11 version in Jenkins has been updated.

## 2.462.3-1
* The Dogu now provides the Jenkins version 2.462.3. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.462.3/).
* The Dogu is now capable to use port 50000 for inbound agent connections.
  * For further information on how to set this up see [TCP_agent_listener_port_en.md](../operations/TCP_agent_listener_port_en.md).

## 2.462.2-1
* The Dogu now provides the Jenkins version 2.462.2. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.462.2/).
* With /var/lib/jenkins/init.groovy.d/plugin-blocklist.json, the Dogu offers a block list for plugins in Jenkins.
    * Attempts to install plugins from the block list will result in an automatic removal after a restart
    * This list can also be maintained via the etcd-key blocked.plugins by passing a comma-separated list of PluginIds

## 2.452.4-2
* Relicense own code to AGPL-3-only

## 2.452.4-1
* The Dogu now provides the Jenkins version 2.452.4. You can find the Jenkins release notes [here](https://www.jenkins.io/changelog-stable/2.452.4/).
* The default JVM in Jenkins is now JDK17. JDK8 and JDK11 are still supported, for more information see [here](https://docs.cloudogu.com/en/ecosystem/operations-manual/dogus/jenkins/switch_openjdk_versions).
* The CVE [CVE-2024-43044](https://nvd.nist.gov/vuln/detail/CVE-2024-43044) will be fixed with this update.

### Breaking Changes
* By upgrading to JDK17, the build nodes (agents) must also be updated to JDK17. Further information can be found [here](https://www.jenkins.io/doc/book/platform-information/upgrade-java-to-17/#jvm-version-on-agents).
* JDK8 is no longer supported by the Jenkins Dogu. This means that projects with Java version 8 can no longer be built on the Jenkins Dogu itself. Please use dedicated build nodes (agents) if you want to continue using Java version 8.

## 2.452.2-2
* Fix of critical CVE-2024-41110 in library dependencies. This vulnerability could not be actively exploited, though.

## 2.452.2-1

* The Dogu now offers the Jenkins version 2.452.2. The Jenkins release notes can be found [here](https://www.jenkins.io/changelog/#v2.452).
* The CVE [CVE-2023-48795](https://www.jenkins.io/security/advisory/2024-04-17/) will be fixed with the update

## 2.440.2-1

* The Dogu now offers the Jenkins version 2.440.2. The release notes of Jenkins can be found [here](https://www.jenkins.io/changelog/#v2.440).
