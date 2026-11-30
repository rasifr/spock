## Creating a Subscriber Node with pg_basebackup

Spock supports creating a subscriber node by cloning the provider with [`pg_basebackup`](https://www.postgresql.org/docs/current/app-pgbasebackup.html) and starting it as a Spock subscriber. Use the `spock_create_subscriber` utility (located in the `bin` directory of your pgEdge platform installation) to register the node.

### Synopsis:

  `spock_create_subscriber [OPTION]...`

**Options**

Specify the following options as needed.

| Option   | Description
|----------|-------------
| `-D`, `--pgdata=DIRECTORY` | The `data` directory to be used for new node. This can be either an empty/non-existing directory, or a directory populated using the `pg_basebackup -X stream` command.
| `--databases`              |  An optional list of databases to replicate.
| `-n`, `--subscriber-name=NAME` | The name of the newly created subscriber.
| `--subscriber-dsn=CONNSTR` | A connection string to the newly created subscriber.
| `--provider-dsn=CONNSTR` | A connection string to the provider.
| `--replication-sets=SETS` | A comma-separated list of replication set names.
| `--apply-delay=DELAY` | The apply delay in seconds (by default 0).
| `--drop-slot-if-exists` | Drop replication slot of conflicting name.
| `-s`, `--stop` | Stop the server once the initialization is done.
| `-v` | Increase logging verbosity.
| `--extra-basebackup-args` | Additional arguments to pass to `pg_basebackup`. Safe options are: `-T`, `-c`, `--xlogdir`/`--waldir`
| `--text-types` | Transfer all column values as text rather than binary during initial sync. Use this when provider and subscriber differ in endianness or type representation.

**Configuration files overrides**

You can use the following options to override the location of the configuration files.

| Option   | Description
|----------|-------------
|`--hba-conf` | path to the new `pg_hba.conf`
| `--postgresql-conf` | path to the new `postgresql.conf`
| `--postgresql-auto-conf` | settings to override in `postgresql.auto.conf`
| `--recovery-conf` | path to the template recovery configuration

Unlike `spock.sub_create`'s other data sync options, this method of cloning ignores replication sets and copies all tables on all databases. However, it's often much faster, especially over high-bandwidth connections.

**New node configuration**

After the configuration overrides are applied, the utility checks the new node's configuration and stops if `wal_level` is not `logical` or `shared_preload_libraries` does not include `spock`. With `--bidirectional`, `track_commit_timestamp` must also be `on`.

### Joining a multi-master cluster

With `--bidirectional`, the utility joins the new node to an existing multi-master cluster: the new node subscribes to every existing node, and every existing node subscribes to it. The provider named by `--provider-dsn` is the source node; the other nodes are discovered from its subscriptions. The replication sets are taken from the source's subscriptions, so `--replication-sets`, `--apply-delay` and `--text-types` cannot be combined with `--bidirectional`.

| Option   | Description
|----------|-------------
| `--bidirectional` | Join an existing multi-master cluster.
| `--stall-timeout=SECS` | Once PostgreSQL accepts connections, the number of seconds without replay progress before giving up (default 1800). A single large transaction is sent only at commit, so while the provider decodes it the join shows no progress; raise this value when the source has bulk writers. It does not bound PostgreSQL's own startup. Use `--max-wait` for a hard ceiling.
| `--max-wait=SECS` | A hard ceiling, in seconds, on the catchup wait after the connection is made (default: unbounded). It does not bound PostgreSQL's own startup. The utility's connections use TCP keepalives, so a peer that disappears from the network while a check is in flight ends the run with a connection error within about a minute. That does not apply to a connection over a Unix-domain socket, nor to a server that is still reachable but has stopped answering; the ceiling is checked between checks, not inside one.
| `--cleanup` | Remove the partial state of an interrupted join and exit. Stops PostgreSQL if it is running in `--pgdata`.
| `--force` | With `--cleanup`, also remove the data directory. Required when the manifest records a completed join.
| `--skip-disk-space-check` | Before the base backup, the utility compares the free space in the `--pgdata` filesystem with an estimate of the copy: the total size of the source's databases plus 10% for the WAL streamed during the copy. This is an early warning, not an exact figure: it assumes an uncompressed copy that lands entirely on the `--pgdata` filesystem. If the check fails, free up space or choose another `--pgdata`; when the backup or the filesystem compresses it, or tablespaces are copied to other filesystems, check the space yourself and use this option to proceed. If the check cannot be made, the utility says so and goes on. |

`--subscriber-dsn` must be an address the existing nodes can use to connect back to the new node. The join requires:

- Spock 6.0.0 or later on every node.
- `track_commit_timestamp = on` on the source and on every peer.
- Every node in the cluster subscribed to every other node, with all those subscriptions replicating.
- Every change committed on the source when the check starts has been confirmed by each of the source's existing outbound Spock slots. The utility waits for them to catch up, and stops if no outbound slot makes progress for 30 seconds.
- Room for the join on the existing nodes: on the source, a free replication slot for the logical slot and one for the base backup (none for the backup with `--no-slot` in `--extra-basebackup-args`) and two free WAL senders; on each peer, one free slot and one free WAL sender. `wal_level = logical` on all of them.
- A new-node configuration that fits: the new node gets one replication slot and one WAL sender for the source and each peer, so `max_replication_slots` and `max_wal_senders` must be at least the number of existing nodes. The utility reads both from the source and from `--postgresql-conf` and `--postgresql-auto-conf`. The port of `--subscriber-dsn` must be the port the new node will listen on, which is the source's unless an override file sets `port`. A value the source took from its own command line or environment is not inherited, so the new node uses the built-in default for it. The utility reads these files line by line and does not follow `include`, `include_dir` or `include_if_exists`: a setting made in an included file is not seen, and the check uses the source's value or the default instead. Set `max_replication_slots`, `max_wal_senders` and `port` directly in the file you pass if the check is to see them.
- No server listening at `--subscriber-dsn`, no slot of the join's name on the source (unless `--drop-slot-if-exists`), and no leftover subscription, slot or node entry of the new node's name from an earlier attempt on the source or a peer.
- Exactly one Spock database on the source. To check this, the utility connects to every non-template database of the source with the same credentials as for the join, so that account must be allowed to connect to each of them. A database it cannot check stops the join.
- The same replication sets, with the same tables, row filters and table schemas, on the source and on each peer. Replication set names must not contain commas.

Until the join completes, keep the new node unreachable by other clients, for example with a private address or a restrictive `pg_hba.conf` set through `--hba-conf` or `--postgresql-conf`; the utility does not do this.

With or without `--bidirectional`, the source instance must have no enabled native (non-spock) logical subscriptions: the backup would copy them, and on the new node they would compete with the source for their upstream slots. The utility stops if it finds one. Transactions that were prepared on the source when the restore point was taken are rolled back on the new node, in the database it is joining; they reach the new node by replication when the source commits them.

The utility records the objects it creates on the other nodes in `spock_bidirectional_manifest.json` in `--pgdata`, and in `<pgdata>.spock_bidir_pending.json` until the base backup is complete. If a join fails or is interrupted, run the utility with `--bidirectional --cleanup --pgdata=DIRECTORY` to remove the subscriptions and replication slots it created. Add `--force` to also remove the data directory, together with the contents of any tablespace or `--waldir` directory the base backup placed outside it. `--cleanup` refuses a manifest that belongs to another node when `--subscriber-name` names a different one.
