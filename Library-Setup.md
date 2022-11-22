# Library Setup

Some classes inside TigerLib require initial setup, or periodic updates, thankfully TigerLib provides a simple way to do this in just two methods added to your main `TimedRobot` class.

## Library Initialization

Inside of `TimedRobot.robotInit()` add the following snippet:
```java
@Override
public void robotInit() {
    TigerLib.init();
    // ... other code
}
```

Inside of `TimedRobot.robotPeriodic()` add the following snippet:
```java
@Override
public void robotPeriodic() {
    TigerLib.periodic();
    // ... other code
}
```

Congrats! You have now successfully setup TigerLib and it should all run properly.