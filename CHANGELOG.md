# Jenkins Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- [#302] Enforce minimal versions of the default plugins subversion, workflow-cps and script-security on startup

### Security
- [#302] Fix [CVE-2026-136834](https://nvd.nist.gov/vuln/detail/CVE-2026-136834) (Pipeline: Groovy Plugin)
- [#302] Fix [CVE-2026-136835](https://nvd.nist.gov/vuln/detail/CVE-2026-136835) (Script Security Plugin)
- [#302] Fix [CVE-2026-136838](https://nvd.nist.gov/vuln/detail/CVE-2026-136838) ([CVE-2026-136839](https://nvd.nist.gov/vuln/detail/CVE-2026-136839)) (Subversion Plugin)

## [v2.580.3-1] - 2026-12-08
### Changed
- [#304] Update Jenkins to v2.580.3

### Security
- [#304] Fix [Jenkins Security Advisory 2026-10-28](https://www.jenkins.io/security/advisory/2026-10-28/)

## [v2.580.1-3] - 2026-11-19
### Changed
- [#300] Update java base image to v21.0.13-3
- [#300] Update additional JDKs to v11.0.33.1, v17.0.21.1 and v25.0.5.1

### Security
- [#300] Fix [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938)

## [v2.580.1-2] - 2026-10-20
### Added
- Kubernetes build pods integrate the global proxy configuration, if it is enabled

## [v2.580.1-1] - 2026-10-12
### Changed
- [#295] Update Jenkins to v2.580.1
- [#295] Update java base image to v21.0.12-3

### Security
- [#295] Fix [CVE-2026-60002](https://nvd.nist.gov/vuln/detail/CVE-2026-60002)

## [v2.568.3-2] - 2026-10-05
### Changed
- [#289] Update makefiles to v11.0.0

### Fixed
- [#290] Use java 21 as default java version (`/usr/bin/java`) instead of the newest installed version

## [v2.568.3-1] - 2026-09-22
### Changed
- [#287] Update Jenkins to v2.568.3
- [#287] Update java base image to v21.0.12-1

### Security
- [#287] Fix [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [v2.568.2-2] - 2026-09-02
### Added
- [#283] update docs for multinode

## [v2.568.2-1] - 2026-08-11
### Changed
- [#285] Update Jenkins to 2.568.2

### [Security](https://www.jenkins.io/security/advisory/2026-08-05/)
- Fix [CVE-2026-70426](https://nvd.nist.gov/vuln/detail/CVE-2026-70426)
- Fix [CVE-2026-70427](https://nvd.nist.gov/vuln/detail/CVE-2026-70427)
- Fix [CVE-2026-70428](https://nvd.nist.gov/vuln/detail/CVE-2026-70428)
- Fix [CVE-2026-70429](https://nvd.nist.gov/vuln/detail/CVE-2026-70429)
- Fix [CVE-2026-70430](https://nvd.nist.gov/vuln/detail/CVE-2026-70430)

## [v2.555.3-3] - 2026-08-05
### Fixed
- [#281] Use JAVA_HOME (currently java 21) as the default version for starting Jenkins instead of the newest version
- [#281] updated openjdk versions

## [v2.555.3-2] - 2026-07-16
### Fixed
- [#279] Remove JRE cacert symlink

## [v2.555.3-1] - 2026-07-06
### Changed
- [#273] Upgrade Jenkins to v2.555.3
- [#273] Upgrade Java base-image to v21.0.11-2

## [v2.555.1-3] - 2026-06-08
### Changed
- [#271] Update OpenJDK 11 for tooling to version `11.0.31_p11-r0`
- [#271] Update OpenJDK 17 for tooling to version `17.0.19_p10-r0`
- [#271] Update OpenJDK 25 for tooling to version `25.0.3_p9-r1`
### Fixed
- [#271] Do not recreate configuration object of kubernetes plugin
  - prevent wiping out configured pod-templates  


## [v2.555.1-1] - 2026-04-23
### Changed
- [#269] Upgrade Jenkins to v2.555.1
- [#269] Upgrade Java base image to v21.0.10-7
### Security
- [#269] Vulnerability fixed: [CVE-2026-22732](https://avd.aquasec.com/nvd/cve-2026-22732/)

## [v2.541.3-1] - 2026-03-26
### Changed
- [#265] Upgrade Jenkins to v2.541.3
- [#265] Upgrade Java base image to v21.0.10-6
### Security
- [#265] Vulnerability fixed: [CVE-2026-33001](https://avd.aquasec.com/nvd/cve-2026-33001/)

## [v2.528.3-9] - 2026-03-12
### Added
- [#263] Added configuration `agent_kubernetes_docker_image` to override the default container image used for Kubernetes agents.

## [v2.528.3-8] - 2026-02-17
### Changed
- Upgrade to java base image 21.0.10-4; #261

## [v2.528.3-7] - 2026-02-13
* [#254] Update Java base-image to `21.0.10-3`

## [v2.528.3-6] - 2026-02-06
### Changed
* [#254] Update Java base-image to `21.0.10-2`
* [#254] Update OpenJDK 17 tooling to version `17.0.18_p8-r0`
* [#254] Update OpenJDK 11 tooling to version `11.0.30_p7-r0`

### Security
* [#254] CVE fixed [cve-2026-24515](https://avd.aquasec.com/nvd/2026/cve-2026-24515/)

## [v2.528.3-5] - 2026-01-29
### Security
- [#252] CVE fixed: [cve-2025-15467](https://avd.aquasec.com/nvd/2025/cve-2025-15467/)

## [v2.528.3-4] - 2026-01-21
### Added
- [#241] Integration for Kubernetes-native Jenkins agents.

## [v2.528.3-3] - 2026-01-15
### Changed
- [#244] Localization and packet handling improvements

## [v2.528.3-2] - 2026-01-13
### Changed
- [#242] Update Java base-image to `21.0.9-2`
- [#242] Add OpenJDK 17 tooling with version `17.0.17_p10-r0`
- [#242] Update OpenJDK 11 tooling to version `11.0.29_p7-r0`

## [v2.528.3-1] - 2025-12-12
### Changed
- [#237] Update Jenkins to 2.528.3
- [#237] Revert Base Image to `17.0.13-1`
- [#237] Removed optional OpenJDK 17 to
- [#237] Reverted optional OpenJDK 11 to `11.0.28_p6-r0`

## [v2.528.1-2] - 2025-11-06
### Changed
- [#235] Add optional OpenJDK 17 version `17.0.17_p10`
- [#235] Update optional OpenJDK 11 to `11.0.29_p7`

## [v2.528.1-1] - 2025-10-20
### Changed 
- [#232] Update Jenkins to 2.528.1

## [v2.516.3-2] - 2025-10-14
### Changed
- Updated base image to `eclipse-temurin:21-jre-alpine-3.22` 
  * Java 17 -> Java 21
  * Alpine 3.20 -> Alpine 3.22
  
## [v2.516.3-1] - 2025-09-19
### Changed 
- [#228] Update Jenkins to 2.516.3

## [v2.516.2-1] - 2025-08-21
### Changed 
- [#226] Update Jenkins to 2.516.2

## [v2.516.1-1] - 2025-08-04
### Changed 
- [#223] Update Jenkins to 2.516.1

## [v2.504.3-2] - 2025-07-31
### Changed
- [#221] Always set project matrix strategy with default admin group if the configured strategy is no project matrix strategy
- [#221] Update OpenJDK11 migration fallback to 11.0.28_p6-r0

## [v2.504.3-1] - 2025-07-01
### Changed 
- [#219] Update Jenkins to 2.504.3
- [#219] pipe-build-lib (Jenkinsfile)

## [v2.504.2-1] - 2025-06-06
### Changed 
- [#217] Update Jenkins to 2.504.2
- [#217] Update Makefiles to 10.1.1
- [#217] Integrated Shared Pipeline (Jenkinsfile)

## [v2.504.1-1] - 2025-05-19
### Changed 
- Update Jenkins to 2.504.1

## [v2.492.3-5] - 2025-04-24
### Changed
- [#214] Set sensible resource requests and limits

## [v2.492.3-4] - 2025-04-15
### Added
- The init script `init010NORMproxyconfiguration.groovy` is able to read proxy exclusions.
To use this feature set a comma separated list e.g. `*.mydomain.com,example.com` in the global config under `proxy/no_proxy_hosts`.
Manually added excludes via the jenkins user interface will be merged.

## [v2.492.3-3] - 2025-04-11
### Changed
- use logging/additional_loggers as config key for additional jenkins loggers

## [v2.492.3-2] - 2025-04-10 - DISCONTINUED RELEASE
### Changed
- use logging/additional_loggers as config key for additional jenkins loggers

## [v2.492.3-1] - 2025-04-10
### Changed
- Update Jenkins to v2.492.3
### [Security](https://www.jenkins.io/security/advisory/2025-04-02)
- Fix [CVE-2024-3622](https://nvd.nist.gov/vuln/detail/CVE-2024-3622) 
- Fix [CVE-2024-3623](https://nvd.nist.gov/vuln/detail/CVE-2024-3623) 
- Fix [CVE-2024-3624](https://nvd.nist.gov/vuln/detail/CVE-2024-3624)
- Fix [CVE-2024-3625](https://nvd.nist.gov/vuln/detail/CVE-2024-3625)
- Fix [CVE-2024-3626](https://nvd.nist.gov/vuln/detail/CVE-2024-3626)
- Fix [CVE-2024-3627](https://nvd.nist.gov/vuln/detail/CVE-2024-3627)

## [v2.492.2-1] - 2025-04-09
### Changed
- Update Jenkins to 2.492.2
- Update ces-build-lib to 4.2.0
- Update dogu-build-lib to 3.1.0
- Update makefiles to 9.9.0

## [v2.492.1-0] - 2025-03-26
### Changed
- Upgrade Jenkins to 2.492.1
- Upgrade to latest ces-build-lib and dogu-build-lib

## [v2.479.3-2] - 2025-02-21
### Changed
* Default-Plugins can not be added to the blocklist
* Update OpenJDK11 migration fallback to 11.0.26_p4-r0

## [v2.479.3-1] - 2025-02-04
- Migrate CAS-Plugin from 1.6.3 to 1.7.0 when upgrading to Jenkins version 2.476.0 and higher
- Upgrade Jenkins to 2.479.3; #198

## [v2.479.2-2] - 2025-01-22
### Changed
- update cas-plugin to at least 1.7.0
- Upgrade Makefiles to 9.5.3

## [v2.479.2-1] - 2025-01-14
### Changed
- Upgrade Jenkins to 2.479.2; #183
- Upgrade to latest ces-build-lib and dogu-build-lib
- Update pipeline to new Trivy methods
- Upgrade Cypress to 13.16.1
- Upgrade Java base image to 17.0.13-1
- Upgrade Maven-Installation to 3.9.9

## [v2.462.3-3] - 2024-12-23
### Changed
- The internal makefiles have been updated to standardize the versioning of the release notes.

### Added
- Dependency version check for CAS, as version >=7.0.5.1-4 of CAS is required for service accounts with type cas

## [v2.462.3-2] - 2024-11-15
### Fixed
- Fix reading dogu config for key updateSiteUrl; #180
  - entries are now applied in Jenkins
- Fix multiple JDK 17 version in Jenkins tools; #182

### Changed
- Update OpenJDK11 version in Jenkins tools
- Remove plugin-blocklist.json as it can be configured directly via dogu config

## [v2.462.3-1] - 2024-10-23
### Changed
- Upgrade Jenkins to 2.462.3; #176
- Export port 50000 for inbound agent usage; #178
- Jenkins is no longer dependent on etcd and etcdctl, now can be managed fully with doguctl; #174

## [v2.462.2-1] - 2024-09-30
### Added
- Ability to Block-list plugins that should not be installed on the jenkins dogu
  - Block-listed plugins will be automatically removed when found to be installed on dogu start and restart

### Changed
- Upgrade Jenkins to 2.462.2; #171
- Upgrade ces-build-lib to version 2.4.0
- Upgrade dogu-build-lib to version 2.5.0

## [v2.452.4-2] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only

## [v2.452.4-1] - 2024-08-26
### Changed
- Upgrade Jenkins to 2.452.4
- Use OpenJDK 17 as default JVM (#161)
  - Update docs for "Building with custom OpenJDK versions"

### Removed
- OpenJDK 8 is no longer supported on jenkins controller node - please use dedicated agents to build legacy projects

### Security
- Fix CVE-2024-43044

## [v2.452.2-2] - 2024-08-15
### Changed
- [#166] Upgrade OpenJDK to 11.0.24-1
- Upgrade Alpine to 3.20.2-1
- The previous glibc compatibility layer was changed to Alpine's `gcompat` library
  - this change was made due to incompatibilities with the previous `sgerrand` glibc layer which is no more supported
    for newer Alpine versions

### Security
- [#166] close CVE-2024-41110

## [v2.452.2-1] - 2024-07-10
### Changed
- Upgrade Jenkins to 2.452.2; #164

## [v2.440.2-1] - 2024-03-25
### Changed
- Upgrade Jenkins to 2.440.2; #158

## [v2.426.3-2] - 2024-03-13
### Fixed
- System admin email address will be overwritten with default value (#156)

## [v2.426.3-1] - 2024-01-26
### Changed
- Upgrade Jenkins to 2.426.3; #154
  - Fix CVE-2024-23897
- Upgrade openjdk8 additional package to 8.392.08

## [v2.414.3-1] - 2023-10-23
### Changed
- Upgrade Jenkins to 2.414.3 (#151)
  - Fix CVE-2023-36478 and CVE-2023-44487

## [v2.414.2-1] - 2023-09-25
### Added
- Azure agent setup [documentation](docs/operations/azure_agents_en.md)

### Changed
- Update Jenkins to 2.414.2 (#149)
- Update makefiles to 8.4.0

## [v2.401.3-1] - 2023-07-31
### Added
- Allow the configuration of the log level for different loggers (#147)

### Changed
- Upgrade to Jenkins 2.401.3; #147

## [v2.401.2-1] - 2023-07-24

This release does not contain any changes! It just fixes the version after the upgrade to Jenkins 2.401.2.

## [v2.401.1-2] - 2023-07-20
### Changed
- Upgrade to Jenkins 2.401.2 (#144)
- Update dogu-build-lib to latest version to v2.2.0 (#144)

### Added
- Add possibility to configure additional java flags (#129)

## [v2.401.1-1] - 2023-07-10
### Changed
- Upgrade to Jenkins 2.401.1; #139
- Upgrade java base image to  11.0.19-1
- Upgrade ces-build-lib to 1.65.0
- Change dogu-build-lib-version to `v2.2.0`

## [v2.387.1-6] - 2023-06-27
### Added
- [#142] Configuration options for resource requirements
- [#142] Defaults for CPU and memory requests

## [v2.387.1-5] - 2023-06-05
### Changed
- Use java 11 instead of 17 because of plugin incompatibility; #137

## [v2.387.1-4] - 2023-05-30
### Fixed
- Add missing additional OpenJDK11 11.0.19_p7-r0; #135

## [v2.387.1-3] - 2023-05-26
### Change
- Upgraded to java base image 17.0.6-2; #133

## [v2.387.1-2] - 2023-05-08
### Added
- Add trivy scan in Jenkins pipeline

### Changed
- Upgrade to java base image 11.0.18-1
- Upgrade additional OpenJDK8 to 8.372.07-r0
- Upgrade glibc to 2.35-r1
- Upgrade ces-build-lib to 1.64.2
- Upgrade dogu-build-lib to 2.1.0

## [v2.387.1-1] - 2023-03-13
### Changed
- [#127] Upgrade Jenkins to `2.387.1`
- Upgrade `ces-build-lib` to `1.62.0`
- Upgrade `dogu-build-lib` to `v2.0.0`

## [v2.375.2-2] - 2023-02-17
### Changed
- Upgrade `M3` maven to 3.9.0; #125

## [v2.375.2-1] - 2023-01-17
### Changed
- Upgrade to Jenkins 2.375.2; #123
- Upgrade dogu-build-lib to v1.8.0; #120

## [v2.361.1-2] - 2022-10-12
### Changed
- [#119] Upgrade `dogu-build-lib` to version `1.7.0`.

### Fixed
- [#119] Fix script to create authentication strategy. This resolves the problem that no user could log into the dogu
   after changing the CES global admin group.

## [v2.361.1-1] - 2022-10-05
### Changed
- Upgrade to Jenkins 3.361.1 (#117)
- Upgrade additional OpenJDK8 to 8.345.01-r0
- Upgrade ces-build-lib to v1.56.0
- Upgrade makefiles to version 7.0.1

### Added
- Markdown link check in Jenkinsfile
- Bats stage in Jenkinsfile

## [v2.346.1-1] - 2022-06-27
### Changed
- Upgrade Jenkins to lts version 2.346.1 (#115)
  - This will fix CVE-2022-22950 and CVE-2022-22965 among other things (#110)
- Update openjdk8 version to 8.322.06-r0

## [v2.332.1-3] - 2022-04-21
### Fixed
- Fixed an issue that would break the jenkins startup scripts if the version of the matrix-auth plugin was below 3.0  #113

## [v2.332.1-2] - 2022-04-19
### Changed
- update initscript `init050CRITsetauthorization.groovy` to use the latest changes from the auth-matrix plugin (#111)

## [v2.332.1-1] - 2022-04-07
### Added
- Install pipeline-stage-view plugin on Dogu start

### Changed
- Upgrade to Jenkins 2.332.1 #106

## [v2.319.2-3] - 2022-04-05
### Changed
- Upgrade java base image to 11.0.14-3

### Fixed
- Upgrade zlib to fix CVE-2018-25032; #108

## [v2.319.2-2] - 2022-02-07
### Changed
- Update to OpenJDK 11.0.14 (Base image: [v11.0.14-1](https://github.com/cloudogu/java/releases/tag/v11.0.14-1))

## [v2.319.2-1] - 2022-01-14
### Changed
- Upgrade to Jenkins 2.319.2 #101
- Upgrade dogu-build-lib to 1.6.0

### Fixed
- Fix certificate creation for subversion at startup
- Patch JDK to 8.302.08-r1 to fix the jenkins build

## [v2.303.3-1] - 2021-11-10
### Changed
- Upgrade to Jenkins 2.303.3; #98
- Upgrade dogu.json format to v2
- Upgrade to dogu-integration-test-lib 1.0.0 and Cypress 8.7.0

## [v2.303.2-1] - 2021-10-07
### Changed
- Upgrade to Jenkins 2.303.2; #96

## [v2.289.2-2] - 2021-09-16
### Added
- Add support for additional SSL certificates to the Java truststore so that communication external services with self-signed certificates is no longer rejected (#94)
- Add support for additional SSL certificate to curl and subversion (#94)

### Changed
- Upgrade to Java base image 11.0.11-2

## [v2.289.2-1] - 2021-07-27
### Changed
- changed integrationTest framework to cypress/cucumber; #90
- Upgrade to Jenkins 2.289.2; #90

## [v2.277.4-2] - 2021-07-09
### Changed
- Configure cas plugin so that proxy tickets can be used #91

## [v2.277.4-1] - 2021-06-02
### Changed
- Upgrade to Jenkins 2.277.4; #88
- Upgrade glibc to 2.33
- Configure OpenJDK-11 tool in addition to OpenJDK-8

## [v2.277.3-2] - 2021-05-18
### Changed
- Upgrade `M3` maven to 3.8.1; #86

## [v2.277.3-1] - 2021-04-29
### Changed
- Upgrade to Jenkins 2.277.3 LTS; #84

## [v2.263.3-1] - 2021-02-01
### Changed
- Upgrade to Jenkins 2.263.3 LTS; #81

## [v2.263.2-1] - 2021-01-21
### Changed
- Upgrade to Jenkins 2.263.2 LTS; #79
- Update dogu-build-lib to `v1.1.1`
- Update zalenium-build-lib to `v2.1.0`
- Toggle video recording with build parameter (#76)

### Added
- Check if changelog has been extended on a Jenkins build for a pull request branch

## [v2.249.3-2] - 2020-12-14
### Added
- Ability to set memory limit via `cesapp edit-config`
- Ability to configure the `MaxRamPercentage` and `MinRamPercentage` for the Jenkins process inside the container via `cesapp edit-conf` (#74)

## [v2.249.3-1] - 2020-11-16
### Changed
- Upgrade to Jenkins 2.249.3 LTS; #72
- Upgrade java base image to 11.0.5-4
- If the CES admin group changes, the old admin group loses all permissions in Jenkins now

Attention! DO NOT change the CES global admin group and upgrade the dogu at the same time!
If you have changed the global admin group, restart the Jenkins dogu before upgrading it!

### Fixed
- The init090NORMmavenautoinstall.groovy script does no longer crash when the default `M3` maven installer has been adjusted by the Jenkins administrator; #70

## [v2.235.5-2] - 2020-10-22
### Changed
- Split init scripts into critical and normal ones and only stop Jenkins startup if critical ones fail; #68

## [v2.235.5-1] - 2020-09-04
### Changed
- Upgrade to Jenkins 2.235.5 LTS; #66
- Upgrade java base image to 11.0.5-3

## [v2.235.2-2] - 2020-08-19
### Fixed
- Fix overwriting of custom installed jdks in `init100jdkautoinstall.groovy`

## [v2.235.2-1] - 2020-07-16
### Changed
- Upgrade to Jenkins 2.235.2 LTS; #61
- Upgrade java base image to 11.0.5-2

### Added
- Add optional dogu upgrade test to Jenkins pipeline

## [v2.222.4-1] - 2020-06-10
### Changed
- Upgrade to Jenkins 2.222.4; #57

## [v2.222.1-3] - 2020-05-07
### Changed
- The tool M3 gets automatically upgraded from 3.5 to 3.6.3 on startup

## [v2.222.1-2] - 2020-04-22

**Attention:** From this release on, OpenJDK 11 is the default Java Development Kit version!
If you want to keep using OpenJDK 8 in legacy builds, you have to follow the steps explained in the [README](https://github.com/cloudogu/jenkins/blob/develop/README.md#building-with-openjdk-8)

### Changed
- Update to OpenJDK 11 (Base image: [v11.0.5-1](https://github.com/cloudogu/java/releases/tag/v11.0.5-1)) #51

### Added
- OpenJDK-8 for legacy builds

## [v2.222.1-1] - 2020-04-21
### Added
- Added scm-manager plugin
- Volume for /tmp directory. This volume is not included in backups!

### Changed
- Upgrade to Jenkins 2.222.1; #52
- Upgrade java base image to 8u242-1

## [v2.190.3-3] - 2020-02-26
### Added
- config key additional.plugins which may contain a comma separated list with plugin names that are installed on startup

## [v2.190.3-2] - 2020-01-24
### Changed
* Apply updateSite changes on every start (#45)

## [v2.190.3-1] - 2019-12-10
### Changed
- Changed Jenkins version to 2.190.3
- Changed Java version to 8u222-1
