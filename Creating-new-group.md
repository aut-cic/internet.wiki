1. First, you need to create the group in LDAP. Please pay attention to characters, they are case-sensitive.

2. Add new group into `radpackages` table. This table contains group name, daily traffic, weekly traffic, monthly traffic, priority and number of sessions.
Traffics are in Gigabytes, priorities are useful when the user has multiple LDAP groups (we select group with lower number in priority field),
and sessions indicates number of concurrent sessions for each user in this group.
At the end, the group name should be the same as the LDAP group name.

```sql
insert into radpackages (groupname, daily_volume, weekly_volume, monthly_volume, priority, `session`) values ('Parham', 10, 50, 120, 320, 3);

delete from radpackages where groupname = 'Parham';
```

3. Download and upload speeds are set in the `radgroupreply` table. For each group, you need to add 4 rows into that table.
`1M/2M` means 1Mbps for upload and 2Mbps for download. The `attribute` column for all of these rows are `Mikrotik-Rate-Limit` and the `op` column also should
be equal to `=:`.
The group name column has the following meaning, if the new group called `DemoGroup`:

| Group Name | Description |
|:----------:|:----------- |
| DemoGroup  | When user don't consume his/her daily, weekly and monthly traffics |
| DemoGroup-H1 | When user consumes his/her daily traffic and enters weekly |
| DemoGroup-H2 | When user consumes his/her weekly traffic and enters monthly |
| DemoGroup-H3 |When user consumes his/her monthly traffic and enters penalty |


```sql
insert into radgroupreply (groupname, attribute, op, value) values ('Parham', 'Mikrotik-Rate-Limit', ':=', '100M/100M');
insert into radgroupreply (groupname, attribute, op, value) values ('Parham-H1', 'Mikrotik-Rate-Limit', ':=', '30M/30M');
insert into radgroupreply (groupname, attribute, op, value) values ('Parham-H2', 'Mikrotik-Rate-Limit', ':=', '10M/10M');
insert into radgroupreply (groupname, attribute, op, value) values ('Parham-H3', 'Mikrotik-Rate-Limit', ':=', '5M/5M');
```

4. Just restart the `celery` and `freeradius` services:

```bash
> sudo service freeradius restart
> sudo /etc/init.d/celeryd restart
```