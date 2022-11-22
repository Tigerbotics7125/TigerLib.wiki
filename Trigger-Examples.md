# Trigger

Essentially a `Trigger` can be though of as a button, such as one on a gamepad, they can "activate" based on different conditions, execute `Command`s when activated, and be collected into groups, allowing tight control over what they can execute, and when.

## Setup

First things first; this class requires the library to be setup properly, check [Setting Up The Library](some link) first!

## Example - Simple Command Execution

Lets start with a simple example, say our robot has an arm, and when we press the `a` button on our controller, we want the arm to run its "goUp" `Command`.
```java
// initialize our "controller", trigger and subsystem.
XboxController xbox = new XboxController(0);
Trigger t = xbox.a();
Arm armSubsystem = new Arm();

// tell the trigger that when it activates, to run the "goUp" command.
t.trigger(armSubsystem.goUpCommand);
```
Now whenever the `a` button is pressed, it will execute the "goUp" `Command`.