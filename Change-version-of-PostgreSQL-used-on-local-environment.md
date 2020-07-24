### Install target version of PostgreSQL

In your terminal:
```bash
$ brew services stop postgresql@<old version>
$ brew install postgresql@<new version>
```

In your `.bash_profile`, update your path. If you want to maintain multiple versions of PostgreSQL, you could comment out the "old" PostgreSQL path update and add the following:

```bash
#PATH="/usr/local/opt/postgresql@<old version>/bin:$PATH"
PATH="/usr/local/opt/postgresql@<new version>/bin:$PATH"
```

In your terminal:
```bash
$ source ~/.bash_profile
$ brew services start postgresql@<version>
```

At the time of this documentation, `openFEC` and `fec-cms` are on different versions of PostgreSQL. There are some applications that manage multiple versions, e.g., [Postgres.app](https://postgresapp.com/), but this tool and others have not yet been explored.