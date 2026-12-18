# Workflow updates

The Windows x64 build from [release/workflow](https://github.com/zhangzifan69-a11y/mimikit/tree/release/workflow)
checks this fork's [signed update feed](https://github.com/zhangzifan69-a11y/mimikit/releases/latest/download/latest.json)
at launch and when you choose **Check for updates**. Turn off the launch check in **Settings → General** if you prefer.
**Install & restart** downloads the installer and verifies it with this fork's embedded updater public key.

## Switching from older builds

From `1.0.1-workflow.3`, the library stores ignored missing records in schema 11. The upgrade makes a
`before-upgrade-*.db` backup automatically. Keep this copy for rollback. Earlier workflow builds can read
the pre-upgrade copy but cannot open a schema 11 database. Ignoring a missing record affects only that
occurrence. The Ignored tab can return it to the review list without changing any file on disk.

1. Make a library backup in **Settings → Backups and storage**. Keep the original assets separately.
2. Quit Mimikit, including the tray instance. Install the Windows x64 package from
   [Workflow releases](https://github.com/zhangzifan69-a11y/mimikit/releases/latest) once. Versions before
   `1.0.1-workflow.1` still check the upstream repository.
3. Launch the enhanced build to register the two optional File Explorer commands. You can disable them independently
   in **Settings → General**. In Windows 11, look under **Show more options** if needed.

Windows lists the installer as **Mimikit Workflow**. The executable stays `mimikit.exe` and the application identifier
stays unchanged so existing libraries and preferences remain available. This also means an older official copy
can see the same data. Keep it closed and retain your backup for a rollback. Upstream 1.0.0 cannot open a library
already migrated by the enhanced build.

The update signature covers the installer bytes. This release does not have a Windows Authenticode certificate.
Other platforms have no automatic checks on this channel.
