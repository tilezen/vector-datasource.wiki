Mapzen Vector Tiles
===================

See info about the hosted version of this service here:

[Mapzen Vector Tile Service](https://github.com/mapzen/vector-datasource)

Installation Guide
------------------

(tested under Ubuntu 14.04)

### 1. Install

#### Install dependencies

```shell
# install misc tools
sudo apt-get install git
# install postgres / postgis
sudo apt-get install postgresql postgresql-contrib postgis postgresql-9.3-postgis-2.1
# install tilezen fork of osm2pgsql
sudo apt-add-repository ppa:tilezen
sudo apt-get update
sudo apt-get install osm2pgsql
```

### 2. Load data

#### Download mapzen/vector-datasource:

```shell
git clone https://github.com/mapzen/vector-datasource.git
```

This repo contains the supplementary data to load and the queries that are issued to the database for each layer.

**WARNING:** If you are standing up your own instance of the Tilezen stack (rather than doing development), it's best practice to checkout the [latest tagged release](https://github.com/mapzen/vector-datasource/releases) rather than running off `master`. At the time of this writing that is `v0.10.3`, so you'd `git checkout v0.10.3` to be on the same code base as the production Mapzen Vector Tile service. Similarly, you'd need to pin yourself against the related project's versions, e.g.: `Requires: tileserver v0.6.1 and tilequeue v0.9.0 and TileStache v0.10.1` mentioned in the release notes in the sections below.


#### Set up database

First, create the database. We use the database name 'osm' here, but you can use any, eg 'gis'.

```shell
createdb -E UTF-8 -T template0 osm
psql -d osm -c 'CREATE EXTENSION postgis; CREATE EXTENSION hstore;'
```

Next, download the osm source data. You can use any pbf, but we use a Mapzen metro extract here to get started.

```shell
wget https://s3.amazonaws.com/metro-extracts.mapzen.com/new-york_new-york.osm.pbf
```

#### Load pbf data

```shell
osm2pgsql -s -C 1024 -S vector-datasource/osm2pgsql.style -j path/to/pbf -d osm -H localhost
```

You may also need to pass in other options, like -U or -W, to ensure that you connect to the database with a user that has the appropriate permissions. For more details, visit the [osm2pgsql wiki page](http://wiki.openstreetmap.org/wiki/Osm2pgsql) and the postgresql docs for [creating a user](http://www.postgresql.org/docs/current/static/sql-createuser.html). You may need to check your connection permissions too, which can be found in the [pg_hba.conf](http://www.postgresql.org/docs/current/static/auth-pg-hba-conf.html) file.

Note that if you import the planet, the process can take several [days](https://wiki.openstreetmap.org/wiki/Osm2pgsql/benchmarks). Have a look at some [performance tuning docs](https://switch2osm.org/loading-osm-data/) for recommendations.

#### Load additional data and update database

Unzip all vector-datasource/data.*.zip. Then load into the database and run the appropriate scripts.

```shell
# Go to data directory
cd vector-datasource/data
# Download external data
python bootstrap.py
make -f Makefile-import-data
# Import shapefiles into postgis
./import-shapefiles.sh | psql -d osm
# Add indexes and any required database updates
./perform-sql-updates.sh -d osm
# Clean up local shape files
make -f Makefile-import-data clean
```

Note that you may have to pass in a username/password to these scripts for them to connect to the database. Anywhere `-d osm` is specified, you may need to also pass in `-U <username>` and perhaps set a password too. For example, if my username is "foo" and my password is "bar", here's what I would do:

```shell
export PGPASSWORD=bar
./import-shapefiles.sh | psql -d osm -U foo
./perform-sql-updates.sh -d osm -U foo
```

### 3. Serve vector tiles

#### Install dependencies

```shell
# dev packages for building
sudo apt-get install build-essential autoconf libtool pkg-config
# dev packages for python and dependencies
sudo apt-get install python-dev python-virtualenv libgeos-dev libpq-dev python-pip python-pil libmapnik2.2 libmapnik-dev mapnik-utils python-mapnik
```

#### Download Tileserver

```shell
git clone https://github.com/mapzen/tileserver.git
```

#### Prepare a virtualenv

```shell
# Create a virtualenv called 'env'. This can be named anything, and can be in the tileserver directory or anywhere on your system.
virtualenv env
source env/bin/activate
```

#### Install python dependencies

```shell
pip install -U -r tileserver/requirements.txt
python tileserver/setup.py develop
```

The requirements file contains all python dependencies necessary to run the tile server. This includes the [tilequeue](https://github.com/mapzen/tilequeue) library.

There is a catch, though... 

If you want to run against a **development** version of `tilequeue`, you'll need to additional manually install them from local checkouts, after installing `tileserver`. 

```shell
cd tilequeue && python setup.py install
```

Finally, there's some code in `vector-datasource` as well, which needs to be installed.

```shell
cd ../vector-datasource && python setup.py develop
```

#### Configure

```shell
cd ../tileserver
cp config.yaml.sample config.yaml
# update configuration as necessary
edit config.yaml
```

#### Load Who's on First neighbourhood data

Finally, neighbourhood data is required to be loaded from [Who's on First](http://whosonfirst.mapzen.com/).

```shell
wget https://s3.amazonaws.com/mapzen-tiles-prod-us-east/data/wof/wof_neighbourhoods.pgdump
pg_restore --clean --if-exists -d osm -O wof_neighbourhoods.pgdump
```

This will load a snapshot of the neighbourhoods data.

To keep up to date with changes, the following can be run:

```shell
wget https://raw.githubusercontent.com/mapzen/tilequeue/master/config.yaml.sample -O tilequeue-config.yaml
wget https://raw.githubusercontent.com/mapzen/tilequeue/master/logging.conf.sample
tilequeue wof-process-neighbourhoods --config tilequeue-config.yaml
```

#### Run

```shell
python tileserver/__init__.py config.yaml
```

#### Tests 

Need to confirm your configuration? A [test suite](https://github.com/mapzen/vector-datasource/blob/master/TESTS.md) is included which can be run against a tile server. 

##### Sample test URLs

* http://localhost:8080/buildings/16/19293/24641.json
* http://localhost:8080/buildings/16/19293/24641.mvt
* http://localhost:8080/all/16/19293/24641.json

## Keeping up to date with osm data

OpenStreetMap data is constantly changing, and OpenStreetMap produces [diffs](http://wiki.openstreetmap.org/wiki/Planet.osm/diffs) for consumers to keep up to date. [Mapzen](https://mapzen.com/) uses [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) and [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql) to pull down the latest changes and apply them.

Generally speaking, tile service providers make the trade-off to prefer generating stale tiles over serving the request on demand more slowly. Mapzen also makes this trade-off.

A lot of factors go into choosing how to support a system that remains up to date. For example, existing infrastructure, tolerance for request latency and stale tiles, expected number of users, and cost can all play roles in coming up with a strategy for remaining current with OpenStreetMap changes.

For a demonstration of how these pieces fit together in Mapzen's infastructure, visit the [vagrant-tiles](https://github.com/mapzen/vagrant-tiles) repository. This sets up a local vagrant image with all components running inside it.

## Tracking releases

If you are on a particular release and would like to migrate your database to a newer one, you'll want to run the appropriate migrations. Database migrations are required when the database queries & functions that select what map content should be included in tiles change. 

Note that the migration for each release in between will need to be run individually. For example, if you are on v0.5.0 and would like to upgrade to v0.7.0, you'll want to run the v0.6.0 and v0.7.0 migrations (we don't provide "combo" migrations).

```shell
# in this example, we're on v0.5.0 - checkout the migration to v0.6.0
git checkout v0.6.0
bash data/migrations/run_migrations.sh -d osm

# now our database reflects v0.6.0 - checkout the migration to v0.7.0
git checkout v0.7.0
bash data/migrations/run_migrations.sh -d osm

# now our database reflects v0.7.0
```
