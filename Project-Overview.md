Startpunkt und wo er anfangen muss im Code zu gucken
Zu wichtigsten Bestandteilen Verbindungen herstellen (Einlesen, Verarbeiten, Senden)
CSV Daten
Lizenzen

# Project Title

This file contains an overview of the Code of "Notifires" - a startup that offers personalized routing with fire notifications.

The lecture "Data Analytics in an Internet of Things Context" covers contents in terms of Big data and Internet of Thiings (IoT) solutions. Example projects were the development of WhatsApp with Kafka and the Co2 pollution of car models with Kafka and Spark.

The learned contents were adapt to use cases invented by student groups. Notifires is the solution developed in this project, which allows the user on the one hand to insert routes and on the other hand to see danger information of forest fires and how big they are.

## Getting Started

To try the demo the user has to run the class _BackEnd_ and afterwards run the Website including the map by run localhost:4567 in the Browser. Thereby the user can click two points on the map (they have to be on streets) to see if there is fire on the route.

## Prerequisites

* Java 8 or higher 
* Maven 3 or higher (http://maven.apache.org/)

## Test the project

As already explained the user can test the project by insert routes. The user should different routes (long and short) in different areas (Close to forest and in cities) to see the difference and the fire notifications.

## Major classes and functions of this project

The core functions for routing are in _BackEnd_ class, _GraphhopperHelper_ class and the _index_ html file. _BackEnd_ includes two main functions that are used for the Grid Calculation. First `distanceInKm` calculates the distance of two coordinates - by commiting Longitude and Latitude of the coordinates - that are needed to seperate the map into commensurate cluster. Second with `calculateCluster` the output of `distanceInKm` (horizontal maximum length) is used to divide the map into the cluster. Further `calculateCluster` sorts the fires into the right cluster.

A JavaPairRDD uses `calculateCluster` to sort the coordinates into a Cluster and map the Cluster to the hectare of the forest fire to know how big the fire is. By using the the ClusterID the fires in the same cluster get reduced to the cluster.

The _post_ method is used to get start and destination coordinates from the webbrowser in a json. The json gets converted into a gson to process it in java. In the post method `bestPath` is called (which is in the _GarphopperHelper_ class) to find out which coordinates of the route are in a danger / fire Cluster. Finalley the gson gets back converted to a json and gets send back to the webbrwoser.

**Define Cluster:**
![](http://i.imgur.com/O5t1z9Z.jpg)

The _GraphhopperHelper_ gets the start and endpoints an calculates the waypoints.

The _index_ html contains the map with some additional information of start points, destination points, method and click counter. The map is used to define the the start and destination points by clicking on it and get the route and fire spots back.

## Architecture

![](http://i.imgur.com/cElHbNX.jpg)

Dropwizard - The web framework used
Maven - Dependency Management
ROME - Used to generate RSS Feeds
Contributing

Please read CONTRIBUTING.md for details on our code of conduct, and the process for submitting pull requests to us.

Versioning

We use SemVer for versioning. For the versions available, see the tags on this repository.

Authors

Billie Thompson - Initial work - PurpleBooth
See also the list of contributors who participated in this project.

License

This project is licensed under the MIT License - see the LICENSE.md file for details

Acknowledgments

Hat tip to anyone who's code was used
Inspiration
etc

Simple Apache Spark Examples
=============

Requirements
======
To build, you need 

* Java 8 or higher 
* Maven 3 or higher (http://maven.apache.org/)

Setup
======
Before cloning this repository, be sure to enable automatic conversion of CRLF/LF on your machine using "git config --global core.autocrlf input". For more information, please  refer to http://help.github.com/dealing-with-lineendings/

