# Why?
Sqlite is not a highly performant database solution, so proper maintenance on the rapidly growing blockchain DB will significantly improve the performance of the chia client. Vacuuming the database removes blank spaces that have crept in between table entries as data gets shuffled around, and also rearranges the data in an easier to access manner. This results in removing a few GB of useless data, and making the database perform significantly better, resulting in faster chia client startup and less loss of sync.

## SQLITE Tools
For windows, visit https://www.sqlite.org/download.html and download the sqlite tools that contains the sqlite3.exe\ 
Alternatively you can use Windows Subsystem for Linux and install the sqlite package from the distribution repo. _A note on WSL: sqlite3 can not make a "live backup" using vacuum into while the DB is being accessed due to lockfile limitations, you can still use either vacuum or vacuum into on a non-running database._

For Linux, install the package from your distribution repo that contains sqlite3, it may be called sqlite3 or simply sqlite.\
For MacOS, probably just follow the linux instructions.

## Using vacuum into to create a live backup
Using the command line, navigate to the directory where the DB is located using `cd`.\
Windows: `C:\Users\<username>\.chia\mainnet\db`\
Linux: `/home/<username>/.chia/mainnet/db`

To vacuum the database into a backup file, run: `sqlite3 blockchain_v1_mainnet.sqlite 'vacuum into "/path/to/backup.sqlite"'`\
In my experience, it takes about 30 minutes to vacuum into from a non-vacuumed database, and significantly less time when vacuuming from an already vacuumed database.\

## Using vacuum into to create a live backup and replace your existing DB (less down-time)
Following the directions above, the path to the backup file will be the same directory: `sqlite3 blockchain_v1_mainnet.sqlite 'vacuum into "backup.sqlite"'`\
Once the backup is made, stop chia, then rename the existing database by adding .bak to the end of the filename, then rename the "backup.sqlite" to blockchain_v1_mainnet.sqlite and start chia.

For a full example of doing this entirely from command line on linux (this assumes the chia binary location is added to your PATH variable):
```
cd ~/.chia/mainnet/db
sqlite3 blockchain_v1_mainnet.sqlite 'vacuum into "backup.sqlite"'
chia stop -d all
mv blockchain_v1_mainnet.sqlite blockchain_v1_mainnet.sqlite.bak
mv backup.sqlite blockchain_v1_mainnet.sqlite
```
Then simply start chia as you normally would.

## Vacuuming the in place DB
**NOTE: This method does not save space, it actually does 2 full re-writes of the database (taking up 3 times the size on disk) and takes significantly longer than `vacuum into`. It is strongly recommended to always use `vacuum into` instead of just `vacuum`.** \
`sqlite3 blockchain_v1_mainnet.sqlite 'VACUUM; '  10401.40s user 822.94s system 91% cpu 3:25:27.11 total` vs \
`sqlite3 blockchain_v1_mainnet.sqlite "vacuum into 'chia.sqlite'" 195.89s user 318.79s system 30% cpu 28:25.33 total` from the same database file.

Using the command line, navigate to the directory where the DB is located using `cd`.\
Windows: `C:\Users\<username>\.chia\mainnet\db`\
Linux: `/home/<username>/.chia/mainnet/db`

Stop the chia client, and ensure no chia processes are running. When chia is stopped, you should not see sqlite-shm and sqlite-wal files in the db directory.\
To vacuum the database, run: `sqlite3 blockchain_v1_mainnet.sqlite 'VACUUM; '` \
On Windows, run the sqlite3.exe, then run `sqlite3 blockchain_v1_mainnet.sqlite VACUUM;`\
This will take some time to run, once complete restart chia.

## Adding chia binaries to your PATH
Linux source-code install: `export PATH=$PATH:~/chia-blockchain/venv/bin`\
Linux binary install: `export PATH="$PATH:/usr/lib/chia-blockchain/resources/app.asar.unpacked/daemon"`\
To make this always part of the PATH for every terminal session, add the line to your `.bashrc` file in your home directory.

For windows powershell alias: `new-alias chia $ENV:LOCALAPPDATA\chia-blockchain\app-*\resources\app.asar.unpacked\daemon\chia.exe`