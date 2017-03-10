# How to use the **trigger** and **on** methods

To register and send data through the trigger and on method one must register an event to a dom element.  The Document object will be used in this example.

Assuming you've included the jquery-facade library, include the scalajs-dom library in the project's build.sbt

```
libraryDependencies += "org.scala-js" %%% "scalajs-dom" % "0.9.1"
```

or

```
libraryDependencies ++= Seq(
  other libraries you need,
  "org.scala-js" %%% "scalajs-dom" % "0.9.1",
  more libraries you need
)
```

Import the dom library into the scalajs application

```
import org.scalajs.dom
```
register the event in the main method of the scalajs application

```
$(dom.document).on("my-custom-event", (eventObject: JQueryEventObject, data: Any) => {
  //Match data on what is required
  //for this example it will be a string
  data match {
    case msg: String => println(msg)
  }
});
```

trigger the event

```
$(dom.document).trigger("my-custom-event", "Hello World!!!")
```

Hello World!!! should be printed in the javascript console.