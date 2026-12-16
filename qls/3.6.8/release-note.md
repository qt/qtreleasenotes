Release note
============
QLS 3.6.8 release is a patch release made on the top of QLS 3.6.8. As a patch release, QLS 3.6.8 does not bring much new functionality but provides mostly bug fixes and other improvements.

Release also maintains backward compatibility (source and binary; 'server version' >= 'daemon version' >= 'client api library version')
with QLS 3.x.x series.

Some of the changes listed in this file include issue tracking numbers
corresponding to tasks in the Qt Bug Trackers: https://bugreports.qt.io/ and https://jira.qtgroup.qt.io/

Each of these identifiers can be entered in the bug tracker to obtain
more information about a particular change.


Changes in 3.6.8
============
### License-service
- 3rdparty: update OpenSSL to 3.5.10
- [QLS-2875] Fix stale client left in a reservation
- [QLS-2874] Fix permissions of files created by the system service
- [QLS-2873] Fix listening on all interfaces when no address is set
- Add a generic Qt tool wrapper (qttoolwrapper) for commercial license checks
    - Copied or hard-linked in place of a Qt tool, e.g. bin/qdoc, it checks the
      license and then runs the original tool, renamed to _<name>, e.g. bin/_qdoc,
      with the same arguments and exit code
    - The reservation uses the consumer_id "qtframework" with the tool name as
      the consumer feature
- The client CIP API can now define the features and their category per consumer_id
    - Usage statistics list the consumer's features in a new "consumer_features" field
- Increase the CIP request buffer size from 4 KiB to 16 KiB
- Windows: treat a lock file pending deletion as contended instead of as an error

### License-server
- General:
    * [QLS-2868]: Added the optional consumer_mode field (reserve or attach, default reserve) for license consumers.
      A process-based license never creates a new reservation for an "attach" consumer. It serves the consumer
      only by re-using a reservation that the same process (consumer_process_id) already holds on it.
      The renewal applies the same rule. entitlement.json accepts only "reserve" and "attach" as values
- On-prem:
    * [QLS-2727]: Added a "Consumer features" column to the Usage sheet of the usage report listing the consumer_features of each runtime record, separated by semicolons
- Bug fix:
    * [QLS-2820]: On-prem: Fixed an expired reservation not being released, and a "Validation error" being logged for its
      device, when a client releases it. The expired reservation is now released with all its devices.
    * [QLS-2820]: On-prem: Fixed the usage records of a release request being dropped when the release frees no seat
      (last device kept until expiry, reservation not found, or an error), and when the license of an
      expired reservation is gone. They are now stored with the release log record.
    * [QLS-2822]: Fixed the service version being empty in the log records of automatic releases, for example when
      expired reservations are removed. It is now recorded as 'N/A'.
    * [QLS-2871]: On-prem: Fixed the waiting queue counts (current and peak) in /api/v2/statistics to count only live
      connections. Clients that terminated while waiting are no longer included.
    * [QLS-2876]: Fixed a reservation request being able to block the server and exhaust its memory
      with a non-string consumer_auxiliary_info. consumer_auxiliary_info, consumer_process_id and
      service_version are now rejected with 400 unless they are strings within their maximum length
      (4096, 64 and 20 characters).
    * [QLS-2877]: Cloud: Fixed the on-prem registration error revealing the account that registered the
      instance. Validate registration and license sync payload.
    * [QLS-2878]: Fixed the on-prem license sync endpoint (/api/v2/on-prem-management/licenses) to validate
      the requested license IDs and to limit the license lookups it makes.
