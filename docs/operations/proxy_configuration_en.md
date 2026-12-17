---
title: "Proxy configuration and environment variables"
---

# Proxy configuration and environment variables

The Jenkins dogu can send outgoing HTTP and HTTPS requests through a proxy. The Jenkins controller uses the Jenkins HTTP proxy configuration to download plugins. This configuration also applies to plugins that use the Jenkins proxy API. Programs running in a build step can read the proxy environment variables of that step. [Jenkins proxy configuration](https://www.jenkins.io/doc/book/system-administration/http-proxy-configuration/)

## Configuration options

| Setting | Configuration |
| --- | --- |
| Jenkins HTTP proxy | CES global configuration or in the UI under **Manage Jenkins → System → HTTP Proxy Configuration** for changes in a running Jenkins instance. |
| Proxy environment variables for Kubernetes agents | CES global configuration when Kubernetes agents are enabled. Set custom values for a pod or container in its own pod template. |
| Global environment variables for builds | In the UI under **Manage Jenkins → System → Global properties → Environment variables**. Use `environment` or `withEnv` for individual pipelines or build steps. |
| Java network settings for the Jenkins process | Configuration key `additional_java_args` for programs that read the JVM network settings. [Additional configuration](additional_configuration_en.md) |

## Central proxy settings

| Configuration key | Meaning |
| --- | --- |
| `proxy/enabled` | `true` enables the central proxy. |
| `proxy/server` | Proxy server hostname without a URL scheme. |
| `proxy/port` | Proxy server port. |
| `proxy/username`, `proxy/password` | Optional credentials for the Jenkins HTTP proxy. |
| `proxy/no_proxy_hosts` | Comma-separated list of hosts for direct connections. |

The Jenkins dogu must be restarted after a change to the central proxy configuration. The dogu reads these settings at startup. Jenkins applies the changed proxy environment variables when it creates new agent pods.

## Configure the Jenkins HTTP proxy

Open **Manage Jenkins → System → HTTP Proxy Configuration**. Jenkins applies the changes when you save them and writes them to `$JENKINS_HOME/proxy.xml`.

At startup, Jenkins loads `proxy.xml`. When the central proxy is active, the initialization script `init010NORMproxyconfiguration.groovy` takes the host, port, and credentials from the CES global configuration. If `proxy/enabled` is disabled or absent, the script clears the Jenkins HTTP proxy. Jenkins keeps the values saved in the UI in `proxy.xml`.

When the central proxy is active, the script adds the CES FQDN and the central exclusions to the saved **No Proxy Host** entries. Add your own exclusions in the UI. To remove an exclusion permanently, remove it from every configuration source that supplies it at startup. Otherwise, it is added again.

Initialization scripts that run later can configure the proxy again. The script filenames determine the order in which the scripts are executed. [Post-initialization scripts](Post_initialization_scripts_en.md)

## Configure the proxy for Kubernetes agents

> Starting with dogu version `2.580.1-2`, newly started Kubernetes agents receive the centrally configured proxy settings as environment variables. This requires Kubernetes agents and the central proxy to be enabled and the agents to use the default pod template. Set `enable_kubernetes_agents` to `true` in the dogu configuration and `proxy/enabled` to `true` in the CES global configuration. The initialization script `init170NORMconfigureKubernetesPlugin.groovy` then creates the `default-template` pod template with the following environment variables.

- `HTTP_PROXY`, `http_proxy`, `HTTPS_PROXY`, and `https_proxy` contain the URL `http://<server>:<port>` without credentials.
- `NO_PROXY` and `no_proxy` contain the central exclusions from `proxy/no_proxy_hosts`, if set. To exclude the CES FQDN for agents, add it to this list.

These values apply to new pods that use the default template. When the central proxy is active, the script recreates `default-template` each time Jenkins starts, replacing any edits made directly to that template. If the proxy is disabled, the script removes the template. Use a custom pod template to set different values. [Kubernetes-native builds](kubernetes_native_builds_en.md)

## Configure environment variables for builds

In the UI, values for all builds can be set under **Manage Jenkins → System → Global properties → Environment variables**. Jenkins saves them with its configuration and makes them available to build steps on agents after a restart. The initialization script `init080NORMmavenopts.groovy` sets `MAVEN_OPTS` during initial configuration. Custom initialization scripts can set global values at each startup.

The Jenkins controller gets its process environment when its container starts. An agent gets its process environment from its pod template, its container image, and the cluster settings. A global Jenkins value can override an agent environment value in a regular `sh` step. In `container(...)`, both `HTTP_PROXY` from Jenkins and `http_proxy` from the pod can be set.

If values differ, check the variables in the affected build step. `HTTP_PROXY` and `HTTPS_PROXY` specify the HTTP and HTTPS proxies. `NO_PROXY` lists destinations for direct connections. Each build tool determines which spellings and exclusion rules it reads.
