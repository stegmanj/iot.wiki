# Project Title

This file contains an overview of the Code for "Notifires", which is a startup that offers personalized routing with fire notifications.

The lectures from the "Data Analytics in an Internet of Things Context" covered a range of knowledge and materials in terms of Big data and Internet of Things (IoT) solutions. Also, example projects were demonstrated in class on the development of WhatsApp (with Kafka) and the Co2 pollution of car models (with Kafka and Spark).

By going through the lectures and demonstrations done in class students were able to use these contents in order to adapt to use cases created by them in groups as a class project. Notifires is the solution developed in this project, which allows the user on the one hand to insert routes and on the other hand to see danger information of forest fires and how big they are.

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

The _GraphhopperHelper_ gets the start and endpoints and calculates the fastest waypoints.

The _index_ html contains the map with some additional information of start points, destination points, method and click counter. The map is used to define the the start and destination points by clicking on it and get the route and fire spots back.

## Architecture

![](http://i.imgur.com/cElHbNX.jpg)

### Authors

* Brede, Niklas
* Emde, Markus
* Hofer, Lukas
* Neuberger, Oliver
* Stegmann, Jannis
* Wang, Eric

### License

Copyright [2017] [Niklas Brede, Markus Emde, Lukas Hofer, Oliver Neuberger, Jannis Stegmann, Eric Wang]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.


