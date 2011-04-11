JavaEE Inject is a wicket module that provides integration through Java EE 5 resource injection.
With JavaEE Inject you can use in your wicket components three annotations:

* @EJB
* @PersistenceUnit
* @Resource

## Documentation

* [[ How to use EJB annotation | How-to-use-@EJB-annotation-in-your-Wicket-components ]]
* [[ How to use PersistenceUnit annotation | How-to-use-@PersistenceUnit-annotation ]]
* [[ How to use Resource annotation | How-to-use-@Resource-annotation ]]

The old example projects with Wicket 1.3-compatible source:

* [[A sample application demonstrating the use of @EJB and @Resource | http://fdiotalevi.googlecode.com/files/wicket-ejb-sample-1.0.zip ]]
* [[A sample application demonstrating the use of @PersistenceUnit and @Resource | http://fdiotalevi.googlecode.com/files/wicket-persistenceunit-sample-1.0.zip ]]

The new examples are in the javaee-inject-parent project as javaee-inject-examples module. This example project is always maintained with the current version of Wicket (and Java EE).

## Latest release

You can always download the latest binary from the [[Sonatype Maven repository | http://oss.sonatype.org/content/groups/public/org/wicketstuff/javaee-inject/ ]].

## Maven configuration

You only need the following Maven dependency for using the library:
```xml
<dependency>
 <groupId>org.wicketstuff</groupId>
 <artifactId>javaee-inject</artifactId>
 <version>${wicketstuff.version}</version>
</dependency>
```

## Project maintainers

* [[ Filippo Diotalevi | http://www.diotalevi.com/ ]]
* Maris Orbidans
* [[ Peter Major | http://kir-dev.sch.bme.hu ]]