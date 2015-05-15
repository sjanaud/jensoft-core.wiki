### JenSoft Java Library

JenSoft is a pure java framework to make java charts components. API provides a complete charting solution for your Swing or Web Application. It provides advanced features you've come to expect with minimal integration efforts. Framework gives developers a very flexible toolkit solution for a wide variety of java chart and data visualization needs. The API can be used in many businesses such as reporting, health, finance or science and technology softwares. 

### Components

Framework provides data oriented plug-ins for most of commons charts components: Curve or Line, Plot or Scatter, Area, Stacked Area, Bar Symbol, Stacked Bar Symbol, Point Symbol,Stock, Pie, Pie 3D, Donut2D, Scan, Legend, Cloud points, Real time.You can easily extend and override components to meet your needs. 

### Deploy

Deploy Desktop or Server Apps : use in desktop application and benefits off all swing chart API with very rich interaction and high level user and developer control on Desktop standalone app or client web start or applets. Deploy in a web container and process charts images through network according to framework server components. Create Chart REST server or produce image chart for PDF documents. 

### JenSoft Core Dependency

```xml
<dependency>
	<groupId>org.jensoft</groupId>
	<artifactId>jensoft-core</artifactId>
	<version>2.0.4</version>
</dependency>
```

### Create chart view

You can browse jensoft samples to see all available samples and inspire your own charts views.

```java
public class MyView extends View {

   public MyView(){
       //register projection
       //register plugins
   }
}
```