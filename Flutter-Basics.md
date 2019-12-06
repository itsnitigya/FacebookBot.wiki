Let's understand the default flutter code.

# Import statements
This is where we import all the packages necessary for our flutter application.

```
import 'package:flutter/material.dart';
```

# Main

This is just starting point of our application , here we are calling our root widget , this is just like int main() in C or public static void main() in Java

```
void main() => runApp(MyApp());
```

# Root Widget

This is root widget of your application , **Title** property of the home page is being set as _Flutter Demo Home Page_ and under **Theme** we have color scheme as _blue_.

```
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(   
        primarySwatch: Colors.blue,
      ),
      home: MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}
```

# Home page 
This is the **Homepage** that will contain the body and other widgets in our application.

Here MyHomepage is a **statefulWidget** , which means the State of the homepage can be changed at anytime during the lifetime of our application, here we change the state when we click the button and increase the counter. 

```
class MyHomePage extends StatefulWidget {
  MyHomePage({Key key, this.title}) : super(key: key);
  final String title;
  @override
  _MyHomePageState createState() => _MyHomePageState();
}
```

Lets look at different **components** on the homepage and see what they are doing.

The **onPressed** property will call the function which will increment our counter , and we add an icon on the button , by giving the icon to the child.

```
floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ),
```

This function will increment the counter and **SetState** will update the the value of the counter , so that our application will reflect the changes.

```
int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }
```

We will use the **Text Widget** to display the value of the counter , that will be updated everytime we click the button.

```
children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.display1,
            ),
          ],
```
We encourage you guys to play around with the code , make some changes and see what happens.

Check out this [tutorial](https://www.youtube.com/watch?v=MNMtc7Bas-s) to learn more.

# Sources to refer to:

## Flutter Widget Catalog:
Provides all the details about widgets available for UI development. It can be referred [here](https://flutter.dev/docs/development/ui/widgets).

## Cookbook:
This [cookbook](https://flutter.dev/docs/cookbook) contains recipes that demonstrate how to solve common problems while writing Flutter apps. Each recipe is self-contained and can be used as a reference to help you build up an application.

## Videos:
- Flutter Channel: https://www.youtube.com/channel/UCwXdFgeE9KYzlDdR7TG9cMw/about
- Tutorial by Smartherd: https://www.youtube.com/playlist?list=PLlxmoA0rQ-Lw6tAs2fGFuXGP13-dWdKsB
