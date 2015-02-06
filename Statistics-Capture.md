# Introduction

Statistics Capture is a JBombardier feature which allows you to gather external information during your test execution.  It is a very open and flexible feature, allowing you to bring pretty much anything into the test, and then recorded in the test reports.

Here are some examples to get you thinking about how it might come in handy:
* Capturing GC events during test execution, so you can attempt to correlate them to performance spikes or just to see how much garbage you are creating over time
* Grabbing data from a JMX source - for example extracting queue sizes from an MQ to see how big your queues are growing during the test
* Extracting events from a LoggingHub event stream to capture any WARNING or SEVERE events that occur during the test run that might indicate problems during the test
* Scraping the results of a web admin interface in your system to extract some custom information

# How-to

We'll cover a few different options - there are a few out-of-the-box captures, and then we'll explain how to build your own from scratch.

* Extracting data from events from LoggingHub
* Extracting data via JMX
* Building your own capture plugin to grab some data via HTTP

## Logging Hub

JBombardier has a built in capture plugin for logging hub.



