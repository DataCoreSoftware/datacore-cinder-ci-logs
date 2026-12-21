 # DataCore Cinder CI logs

 Test logs from the DataCore third-party CI for the OpenStack Cinder DataCore driver
 (`cinder.volume.drivers.datacore`), tested against DataCore SANsymphony.

 The CI runs the tempest volume tests on each new patch set to `openstack/cinder` (master)
 and posts a comment with a link to the logs in this repository.

 ## Where to find a run

 Logs are stored by Gerrit change number, patch set and build:

     <last 2 digits of change>/<change>/<patch set>/<build>/

 Example: change 1020517, patch set 1, build 2 is in `17/1020517/1/2/`.

 ## What is in each run

 | Path | Content |
 |---|---|
 | `job-output.txt` | Every command the job ran, with UTC timestamps |
 | `tempest/testr_results.html` | Test results (download and open in a browser) |
 | `tempest/summary.txt` | Totals, failed and skipped tests |
 | `tempest/tempest.log.txt` | Tempest log |
 | `tempest/testrepository.subunit` | Raw subunit stream |
 | `controller/logs/` | One log per devstack service (`screen-c-vol.txt`, ...) and the system journal |
 | `controller/etc/` | cinder, nova, glance, iscsid, devstack `local.conf` and tempest configuration |
 | `controller/env/` | OS, git commits tested, pip packages, iSCSI and multipath state |

 Passwords and other secrets are removed from all files before they are published.

 ## Rerun the CI

 Comment `recheck` or `run-DataCore CI` on the change in Gerrit.

 ## Retention

 Logs are kept for at least 30 days.

 ## Contact

 CI wiki: https://wiki.openstack.org/wiki/ThirdPartySystems/DataCore_CI
 Maintainer: DataCore Software, arun.kv@datacore.com, palegar.nikhil@datacore.com
