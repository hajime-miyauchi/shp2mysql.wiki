# Introduction

The result looks like this.

![](https://camo.qiitausercontent.com/f948935901e4b5e0dcac44e8483a4620dd4ccbf2/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e61702d6e6f727468656173742d312e616d617a6f6e6177732e636f6d2f302f32323336302f35313834313364392d373230352d383335352d383139392d3762336463306564313138632e706e67)

# Overview

* OS: CentOS Linux release 7.6.1810
* MySQL: 8.0.16

Install the tool ( [shp2mysql](https://github.com/hajime-miyauchi/shp2mysql) ).

```
$ wget https://github.com/hajime-miyauchi/shp2mysql/releases/download/v0.2/shp2mysql-0.2.tar.gz
$ tar xvfz shp2mysql-0.2.tar.gz
$ cd shp2mysql
$ ./configure
$ make
$ sudo make install
```

Prepare the data. Data is downloaded from [Natural Earth](https://www.naturalearthdata.com/) . There are several types, but this time I will use [1: 110m Cultural Vectors](https://www.naturalearthdata.com/downloads/110m-cultural-vectors/) .

```
$ wget https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/110m/cultural/ne_110m_admin_0_countries.zip
$ unzip ne_110m_admin_0_countries.zip
```

Create the database to be imported.

```
$ mysql -u root -p
mysql> CREATE DATABASE geotest;
```

Convert the data and perform the import.

```
$ shp2mysql ne_110m_admin_0_countries.shp > ne_110m_admin_0_countries.sql
$ mysql -u root -p geotest < ne_110m_admin_0_countries.sql
```

The result can be confirmed with the following SQL.

```
SELECT * FROM geotest.ne_110m_admin_0_countries;
```
