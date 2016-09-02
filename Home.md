# Introduction
Simple Storage library is an easy and simple way to isolate file system operations and make it easy to unit test code without the need for actual file access.
# Objective
The objective of this library is to help developers create libraries faster and unit test these libraries easier without compromizing the required functionality.
# Structure
The library consists of the following:
## IStorage Interface
This is the main interface which provides the supported functionality.
## FileStorage Class
An implementation of the IStorgae interface which will deal with physical file system. Use this implementation in your application/library production operations.
## MemoryStorage Class
An implementation of the IStorgae interface which uses memeory to simulate a real file system. It is useful to use this implementation in Unit Tests.
# How to use
* Get the library nuget package using the command `Install-Package ArafatHegazy.SimpleStorage`
* Reference the IStorage interface in your application.
* Use the FileStoage implementation in production. You can also provide your own implementation.
* Use MemeoryStorage implementation in Unit Tests

# Limitations
* The MemoryStorage does not support wildcard notation.

# Possible enhancements
A number of enhancements can be added.
* Support binary files.