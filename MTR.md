### Dump environment
```
--perl
map {
  print "$_ = $ENV{$_}\n";
} sort keys %ENV;
EOF
```
### Most interesting environment
```
MASTER_MYPORT = 16000
MASTER_MYSOCK = /home/midenok/src/mariadb/trunk/build/mysql-test/var/tmp/1/mysqld.1.sock
MTR_BINDIR = /home/midenok/src/mariadb/trunk/build
MTR_PARALLEL = 4
MTR_SUITE_DIR = /home/midenok/src/mariadb/trunk/src/mysql-test/suite/versioning
MTR_TEST_NAME = versioning.z
MYSQL = /home/midenok/src/mariadb/trunk/build/client/mysql --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf
MYSQLADMIN = /home/midenok/src/mariadb/trunk/build/client/mysqladmin --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf
MYSQLD = /home/midenok/src/mariadb/trunk/build/sql/mysqld
MYSQLD_BOOTSTRAP_CMD = /home/midenok/src/mariadb/trunk/build/sql/mysqld --no-defaults --disable-getopt-prefix-matching --bootstrap --basedir=/home/midenok/src/mariadb/trunk/src --datadir=/home/midenok/src/mariadb/trunk/build/mysql-test/var/install.db --plugin-dir=/home/midenok/src/mariadb/trunk/build/mysql-test/var/plugins --default-storage-engine=myisam --loose-skip-plugin-aria --loose-skip-plugin-feedback --loose-skip-plugin-innodb --loose-skip-plugin-innodb-buffer-page --loose-skip-plugin-innodb-buffer-page-lru --loose-skip-plugin-innodb-buffer-pool-stats --loose-skip-plugin-innodb-cmp --loose-skip-plugin-innodb-cmp-per-index --loose-skip-plugin-innodb-cmp-per-index-reset --loose-skip-plugin-innodb-cmp-reset --loose-skip-plugin-innodb-cmpmem --loose-skip-plugin-innodb-cmpmem-reset --loose-skip-plugin-innodb-ft-being-deleted --loose-skip-plugin-innodb-ft-config --loose-skip-plugin-innodb-ft-default-stopword --loose-skip-plugin-innodb-ft-deleted --loose-skip-plugin-innodb-ft-index-cache --loose-skip-plugin-innodb-ft-index-table --loose-skip-plugin-innodb-lock-waits --loose-skip-plugin-innodb-locks --loose-skip-plugin-innodb-metrics --loose-skip-plugin-innodb-mutexes --loose-skip-plugin-innodb-sys-columns --loose-skip-plugin-innodb-sys-datafiles --loose-skip-plugin-innodb-sys-fields --loose-skip-plugin-innodb-sys-foreign --loose-skip-plugin-innodb-sys-foreign-cols --loose-skip-plugin-innodb-sys-indexes --loose-skip-plugin-innodb-sys-semaphore-waits --loose-skip-plugin-innodb-sys-tables --loose-skip-plugin-innodb-sys-tablespaces --loose-skip-plugin-innodb-sys-tablestats --loose-skip-plugin-innodb-sys-virtual --loose-skip-plugin-innodb-tablespaces-encryption --loose-skip-plugin-innodb-tablespaces-scrubbing --loose-skip-plugin-innodb-trx --loose-skip-plugin-partition --loose-skip-plugin-sequence --loose-skip-plugin-user-variables --loose-innodb --loose-innodb-log-file-size=5M --disable-sync-frm --tmpdir=/home/midenok/src/mariadb/trunk/build/mysql-test/var/tmp/ --core-file --console --lc-messages-dir=/home/midenok/src/mariadb/trunk/build/sql/share/ --character-sets-dir=/home/midenok/src/mariadb/trunk/src/sql/share/charsets
MYSQLD_CMD = /home/midenok/src/mariadb/trunk/build/sql/mysqld --defaults-group-suffix=.1 --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --silent-startup
MYSQLD_LAST_CMD = /home/midenok/src/mariadb/trunk/build/sql/mysqld  --defaults-group-suffix=.1 --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --log-output=file --silent-startup --core-file --loose-debug-sync-timeout=300
MYSQLTEST_FILE = /home/midenok/src/mariadb/trunk/src/mysql-test/suite/versioning/t/z.test
MYSQLTEST_VARDIR = /home/midenok/src/mariadb/trunk/build/mysql-test/var/1
MYSQL_BINDIR = /home/midenok/src/mariadb/trunk/build
MYSQL_BINLOG = /home/midenok/src/mariadb/trunk/build/client/mysqlbinlog --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --local-load=/home/midenok/src/mariadb/trunk/build/mysql-test/var/tmp/1 
MYSQL_DUMP = /home/midenok/src/mariadb/trunk/build/client/mysqldump --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --defaults-group-suffix=.1
MYSQL_DUMP_SLAVE = /home/midenok/src/mariadb/trunk/build/client/mysqldump --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --defaults-group-suffix=.2
MYSQL_SLAVE = /home/midenok/src/mariadb/trunk/build/client/mysql --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --defaults-group-suffix=.2
MYSQL_TEST = /home/midenok/src/mariadb/trunk/build/client/mysqltest --defaults-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/my.cnf --silent --tmpdir=/home/midenok/src/mariadb/trunk/build/mysql-test/var/tmp/1 --character-sets-dir=/home/midenok/src/mariadb/trunk/src/sql/share/charsets --logdir=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/log --database=test --timer-file=/home/midenok/src/mariadb/trunk/build/mysql-test/var/1/log/timer
MYSQL_TEST_DIR = /home/midenok/src/mariadb/trunk/src/mysql-test
MYSQL_TMP_DIR = /home/midenok/src/mariadb/trunk/build/mysql-test/var/tmp/1
MYSQL_UNIX_PORT = /home/midenok/src/mariadb/trunk/run/mysqld.sock
```

```sql
select ... into outfile 'load.data';
```
Data is stored to `$MYSQLTEST_VARDIR/mysqld.1/data/test/load.data`.