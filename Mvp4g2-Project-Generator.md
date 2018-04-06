# MVP4G2 Project Generator

## Motivation

Setting up a Mvp4g2 project can be hard. There are a lot of things to do before it is possible to run the project and
check wheather it is working or not. To improve the set up process, we created a
[Mvp4g2 project generator](http://www.mvp4g.org/gwt-boot-starter-mvp4g2/GwtBootStarterMvp4g2.html). Once you have
configurated and generated the project, you will get a zip file containing the ready to import Mvp4g2 project.

Keep in mind, Mvp4g2 helps you to structure your application. Navigation, history and confirmation will work. It is not
a widget library. So, the views are nearly empty. It is up to you to implement the views.

**Note:**

The implementation of the generator uses Mvp4g2, GXT and is based on GWT 2.8.2! The generated project requires in this
version GWT 2.8.2 and Java 8. The generated Mvp4g2 source code will work with J2CL / GWT 3 once all dependies to GWT 
2.8.2 are replaced. You have to choose a widget set, that will work with J2CL / GWT 3.

**This generator nor Mvp4g2 will make any source code compatible with J2CL / GWT 3.**

## Configuration

### Project Meta Data

In this field set you can define the Group Id, the Artifact Id and GWT version of the project.

![Project Meta Data](https://github.com/mvp4g/mvp4g2/blob/master/etc/wiki/images/ProjectMetaData.png)

#### Group Id

The group id is used as group id inside the POM. Also it will be used as the name of the package. The group id can not
be empty. You can enter letters [a - z], numbers [0 - 9] and dots [.].

#### Artifact Id

The artifact id is used as artifact id inside the POM. It is also used as the name of the GWT module. The group id can
not be empty. You can enter letters [a - z, A - Z] and numbers [0 - 9].

#### GWT Version

The GWT version of the generated project. Currently the generator supports only GWT 2.8.2.

**Importnat note:** Mvp4g2 requires Java 8!

### Application Meta Data

In this field set you can define which features of Mvp4g2 are generated into the project.

![Project Meta Data](https://github.com/mvp4g/mvp4g2/blob/master/etc/wiki/images/ApplicationMetaData.png)

#### Application Loader

If checked, a [Application Loader](https://github.com/mvp4g/mvp4g2/wiki/02.-Application-Loader) will be added to the project.

#### Debug Support

if checked, the [Debug](https://github.com/mvp4g/mvp4g2/wiki/03.-Defining-an-Event-Bus#logs) annotation will be generated inside the event bus.





