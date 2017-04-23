Prerequisites : 

On Both Slaves: 

1: SHOW VARIABLES LIKE 'log_bin';

It should be ON for both the servers.

2: SHOW VARIABLES LIKE 'log_slave_updates';

It should be OFF for both the servers.

3: STOP SLAVE IO_THREAD; 

4: SHOW PROCESSLIST;

+----+-------------+------------------+------+---------+--------+-----------------------------------------------------------------------------+------------------+-----------+---------------+
| Id | User        | Host             | db   | Command | Time   | State                                                                       | Info             | Rows_sent | Rows_examined |
+----+-------------+------------------+------+---------+--------+-----------------------------------------------------------------------------+------------------+-----------+---------------+
|  1 | system user |                  | NULL | Connect | 261010 | Waiting for master to send event                                            | NULL             |         0 |             0 |
|  2 | system user |                  | NULL | Connect |    953 | Slave has read all relay log; waiting for the slave I/O thread to update it | NULL             |         0 |             0 |
| 19 | root        | 10.0.1.211:58351 | NULL | Sleep   |    323 |                                                                             | NULL             |         0 |             0 |
| 20 | root        | 10.0.1.211:58352 | NULL | Sleep   |    323 |                                                                             | NULL             |         0 |             0 |
| 21 | root        | localhost        | NULL | Query   |      0 | init                                                                        | SHOW PROCESSLIST |         0 |             0 |
+----+-------------+------------------+------+---------+--------+-----------------------------------------------------------------------------+------------------+-----------+---------------+

As highlighted when you see Slave has read all relay log on both the slaves then they are ready for new setup.

5: As a precautionary measure take a dump of the database on Slave1.

*** Current steps are for the scenario when replication is being set up for one master and two slaves.

Below servers and their IP addresses which will be used across this document. Please change the IP addresses accordingly.

rdperf-core-percona1.altidev.net > 10.0.223.*** (IP address of Master Server) > Original Master (Down after failover)

rdperf-core-percona1.altidev.net > 10.0.223.*** (IP address of Slave1 Server) > Slave1 (Will be setup as new master)

rdperf-core-percona2.altidev.net > 10.0.223.*** (IP address of Slave2 Server) > Slave2 (Will be setup as Slave1 of new master)

 

# On Slave1 (New Master)

1: Run the following commands to set up the MySQL user, updatng the entries in brackets with strings or values and IP addresses that you want to use with your setup.

mysql -u root -p (log into MySQL)

*** After logging to mysql as root create a new user on New Master Sever by changing IP address of Slave Server.

*** For Slave1

mysql> STOP SLAVE;

mysql> RESET MASTER;


mysql> CREATE USER 'replication1'@'10.0.223.*** (IP address of Slave1 Server) ' IDENTIFIED BY 'repl_pass1';

mysql> grant replication slave on *.* TO 'replication1'@'10.0.223.*** (IP address of Slave1 Server)' identified by 'repl_pass1';

mysql> flush privileges;

mysql> quit;

2: Stop MySQL DB before updating the /etc/my.cnf file.

/etc/init.d/mysql stop

3: Edit the /etc/my.cnf file and comment the following entry and add skip-slave-start:

[mysqld]

read-only = 1 # comment this line

skip-slave-start # Add it to server configuration

***Add it in all master and slave servers to stop automatic start of slave on any of the servers. It is to avoid accidental replication from original master to new master once original master is up and running.

4: After you have finished updating the /etc/my.cnf file, restart the MySQL service.

/etc/init.d/mysql start

5: Use the following command to ensure that nothing can write to the master database during a database dump. 

*** Also note the filename and position of the binary log because you will need these values to complete the replication configuration on slave server/servers.

mysql -u root -p (log into MySQL)

mysql> FLUSH TABLES WITH READ LOCK;

*** Most important data will be given by the below mentioned query. File and Position will change according to the Master Server. Please change accordingly.

*** V.V.Imp: Note down this master status details as it would be used when original master is up and it is brought as new slave to new master. Without this information we will have to take a dump of new master to restore it to original master before making it as slave.

mysql> SHOW MASTER STATUS;

+------------------+----------+--------------+------------------+-------------------+

| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |

+------------------+----------+--------------+------------------+-------------------+

| mysql-bin.****** |      *** |              |                  |                   |

+------------------+----------+--------------+------------------+-------------------+

# On Slave2 Server (New Slave1)

1: Stop MySQL DB before updating the /etc/my.cnf file.

/etc/init.d/mysql stop

2: Edit the /etc/my.cnf file and add skip-slave-start:

[mysqld]

skip-slave-start # Add it to server configuration

***Add it in all master and slave servers to stop automatic start of slave on any of the servers. It is to avoid accidental replication from original master to new master once original master is up and running.

3: Use Following commands to make it a slave of new master:

mysql -u root -p (log into MySQL)

mysql> STOP SLAVE;

mysql> CHANGE MASTER TO MASTER_HOST= '10.0.223.*** (IP address of New Master Server)',

MASTER_USER='replication1',

MASTER_PASSWORD='repl_pass1';

mysql> START SLAVE;

mysql> SHOW SLAVE STATUS\G

 *** If setup correctly Slave_IO_Running: Yes and Slave_SQL_Running: Yes will be seen when SHOW SLAVE STATUS\G command is executed. If they are not Yes then replication has not been setup properly.

# On Haproxy

Haproxy setting should point to new master now.

change this line from  

server  percona  10.0.223.***(Old Master IP Address):3306  

server  percona  10.0.223.(New Master IP Address):3306

# On Old Master Server (New Slave2) When It Is Available

 

Once original master is recovered and is ready to be deployed it should be treated as New Slave2 (Slave of new master) and follow the same steps which was followed to add Slave 2 as new slave for new master.

# On New Master

1: Run the following commands to set up the MySQL user, updatng the entries in brackets with strings or values and IP addresses that you want to use with your setup.

mysql -u root -p (log into MySQL)

*** After logging to mysql as root create a new user on New Master Sever by changing IP address of Slave Server.

*** For Slave2

mysql> CREATE USER 'replication1'@'10.0.223.*** (IP address of Slave2 Server) ' IDENTIFIED BY 'repl_pass1';

mysql> grant replication slave on *.* TO 'replication1'@'10.0.223.*** (IP address of Slave2 Server)' identified by 'repl_pass1';

mysql> flush privileges;

mysql> quit;

# On New Slave2 Server (Original Master)

1: Stop MySQL DB before updating the /etc/my.cnf file.

/etc/init.d/mysql stop

2: Edit the /etc/my.cnf file and add skip-slave-start:

[mysqld]

skip-slave-start # Add it to server configuration

***Add it in all master and slave servers to stop automatic start of slave on any of the servers. It is to avoid accidental replication from original master to new master once original master is up and running.

3: Use Following commands to make it a slave of new master:

mysql -u root -p (log into MySQL)

mysql> STOP SLAVE;

***Master Log File and Master Log Pos details should be same as it was obtained before New Master was promoted. If that detail is not available then replication will not happen from the position when New Master was promoted and in that case dump of the current master has to be restored before making it as a slave.

mysql> CHANGE MASTER TO MASTER_HOST= '10.0.223.*** (IP address of Master Server)',

MASTER_USER='replication1',

MASTER_PASSWORD='repl_pass1',

MASTER_LOG_FILE='mysql-bin.******',

MASTER_LOG_POS=***;

mysql> START SLAVE;

mysql> SHOW SLAVE STATUS\G

 *** If setup correctly Slave_IO_Running: Yes and Slave_SQL_Running: Yes will be seen when SHOW SLAVE STATUS\G command is executed. If they are not Yes then replication has not been setup properly.
