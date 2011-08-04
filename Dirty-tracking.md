It's often desirable to know whether or not an observable data structure has been modified since some particular point in time, typically so you can prompt the user to save their changes.

== Method 1

[This jsFiddle.net example](http://jsfiddle.net/b3ky5/) shows how you can create a generic `changeTracker` class that, given an object graph, uses a hash function to notice changes to any part of that object graph. The change tracker will update its state automatically when any observable values change.

It also gives you a way to mark the current state as "clean", perhaps after you know the user has saved their changes. Then, the state will be regarded as "dirty" only when another change occurs.
