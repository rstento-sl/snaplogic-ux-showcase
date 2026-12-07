# Add/Update Snaplex dialog: proposed tooltips

Proposed tooltip copy for every field and control on the dialog's four tabs. The Settings tab rows that
have a tooltip in `admin-manager/add-update-snaplex-dialog/comparison.html` match that page word for word.
Name, Version, and every row on the other three tabs are drafts that aren't on the page yet.

All rows follow the JellyRoll content guidelines (https://sl-design-team.github.io/jellyroll/). Where a
field label has its own spelling, such as "Hostname," the tooltip keeps it.

| Tab | Field/control | Proposed tooltip |
|---|---|---|
| Settings | Name | Enter a unique name to identify this Groundplex in Admin Manager. |
| Settings | Runtime environment ID | A component of the Groundplex runtime path, which all of its nodes share. |
| Settings | Location | Value must be Groundplex. |
| Settings | Select project | Select the shared folder to allow access to all users. Select a project to limit access to users who have permissions for that project. |
| Settings | Version | Select the Snaplex software version for this Groundplex's nodes to run. |
| Settings | Load balancer | If left blank, Triggered Tasks run through the control plane's cloud URL instead of your Snaplex. For APIM, SnapLogic best practices require the Snaplex or an Alternative URL. Set this field to avoid the cloud URL. Example: https://\<groundplex-load-balancer\>.com |
| Settings | Ultra load balancer | Required for Ultra Tasks. If you leave it blank, Ultra Tasks have no run URL and can't run. |
| Settings | Emails (Groundplex notifications) | Specify a comma-separated list of emails to receive notifications from this Groundplex. |
| Settings | Slack channels (Groundplex notifications) | Specify a comma-separated list of Slack channels to receive notifications from this Groundplex. |
| Settings | Slack users (Groundplex notifications) | Specify a comma-separated list of Slack users to receive notifications from this Groundplex. |
| Logging | Level | Set the minimum severity of log messages to save. Lower levels, such as Debug, capture more detail but use more disk space. |
| Logging | Log file size | Set the maximum size each log file reaches before it rotates. Use the Metric field to choose the unit (MiB or GiB). |
| Logging | Metric | Set the unit for Log file size: MiB or GiB. |
| Logging | Main backup count | Set the number of rotated main log files to keep. The node deletes the oldest file after it reaches this number. |
| Logging | Error backup count | Set the number of rotated error log files to keep. The node deletes the oldest file after it reaches this number. |
| Logging | Access backup count | Set the number of rotated access log files to keep. The node deletes the oldest file after it reaches this number. |
| Node properties | Max. slots | Set the maximum number of pipelines that can run at the same time across this Groundplex's nodes. |
| Node properties | Reserved slot % | A slot is a unit of pipeline run capacity. Set the percentage of this Groundplex's slots to reserve for Ultra Tasks, so they stay available even when other slots are full. |
| Node properties | Max. memory | Set the maximum percentage of available system memory a node can use before it starts throttling new pipeline runs. |
| Node properties | Max. restart wait time | Set how long a node waits for running pipelines to finish before it restarts. Turn on Forever to disable automatic restarts and always wait. |
| Node properties | Max. heap size | Set the maximum JVM heap size per node. Leave it as "auto" to let the JCC calculate the size from available system memory. |
| Node properties | HTTP Interface | Set whether the node's local HTTP endpoint accepts connections from any network interface (0.0.0.0) or only from the node itself (127.0.0.1). |
| Node properties | HTTP Port | Set the port the node's local HTTP endpoint listens on. |
| Node properties | HTTPS Port | Set the port the node's local HTTPS endpoint listens on. Leave it blank to disable HTTPS on this node. |
| Node properties | Snaplex node types: Hostname | To configure a FeedMaster, enter the hostname of the machine the node runs on. |
| Node properties | Snaplex node types: Server type | Select FeedMaster to override this node's default JCC role. |
| Node properties | Global properties: Key | Enter a name for a property to configure on this Groundplex's nodes. |
| Node properties | Global properties: Value | Enter the value for this property. |
| Node proxies | HTTP proxy host name | Enter the host name or IP address of your organization's proxy server for outbound HTTP traffic from this Groundplex's nodes. |
| Node proxies | Port (HTTP) | Enter the port your organization's HTTP proxy server listens on. |
| Node proxies | Non-proxy host pattern (HTTP) | Enter a host name pattern to bypass the HTTP proxy and connect directly. For example, `*.internal.example.com` excludes all subdomains of an internal network. |
| Node proxies | HTTPS proxy host name | Enter the host name or IP address of your organization's proxy server for outbound HTTPS traffic from this Groundplex's nodes. |
| Node proxies | Port (HTTPS) | Enter the port your organization's HTTPS proxy server listens on. |
| Node proxies | Non-proxy host pattern (HTTPS) | Enter a host name pattern to bypass the HTTPS proxy and connect directly. For example, `*.internal.example.com` excludes all subdomains of an internal network. |
