# PostgreSQL Backup and Recovery using pgBackRest

## Project Overview
This project demonstrates how to configure PostgreSQL backup and recovery using pgBackRest in a Linux environment. The implementation ensures reliable database backups and disaster recovery readiness.

## Technologies Used
- PostgreSQL 15
- Linux (RHEL / CentOS)
- pgBackRest
- SQL

## Objectives
- Configure PostgreSQL database server
- Implement automated backup strategy
- Perform full and incremental backups
- Test restore procedures
- Ensure database reliability and disaster recovery

## Environment Setup

PostgreSQL Installation Directory:
 /usr/local/pgsql-15.13

Data Directory:
 /pgdata/15.13

Backup Repository:
 /pgbackup/pgbackrest

## pgBackRest Configuration

Example configuration file:

[global]
repo1-path=/pgbackup/pgbackrest
repo1-retention-full=2
log-level-console=info
log-level-file=info

[pg_master]
pg1-path=/pgdata/15.13
pg1-port=5432

## Backup Commands

Create stanza

pgbackrest --stanza=pg_master stanza-create

Take full backup

pgbackrest --stanza=pg_master --type=full backup

Check backup information

pgbackrest --stanza=pg_master info

## Restore Process

Stop PostgreSQL server

pg_ctl stop -D /pgdata/15.13

Run restore command

pgbackrest --stanza=pg_master restore

Start PostgreSQL

pg_ctl start -D /pgdata/15.13

## Key Features
- Automated PostgreSQL backup management
- Secure backup repository
- Disaster recovery implementation
- Backup verification and monitoring

## Author
PostgreSQL DBA Project
