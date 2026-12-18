Scenic View
===========

Scenic View is a JavaFX application designed to make it simple to understand the current state of your application scenegraph, and to also easily manipulate properties of the scenegraph without having to keep editing your code. 
This lets you find bugs, and get things pixel perfect without having to do the compile-check-compile dance.

[![Scenic View Screenshot](http://fxexperience.com/wp-content/uploads/2014/08/scenicView1.png)]()

## Build status

Builds for JDK 21 for Windows, Linux, and MacOS are built by GitHub Actinos. The status of these builds is shown below:

| Platform | Download for JDK 21                                                                           |
|----------|-----------------------------------------------------------------------------------------------|
| Windows  | [Download](https://download.jonathangiles.net/downloads/scenic-view/scenicview-21-win.zip)    |
| MacOS    | [Download](https://download.jonathangiles.net/downloads/scenic-view/scenicview-21-mac.zip)    |
| Linux    | [Download](https://download.jonathangiles.net/downloads/scenic-view/scenicview-21-linux.zip)  |

You can also download platform-independent releases [JDK 8](https://download.jonathangiles.net/downloads/scenic-view/scenic-view-8.7.0.zip) and [JDK 9](https://download.jonathangiles.net/downloads/scenic-view/scenic-view-9.0.0.zip).

## Java Version

Scenic View has releases for JDK 8, JDK 9, JDK 11, JDK 21, and JDK 26+:

- The JDK 8 release is in maintenance mode. No active development is ongoing, and the code exists in the jdk8 branch.
- The JDK 9 release is deprecated, and developers are encouraged to use either the JDK 8 release or the JDK 11 release.
- The JDK 21 releases are the actively developed branch, and the code exists in the master branch.
- JDK 26+ support: Requires JavaFX 23+ (available as separate SDK). Build with `./gradlew build -PjavafxVersion=23.0.1`.

For more information about JavaFX, see https://openjfx.io/openjfx-docs/.

## Scenic View for JDK 11+

### How to build

Install a valid Java 21+ version, and set `JAVA_HOME` accordingly.

The project is managed by gradle. By default it uses JavaFX 23.0.1 (can be overridden with `-PjavafxVersion=23.0.1`).

To build the project, type:

	./gradlew build

To build a custom runtime image for your platform (includes JDK + JavaFX), type:

	./gradlew jlink

You can also create a zipped version of that image for distribution:

	./gradlew jlinkZip

### Using Scenic View

#### Stand-alone application

Download the Scenic View custom image for your platform from the above links. Unzip and then run: 

	cd build/scenicview/bin
	./scenicView

Also, you can clone or download this project, and run Scenic View as stand-alone application:

	./gradlew run

or if you build a custom image:

	cd build/scenicview/bin
	./scenicView

Then run a JavaFX application and it will be detected by Scenic View.

Alternatively, you can also run the `scenicview.jar` in any platform, providing that JDK 21+ and JavaFX SDK 23.0.1 are installed:

	cd build/libs/
	java --module-path /path-to/javafx-23.0.1-sdk/lib --add-modules javafx.web,javafx.fxml,javafx.swing,javafx.graphics,javafx.controls -jar scenicview.jar

### RMI Network Configuration

Scenic View uses RMI to communicate between the Scenic View application and the target JavaFX application. By default, RMI uses the system's hostname/IP address to create stubs, which can cause connection issues when:

- The target application is running on a different IP than expected
- The system has multiple network interfaces
- Running in containerized or VM environments

**Solution**: Both Scenic View and the target JavaFX application must be started with `-Djava.rmi.server.hostname=127.0.0.1` to force RMI to use localhost for communication.

#### Starting the target JavaFX application:
```bash
java -Djava.rmi.server.hostname=127.0.0.1 \
     --module-path /path/to/javafx-sdk/lib \
     --add-modules javafx.controls,javafx.fxml,javafx.web \
     -jar your-app.jar
```

#### Starting Scenic View:
When using the jlink-built distribution:
```bash
# The built-in scenicView launcher already includes -Djava.rmi.server.hostname=127.0.0.1
./build/scenicview/bin/scenicView
```

When running from source with a system JDK + JavaFX:
```bash
java -Djava.rmi.server.hostname=127.0.0.1 \
     --module-path /path/to/scenicview.jar:/path/to/javafx-sdk/lib \
     --add-modules javafx.controls,javafx.fxml,javafx.graphics,javafx.base,javafx.web,javafx.media,javafx.swing \
     -m org.scenicview.scenicview/org.scenicview.ScenicView
```

**Note**: The jlink-generated launcher (`build/scenicview/bin/scenicView`) includes the RMI hostname fix automatically. If you're using the Gradle `installDist` task, the generated `scenic-view` script also includes this fix.

##### Notes

- Scenic View will detect JavaFX applications running on Java 9, 10 or 11. 

- If the JavaFX application runs from a custom image (created via `link` or `jpackage`), it won't
have access to some required tools that are available when it runs from a regular JDK, and Scenic View won't be
able to find it.

#### As a dependency

You can add `scenicview.jar` as a dependency to your JavaFX application. Since this jar doesn't include 
the JavaFX dependencies, you should add them to your project, in case these weren't included yet.

For instance, if you are running a gradle project, add the jar to a `libs` folder, then add it to the `build.gradle` file, like:

        plugins {
            id 'application'
            id 'org.openjfx.javafxplugin' version '0.1.0'
        }

        repositories {
            mavenCentral()
        }

        dependencies {
            implementation files('libs/scenicview.jar')
        }

        javafx {
            version = '23.0.1'
            modules = ['javafx.web', 'javafx.fxml', 'javafx.swing', 'javafx.graphics', 'javafx.controls']
        }

and also add it to the `module-info.java` file requirements:

        requires javafx.controls;
        requires javafx.fxml;
        requires javafx.graphics;
        requires transitive javafx.web;
        requires transitive javafx.swing;

        requires org.scenicview.scenicview;

Finally, you can run it from the application class:

        Scene scene = new Scene(root);
        stage.setScene(scene);
        stage.show();
        
        ScenicView.show(scene);

## License

GNU General Public License v3.0-or-later

## Contributing

This project welcomes all types of contributions and suggestions. 
We encourage you to report issues, create suggestions and submit pull requests.

Please go through the [list of issues](https://github.com/JonathanGiles/scenic-view/issues) 
to make sure that you are not duplicating an issue.
