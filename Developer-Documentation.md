### Requirements

1. [maven](http://maven.apache.org)
2. A recent version of the [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

### Core concepts
A csidex experiment provides abstractions for the following key concepts: a Server, many Clients / Participants partitioned into Groups, and a Facilitator that drives the experiment, sending custom commands to the experiment Server. Some examples of custom commands:

1. advance all connected clients and participants to the next round of the experiment
2. begin a dedicated communication round
3. show instructions, quiz pages, or any custom interface (e.g., an embedded trust game, voting screen, or survey)

The Server is a command-line application, whereas the Clients and Facilitators are graphical clients that are typically delivered across the network using Java WebStart and configured to connect to the Server.  NOTE: Due to the recent security issues with Java WebStart, extra steps must be taken to get Java WebStart applications to deploy and install properly. You can either sign your generated jars with a code signing certificate or [add a site exception](http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/security/exception_site_list.html) to each client machine where you will be running your experiments.

