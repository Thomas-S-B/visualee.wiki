Welcome to the visualee wiki.
### What is visualee?
todo

### How to include visualee in your mavenproject
There are two ways:

1. Own build
Simply clone this project and build it.

2. Using repository
You can use a ready to use visualee-plugin. Add this to your pom:
```xml
<pluginRepositories>
        <pluginRepository>
          <id>strullerbaumann-ftp</id>
          <name>Visualee Repository</name>
          <url>http://www.struller-baumann.de/maven2</url>
        </pluginRepository>
      </pluginRepositories>
```
Example plugin-definition/configuration:
```xml
      <plugin>
        <groupId>de.strullerbaumann</groupId>
        <artifactId>visualee</artifactId>
        <version>0.15</version>
        <configuration>
           <outputdirectory>visualee</outputdirectory>
           <graphs>
              <graph>
                 <name>graphInjectClasses</name>
                 <distance>200</distance>
                 <linkdistance>120</linkdistance>
                 <gravity>20</gravity>
                 <graphsize>800</graphsize>
                 <fontsize>110</fontsize>
              </graph>
              <graph>
                 <name>graphEJBClasses</name>
                 <distance>300</distance>
                 <gravity>30</gravity>
                 <graphsize>900</graphsize>
              </graph>
           </graphs>
        </configuration>
        <executions>
           <execution>
              <phase>process-resources</phase>
              <goals>
                 <goal>visualize</goal>
              </goals>
           </execution>
        </executions>
     </plugin>
```
The visualization will be generated in a project outputdirectory called "visualee".

It's possible to configure the graphs individually. The attributes are:
- distance 
- linkdistance 
- gravity 
- graphsize 
- fontsize (in percent) 

The graph-name is the name of the generated files.
- graphOnlyCDIJPA 
- graphAllClasses 
- graphEventObserverClasses 
- graphEJBClasses 
- graphInstanceClasses 
- graphInjectClasses 
- graphProducesClasses 
- graphInstanceProducesClasses 
- graphInjectInstanceProducesClasses 
- graphResourcesClasses 
- graphJPAClasses 

### How to use visualee
todo