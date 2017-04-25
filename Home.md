# Geo-location project using Apache Spark and Pig

In this project we will be using Spark and Pig to create Geo-location clustering on many different datasets of spatial locations using a k-means algorithm.

## What does that mean?
k-means clustering is an unsupervised learning algorithm that works to divide n points into k clusters, where each point is stored at the closest cluster centroid (smallest distance). This works to partition the data points into k distinct sets (or clusters). The distances of each point are then averaged for each cluster, and this repeats until convergence (it no longer changes). This minimizes the distance between each point and its respective cluster.

We will be implementing this algorithm for location data given longitude and latitude data.
