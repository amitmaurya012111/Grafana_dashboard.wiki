                                                                
# Installation Guide

TIG stack is a group of powerful open-source monitoring tools, Telegraf, InfluxDB and Grafana where: 

* [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) is an open-source server agent for collecting and sending matrics and events from databases, systems, and IoT sensors. 

* [InfluxDB](https://www.influxdata.com/) is an open-source time series database and provides datastore for metrics, events, and real-time analytics. 

* [Grafana](https://grafana.com/docs/) is a data visualisation and monitoring tool and supports time series datastores such as Graphite, InfluxDB, Prometheus, Elasticsearch. 

TIG stack can be used for monitoring system metrics such as memory, disk, logged in users, system load, swap usage, system uptime, system processes. 

## Install and Setup TIG on Ubuntu 20.04
For each component we need to do the installation. 
### 1. Install Telegraf:
Simply copy the command below one by one for binary installer and paste it in terminal- 

    wget https://dl.influxdata.com/telegraf/releases/telegraf_1.14.3-1_amd64.deb 

    sudo dpkg -i telegraf_1.14.3-1_amd64.deb 

    systemctl enable --now telegraf 

    systemctl status telegraf 

Below screen can be seen after successfully running above four command. 

<img width="451" alt="Screenshot 2022-07-15 151644" src="https://user-images.githubusercontent.com/89235386/179449698-bde45f57-0510-4964-be39-5eb815ca9688.png">

### 2. Install Influxdb:

Run the following command below in terminal for installation- 

    wget https://dl.influxdata.com/influxdb/releases/influxdb_1.8.0_amd64.deb 

    sudo dpkg -i influxdb_1.8.0_amd64.deb 

    systemctl enable --now influxdb 

Below screen can be seen after successfully running above four command. 

<img width="448" alt="Screenshot 2022-07-15 153123" src="https://user-images.githubusercontent.com/89235386/179449843-f544b002-11fa-489c-b0d8-c3c13b98b38d.png">

### 3. Install Grafana:

Run the following command below in terminal for installation- 

    sudo apt install –y adduser libfontconfig1 

    wget https://dl.grafana.com/oss/release/grafana_7.0.1_amd64.deb 

    sudo dpkg -i grafana_7.0.1_amd64.deb 

    systemctl daemon-reload 

    systemctl enable --now grafana-server 

Below status can be seen after running above commands 

<img width="449" alt="Screenshot 2022-07-15 155254" src="https://user-images.githubusercontent.com/89235386/179450937-f8d10185-1bdb-414a-bf08-abf9d9eb226c.png">

### 4. Configure Influxdb to store system metrics collected by Telegraf:

We will create InfluxDB database for storing the time series metrics to be collected by the Telegraf agent. Connect to InfluxDB using the ‘influx’ client command. 

Type ‘influx’ and hit enter

<img width="407" alt="Screenshot 2022-07-15 160133" src="https://user-images.githubusercontent.com/89235386/179451064-d06d1222-6b72-409c-b413-b567c5e123c8.png">

Next, create InfluxDB database. In this demo, I have created a database called ‘telegraf’ and a database user called ‘telegraf’. Type the commands below on your terminal: 

    create database telegraf 

    create database user telegraf with password ‘myP@SSword’ 

    grant all on telegraf to telegraf 

    show databases 

<img width="324" alt="Screenshot 2022-07-15 161245" src="https://user-images.githubusercontent.com/89235386/179451157-9d6422f9-747d-4a8a-82b5-4e4031e598a5.png">

Type ‘exit’ and press Enter to exit influx window. 

Exit InfluxDB and verify the connection to the database using the credentials created above by typing command: 

    influx –username ‘telegraf’ -password ‘’ -database telegraf 

Enter the password I.e., myP@SSword. If all goes well, you should get InfluxDB prompt;

<img width="449" alt="Screenshot 2022-07-15 162501" src="https://user-images.githubusercontent.com/89235386/179451322-22499ee1-11a3-44d8-b3af-ac5e3c31cde1.png">

### 5. Configuring Telegraf to collect system Metrics 

Telegraf is a plugin-driver server agent basically made up of four distinct plugin types: 

* Input plugins collect metrics from the system, services 

* Processor plugins transform, decorate, and/or filter metrics 

* Aggregator Plugins create aggregate metrics (e.g., mean, min, max, quantiles, etc.) 

* Output Plugins write metrics to various destinations such as InfluxDB in our case 

/etc/telegraf/telegraf.conf   is the default path for Telegraf configuration file. 

Open telegraf.conf in vi editor and do the changes in plugins as required. Link for telegraf.conf text file is already attached below with most of the plugins in working state. 
[Telegraf.conf](https://docs.google.com/document/d/1nV_0XLb54YKn2q_L9Qa0xhDBDpM1tm8i0sD4hULAjMs/edit)

For further configuration of telegraf.config file go to [Telegraf administration configuration](https://docs.influxdata.com/telegraf/v1.10/administration/configuration/)

Restart and check status of telegraf after modifications of telegraf.conf file by typing below commands; 

    systemctl restart telegraf 

    systemctl status telegraf 

### 6. Configure Grafana to display Influxdb/Telegraf Metrics 

We can access Grafana web interface, https://server-ip-or-hostname:3000/. On the login page, type admin for both username and password. Reset the password and proceed to grafana web interface.

### Add influxdb Data source: 

1) In grafana go to setting->Data Source->Add data source. 

<img width="451" alt="Screenshot (99)" src="https://user-images.githubusercontent.com/89235386/179452638-4b3c0620-68cb-4c02-b582-5f38a14b4a41.png">

2) Choose InfluxDB as datasource 

<img width="451" alt="Screenshot (100)" src="https://user-images.githubusercontent.com/89235386/179452760-7e6d9833-23c2-49cd-b820-6e2bf2622bb1.png">

3) In setting page set the following data as 

    Name = InfluxDB 

    Query language = InfluxQL 

    URL = https://localhost:8086/

<img width="451" alt="Screenshot (178)" src="https://user-images.githubusercontent.com/89235386/179453771-c43bcfad-dedb-4720-b55d-cf4bcc77c5a2.png">

   Database = telegraf 

   User= telegraf 

   Password= myP@SSword 

<img width="451" alt="Screenshot (177)" src="https://user-images.githubusercontent.com/89235386/179454260-9b157157-5b84-45da-ae4e-4da55eba196d.png">


4) Click save and test. 

### 7. Create Grafana Telegraf Dashboard

In grafana import dahborad by clicking on import and upload json file.

<img width="451" alt="Screenshot (173)" src="https://user-images.githubusercontent.com/89235386/179455720-02607c9b-19ea-49cd-96ad-206238c87c8b.png">








