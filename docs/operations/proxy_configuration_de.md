---
title: "Proxy-Konfiguration und Umgebungsvariablen"
---

# Proxy-Konfiguration und Umgebungsvariablen

Das Jenkins-Dogu kann ausgehende HTTP- und HTTPS-Anfragen über einen Proxy senden. Der Jenkins-Master verwendet seine Jenkins-HTTP-Proxy-Konfiguration für den Download von Plugins. Sie gilt auch für alle Plugins, die die Jenkins-Proxy-API verwenden. Programme in Build-Schritten können die Proxy-Umgebungsvariablen des jeweiligen Schritts auswerten. [Jenkins-Proxy-Konfiguration](https://www.jenkins.io/doc/book/system-administration/http-proxy-configuration/)

## Konfigurationsmöglichkeiten

| Einstellung | Konfiguration |
| --- | --- |
| Jenkins-HTTP-Proxy | CES-GlobalConfig oder in der GUI unter **Jenkins verwalten → System → HTTP Proxy Configuration** für Änderungen im laufenden Jenkins. |
| Proxy-Umgebungsvariablen für Kubernetes-Agenten | CES-GlobalConfig bei aktivierten Kubernetes-Agenten. Abweichende Werte können im eigenen Pod-Template für den Pod oder einen Container gesetzt werden. |
| Globale Umgebungsvariablen für Builds | In der GUI unter **Jenkins verwalten → System → Globale Eigenschaften → Umgebungsvariablen**. Für einzelne Pipelines oder Build-Schritte stehen `environment` und `withEnv` zur Verfügung. |
| Java-Netzwerkeinstellungen für den Jenkins-Prozess | Konfigurationsschlüssel `additional_java_args` für Programme, die die JVM-Netzwerkeinstellungen auswerten. [Weitere Konfigurationen](additional_configuration_de.md) |

## Zentrale Proxy-Konfiguration

| Konfigurationsschlüssel | Bedeutung |
| --- | --- |
| `proxy/enabled` | `true` aktiviert den zentralen Proxy. |
| `proxy/server` | Hostname des Proxy-Servers ohne URL-Schema. |
| `proxy/port` | Port des Proxy-Servers. |
| `proxy/username`, `proxy/password` | Optionale Zugangsdaten für den Jenkins-HTTP-Proxy. |
| `proxy/no_proxy_hosts` | Durch Kommas getrennte Liste der Hosts, für die Direktverbindungen benutzt werden. |

Das Jenkins-Dogu muss nach einer Änderung der zentralen Proxy-Konfiguration neu gestartet werden. Das Dogu liest die Werte beim Start. Jenkins übernimmt die geänderten Proxy-Umgebungsvariablen beim Erstellen neuer Agenten-Pods.

## Jenkins-HTTP-Proxy konfigurieren

Öffnen Sie **Jenkins verwalten → System → HTTP Proxy Configuration**. Jenkins übernimmt die Änderungen beim Speichern und schreibt sie in `$JENKINS_HOME/proxy.xml`.

Beim Start lädt Jenkins `proxy.xml`. Bei aktivem zentralem Proxy übernimmt das Initialisierungsskript `init010NORMproxyconfiguration.groovy` Host, Port und Zugangsdaten aus der CES-GlobalConfig. Bei deaktiviertem oder fehlendem `proxy/enabled` setzt das Skript den Jenkins-HTTP-Proxy zurück. Jenkins behält die in der GUI gespeicherten Werte in `proxy.xml`.

Bei aktivem zentralem Proxy ergänzt das Skript die gespeicherten No-Proxy-Ausnahmen um den CES-FQDN und die zentral konfigurierten Ausnahmen. Ergänzen Sie eigene Ausnahmen in der GUI. Soll ein Eintrag dauerhaft entfallen, entfernen Sie ihn aus sämtlichen Konfigurationsquellen, die ihn beim Start liefern. Andernfalls wird er erneut hinzugefügt.

Später ausgeführte Initialisierungsskripte können den Proxy erneut konfigurieren. Die Reihenfolge, in der die Skripte ausgeführt werden, ergibt sich aus den Dateinamen der Skripte. [Post-Initialisierungs-Skripte](Post_initialization_scripts_de.md)

## Proxy für Kubernetes-Agenten konfigurieren

> Seit Dogu-Version `2.580.1-2` erhalten neu gestartete Kubernetes-Agenten die zentral konfigurierten Proxy-Werte als Umgebungsvariablen. Voraussetzung ist, dass die Kubernetes-Agenten und der zentrale Proxy aktiviert sind und die Agenten das Standard-Pod-Template verwenden. Setzen Sie dazu `enable_kubernetes_agents` in der Dogu-Konfiguration und `proxy/enabled` in der CES-GlobalConfig auf `true`. Das Initialisierungsskript `init170NORMconfigureKubernetesPlugin.groovy` erstellt das Pod-Template `default-template` dann mit folgenden Umgebungsvariablen.

- `HTTP_PROXY`, `http_proxy`, `HTTPS_PROXY` und `https_proxy` enthalten die Adresse `http://<server>:<port>` ohne Zugangsdaten.
- `NO_PROXY` und `no_proxy` enthalten die zentralen Ausnahmen aus `proxy/no_proxy_hosts`, sofern der Schlüssel gesetzt ist. Soll der CES-FQDN für Agenten als Ausnahme gelten, tragen Sie ihn in diese Liste ein.

Die Werte gelten für neu erstellte Pods, die das Standard-Template verwenden. Bei aktivem zentralem Proxy erstellt das Skript die Vorlage `default-template` bei jedem Jenkins-Start neu. Direkte Änderungen an der Vorlage gehen dabei verloren. Bei deaktiviertem Proxy entfernt das Skript die Vorlage. Verwenden Sie für abweichende Werte ein eigenes Pod-Template. [Kubernetes-native Builds](kubernetes_native_builds_de.md)

## Umgebungsvariablen für Builds konfigurieren

In der GUI können unter **Jenkins verwalten → System → Globale Eigenschaften → Umgebungsvariablen** Werte für alle Builds gesetzt werden. Jenkins speichert sie mit seiner Konfiguration und stellt sie auch nach einem Neustart in Build-Schritten auf Agenten bereit. Das Initialisierungsskript `init080NORMmavenopts.groovy` setzt `MAVEN_OPTS` bei der Erstkonfiguration. Eigene Initialisierungsskripte können globale Werte bei jedem Start setzen.

Die Prozessumgebung des Jenkins-Masters ergibt sich aus dem Container-Start. Die Prozessumgebung eines Agenten ergibt sich aus dem Pod-Template, dem Container-Image und der Cluster-Konfiguration. Ein globaler Jenkins-Wert kann einen Wert aus der Agenten-Umgebung im regulären `sh` überschreiben. In `container(...)` können etwa `HTTP_PROXY` aus Jenkins und `http_proxy` aus dem Pod gleichzeitig gesetzt sein.

Prüfen Sie bei unterschiedlichen Werten die Variablen im betroffenen Build-Schritt. `HTTP_PROXY` und `HTTPS_PROXY` geben den HTTP- bzw. HTTPS-Proxy an. `NO_PROXY` enthält Ziele für Direktverbindungen. Das Build-Tool bestimmt, welche Schreibweisen und Ausnahmeregeln es auswertet.
