# MonetDB data source plugin for Grafana

**Query and visualize your MonetDB data directly in Grafana**

The MonetDB data source plugin brings [MonetDB](https://www.monetdb.org/) and 
[Grafana](https://grafana.com/) together, 
allowing you to query MonetDB databases, explore results, build dashboards and 
create alerts based on your data.

Whether you are monitoring database activity, analysing application data or 
building operational dashboards, this plugin provides a straightforward way to 
use MonetDB as a data source in Grafana.

The plugin was originally developed and maintained by Dataspex and is open to 
contributions from the MonetDB and Grafana communities.


## Features

The MonetDB data source provides the following functionality:

- **SQL query editor** – Write and execute native MonetDB SQL queries directly from Grafana
- **Dashboard visualizations** – Use query results to create Grafana panels and dashboards
- **Explore** – Investigate your MonetDB data interactively using Grafana Explore
- **Dashboard variables** – Create query-based dashboard variables using SQL queries
- **Alerting** – Use MonetDB queries as the basis for Grafana-managed alert rules
- **Multiple queries** – Execute multiple SQL queries within a single Grafana request
- **Connection health checks** – Verify data source connectivity directly from Grafana

The plugin uses the official [MonetDB-Go driver](https://github.com/MonetDB/MonetDB-Go) to 
communicate with MonetDB.

## Requirements

- Grafana 13.2.0 or later
- A running MonetDB database instance
- Network connectivity between Grafana and MonetDB
- A valid MonetDB database account.

## Installation

### Grafana plugin catalogue

The MonetDB data source is available through the Grafana plugin catalogue.

Search for **MonetDB** under Connections > Data sources and install the plugin.

Alternatively, install it from the command line:

```bash
grafana-cli plugins install dataspex-monetdb-data source
```

Restart Grafana after installation if necessary.

### Configure the data source

After installation, add a new MonetDB data source and provide the 
connection details:

| Setting | Description | Default |
|---|---|---|
| Username | MonetDB username | `monetdb` |
| Password | MonetDB password | `monetdb` |
| Hostname | MonetDB server hostname or IP address | `localhost` |
| Port | MonetDB server port | `50000` |
| Database | MonetDB database name | `monetdb` |

Use **Save & Test** to verify the connection.

## Usage

### SQL queries

The query editor provides a SQL code editor in which you can enter 
native MonetDB SQL statements.
Query results are returned to Grafana as data frames and can be used 
in dashboards and visualizations.

### Dashboard variables

The plugin supports Grafana query-type dashboard variables.
A variable can be populated by executing a SQL query against MonetDB. 
The recommended query result consists of a single column containing the 
possible variable values, with each returned row representing one option.
Each returned table name becomes an option in the 
dashboard variable dropdown.

### Alerting

The plugin supports using MonetDB SQL queries in Grafana-managed alert rules.
This allows you to evaluate database information periodically and 
trigger notifications when configured conditions are met.

Grafana's alerting and notification capabilities can then be used to 
deliver alerts through the notification channels configured in 
your Grafana installation.

## Current limitations and future development

The plugin provides the essential functionality required to query 
MonetDB and integrate its results into Grafana. 
However, there are several areas where additional development 
would be valuable.

Some current limitations and possible improvements include:

- **Advanced query editor:** No visual query builder or schema-aware SQL completion is currently provided.
- **MonetDB driver capabilities:** Some MonetDB functionality may not be available through the current Go driver.
- **Additional integrations:** Further Grafana capabilities and integrations can be explored as the plugin evolves.

These limitations are not intended to restrict the use of the plugin. 
They provide opportunities for further development and 
community contributions.

## Development

Contributions and feedback are welcome!


### Developing, building and testing

Building and developing Grafana data source backend plugins is explained 
in the [documentation](https://grafana.com/developers/plugin-tools/tutorials/build-a-data-source-backend-plugin). 
This plugin was developed using the Grafana 
[create-plugin tool](https://www.npmjs.com/package/@grafana/create-plugin). 

You need to clone the repository and then go into that directory. 
Then you need to run the following commands to start Grafana with 
the MonetDB plugin.


#### Build and run locally

Clone the repository:

```bash
git clone https://github.com/dataspex/dataspex-monetdb-grafana-data source.git

cd dataspex-monetdb-grafana-data source
```

Build the Go backend:

```bash
mage -v build:linux
```

Install the frontend dependencies:

```bash
npm install
```

Start the frontend development build:

```bash
npm run dev
```

In another terminal, start Grafana and MonetDB using Docker Compose:

```bash
npm run server
```

The Docker Compose environment starts three containers:

- Grafana, with the MonetDB data source plugin.
- MonetDB, providing a database for development and testing.
- A dataset container, which prepares example data.

The database container is the latest version of the 
MonetDB container image 
from [dockerhub](https://hub.docker.com/r/monetdb/monetdb). 
To connect to the database, use the default settings for MonetDB. 
See the example [data source](/provisioning/data sources/monetdb.yaml) 
for the values.

You can login to the running MonetDB instance by opening a shell in 
the running container. 
First, find the `CONTAINER_ID` by running `docker ps`. 
Then connect to that container and run `mclient`, the monetdb client tool:

```bash
user@localhost:~/git/dataspex-monetdb-grafana-data source $ docker exec -it CONTAINER_ID /bin/bash
[monetdb@74bccc25e6d3 /]$ mclient -d monetdb -u monetdb 
password:
Welcome to mclient, the MonetDB/SQL interactive terminal (Dec2025-SP5)
Database: MonetDB v11.55.11 (Dec2025-SP5), 'mapi:monetdb://74bccc25e6d3:50000/monetdb'
FOLLOW US on https://github.com/MonetDB/MonetDB
Type \q to quit, \? for a list of available commands
auto commit mode: on
sql>select count(*) from dataset;
+------+
| %1   |
+======+
| 3600 |
+------+
1 tuple
sql>select * from dataset limit 2;
+----------------------------------+--------------------------+
| thistime                         | value                    |
+==================================+==========================+
| 2026-12-14 18:27:39.710300+00:00 |                       33 |
| 2026-12-14 18:27:40.710300+00:00 |                       17 |
+----------------------------------+--------------------------+
2 tuples
sql>
```

Once the services are running, open Grafana in your browser and 
configure the MonetDB data source.

See the Docker Compose configuration and provisioning directory for 
additional details and examples.


You can find the MonetDB plugin in the "Administration" menu. 
Under "Plugins and data" select "Plugins".
Type "monetdb" in the Search field and you will see it.

![MonetDB plugin](/img/monetdb-plugin.png)

And you can add a new connections in the "Connections" menu under
"Add new connection". Again, search for "monetdb" to see:

![Add new connection](/img/add-new-connection.png)

When you select "MonetDB" you wil be presented with the "Readme":

![MonetDB plugin readme](/img/monetdb-plugin-readme.png)

You can find the configured data sources in the "Connections" menu
under Data sources:

![Data sources](/img/connections-data sources.png)

When selecting the MonetDB Data source, the settings page opens.
The defaults will do, but here you can change the configuration.
When done, click the "Save & test" button which
should tell the Data source is working:
![Settings](/img/connections-data sources-settings.png)

You can find the defined test dashboards in the "Dashboards" menu:

![Dashboards](/img/dashboards.png)

Clicking it should then show you the dashboard
with the time series panel with the test data.

![timeseries](/img/dashboards-monetdb-test-dashboard.png)


#### Testing example

The "provisioning" directory contains an example dasboard with 
the related data source and plugin definition to illustrate how to 
use this data source plugin. 
It uses data from a table called `dataset`. 
This table contains a timeseries for the period of one hour, 
ending at the moment the dataset was created. 
It contains datapoints for each second, a random integer. 
If needed, you could change the initial value of the "step" variable in 
the stored procedure in the 
[sql script](/provisioning/dataset/dataset.sql).

The dashboard is named "MonetDB-test-dashboard" and available on 
the dashboard menu. 
The data source is available at the connections > Data sources menu. 
You can add a new connection by searching for the "MonetDB" plugin.


### Contributing

We would love to see more developers involved in the development of 
this plugin!

There are many opportunities to contribute, including:

- Improving the SQL query editor.
- Adding tests and improving reliability.
- Exploring additional MonetDB and Grafana features.
- Improving documentation and providing usage examples.
- Reporting bugs and suggesting new functionality.

**Interested in helping?**

1. Browse the [GitHub repository](https://github.com/dataspex/dataspex-monetdb-grafana-data source).
2. Check the existing issues or open a new issue describing a problem or feature request.
3. Fork the repository and submit a pull request.
4. Share your experience and ideas with the community.

Bug reports, feature requests, documentation improvements and 
code contributions are all appreciated.

The goal is to build a useful and sustainable integration between 
MonetDB and Grafana, with an active community helping to shape its future.


## Authors

The MonetDB data source plugin was originally developed by Dataspex. 

Special thanks to the [MonetDB team](https://www.monetdb.org/) for 
developing and maintaining the MonetDB database system, and to 
the Grafana community for providing the plugin framework and ecosystem.

## License

This software is licensed under 
the [GNU General Public License v3.0 or later](LICENSE)
