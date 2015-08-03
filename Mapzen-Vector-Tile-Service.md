Mapzen Vector Tiles
===================

See info about the hosted version of this service here:

[Mapzen Vector Tile Service](https://github.com/mapzen/vector-datasource)

Installation
------------

Requirements:

* [TileStache](http://tilestache.org)
* [PostGIS](http://postgis.net)
* An OpenStreetMap database created by [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql)

------------

#Installation Guide
(tested under Ubuntu 14.04)

The installation is performed in three steps.

![Imgur](http://i.imgur.com/mNADpl1.png)

### 1. Install

#### Install dependencies

```shell
# install mics tools
sudo apt-get install git
# install postgres
sudo apt-get install postgresql postgresql-contrib postgis postgresql-9.3-postgis-2.1
# install osm2pgsql
sudo apt-get install osm2pgsql
```

You can find a more detailed description [here](http://wiki.openstreetmap.org/wiki/PostGIS/Installation#Ubuntu_14.04_LTS).

#### **Download** mapzen/vector-datasource:

```shell
git clone https://github.com/mapzen/vector-datasource.git
```

#### Create database and extensions

```shell
# switch to user postgres
sudo -i -u postgres

# create new database, ensure UTF8
createdb -E UTF8 -T template0 osm

# create extensions
psql -d osm -c 'CREATE EXTENSION postgis; CREATE EXTENSION hstore;'

# check the results
psql -d osm
\conninfo

# logout from db
\q

# logout user postgres
exit
```

### 2. Loading data (Make ready for using vector tiles)

#### Download data

Here we use data from [geofabrik](http://download.geofabrik.de/), but you can use other *.pbf files.

```shell
# switch to new data path
cd /path/to/your/osm/data
# download data
wget http://download.geofabrik.de/europe/austria-latest.osm.pbf
```

#### Add data to the database
Start osm2pgsql in your data folder. Before you start the osm2pgsql script you might need to check your postgresql user rights (pg_hba.conf) 
```shell
osm2pgsql --hstore --create -C 750 -U postgres -S vector-datasource/osm2pgsql.style -d osm -k austria-latest.osm.pbf -l -H localhost -W
```

If the above command failed, you can try the following, which will take more time:
```shell
osm2pgsql --hstore --create --slim -U postgres -S vector-datasource/osm2pgsql.style -d osm -k austria-latest.osm.pbf -l -H localhost -W
```
#### **Prepare Database**

Unzip all vector-datasource/data.*.zip. Then load into database and index them:
```shell
# Go to data directory
cd vector-datasource/data
# Load external data
./add-external-data.sh -U postgres -d osm
# Unzip all zip
ls *.zip | xargs -n1 unzip
# Load data
./shp2pgsql.sh | psql -U postgres -d osm
# Fix and index
./perform-sql-updates.sh -U postgres -d osm
```

### 3. CREATE VECTOR TILES

#### Download TileStache

```shell
git clone https://github.com/mapzen/TileStache.git

# Check out to integration-1 fork for serving .mvt vectortiles (mapbox)
cd TileStache
git fetch --all
git checkout integration-1
```
You can find TileStache at [https://github.com/mapzen/TileStache/](https://github.com/mapzen/TileStache/)

#### Install dependencies

Follow the instructions at [https://github.com/TileStache/TileStache](https://github.com/TileStache/TileStache)
or do
```shell
# install pip
sudo apt-get install python-pip
# install other build dependecies (check if you need all of them)
sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev zlib1g-dev libjpeg-dev python-psycopg2

# install pillow (better alternative to PIL)
sudo pip install pillow

# install mapnik
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:mapnik/nightly-2.3
sudo apt-get update
sudo apt-get install -y libmapnik mapnik-utils python-mapnik

sudo pip install shapely
sudo pip install protobuf
sudo pip install mapbox_vector_tile
# (Added as I had an error when starting the server: TileStache.Core.KnownUnknown: Tried to import TileStache.Goodies.VecTiles.transform.tags_create_dict, but: No module named StreetNames)
sudo pip install StreetNames

```


#### Install TileStache
```shell
# change folder
cd TileStache/
# install TileStache
sudo python setup.py install
# install the demo python web server Werkzeug
sudo apt-get install python-werkzeug
# install the demo slipy map JS lib ModestMaps
sudo apt-get install python-modestmaps
# start server with mapzen .cfg file
./scripts/tilestache-server.py -c ../vector-datasource/tilestache.cfg

# test your configurations
http://localhost:8080/buildings/16/19293/24641.json
http://localhost:8080/buildings/16/19293/24641.mvt
```

Check database configuration in vector-datasource/tilestache.cfg if needed, look at each "dbinfo".

### 4. SERVING TILES

To configure TileStache to serve not only dynamic vector tiles but also your static pages, please look for TileStache documentation on how to do so: http://tilestache.org/doc/

### 5. KEEPING UP TO DATE

OpenStreetMap data is constantly changing, and OpenStreetMap produces [diffs](http://wiki.openstreetmap.org/wiki/Planet.osm/diffs) for consumers to keep up to date. [Mapzen](https://mapzen.com/) uses [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) and [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql) to pull down the latest changes and apply them.

Generally speaking, tile service providers make the trade-off to prefer generating stale tiles over serving the request on demand more slowly. Mapzen also makes this trade-off.

A lot of factors go into choosing how to support a system that remains up to date. For example, existing infrastructure, tolerance for request latency and stale tiles, expected number of users, and cost can all play roles in coming up with a strategy for remaining current with OpenStreetMap changes.

For a demonstration of how these pieces fit together in Mapzen's infastructure, visit the [vagrant-tiles](https://github.com/mapzen/vagrant-tiles) repository. This sets up a local vagrant image with all components running inside it.
