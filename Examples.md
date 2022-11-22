# Trigger

Essentially a `Trigger` can be though of as a button, such as one on a gamepad, they can "activate" based on different conditions, execute `Command`s when activated, and be collected into groups, allowing tight control over what they can execute, and when.

## Example - Simple Command Execution

Lets start with a simple example, say our robot has an arm, and when we press the `a` button on our controller, we want the arm to run its "goUp" `Command`.
```java
// initialize our "controller", trigger and subsystem.
XboxController xbox = new XboxController(0);
Trigger up = xbox.a();
Arm armSubsystem = new Arm();

// tell the trigger that when it activates, to run the "goUp" command.
up.trigger(armSubsystem.goUpCmd());
```
Now whenever the `a` button is pressed, it will execute the "goUp" `Command`.

## Example - Simple Command Group

Lets also add a trigger for our arms hypothetical "goDown" `Command`:
> Note: We are building upon each example, so assume code written above is available below.
```java
Trigger down = xbox.b();
down.trigger(armSubsystem.goDownCmd());
```

Lets go ahead and combine these in a `TriggerGroup` so they can be managed together.
```java
TriggerGroup armGroup = new TriggerGroup();
// you can either use chained TriggerGroup.enroll calls, or Trigger.join calls from each Trigger.
armGroup.enroll(up);
down.join(armGroup);
```

One purpose for doing this is because both `Trigger` and `TriggerGroup` extend `Sendable` allowing them to be turned into dashboard objects,
which can be more useful when similar `Trigger`s are grouped.

`TriggerGroup` also allows you to enable and disable all enrolled `Trigger`s; this is shown in the next example.

## Example - disabling / enabling Triggers with a Trigger.

Lets also say that we have a climber, but the climber can't run while the arm is moving.
The easiest solution to this problem is another `Trigger`!
We will create a trigger that disables our arm triggers when we need to run the climber.
```java
Climber climbSubsystem = new Climber();
Trigger climb = xbox.x();
// Create a Trigger using a lambda expression, to trigger when the climber is not running.
Trigger climbNotRunning = new Trigger(climbSubsystem.climbCmd().isFinished()).activate(ActivationCondition.ON_RISING);

// create an anonymous command that disables / enables the group.
// note that a trigger can trigger more than one command.
climb.trigger(climbSubsystem.climbCmd());
climb.trigger(new InstantCommand(() -> armGroup.disable()));
climbNotRunning.trigger(new InstantCommand(() -> armGroup.enable()));
```

## Example - Creating `Trigger`s with different `ActivationCondition`s

By default a `Trigger`s `get()` method will always return true, when the `getAsBoolean()` method returns true (assuming the `Trigger` is enabled).
This behavior can be changed using `Trigger.activate(ActivationCondition)` which will change the activation condition.

The current `ActivationCondition`s are as follows:
* `WHILE_LOW` - while input is false.
* `WHILE_HIGH` - default - while input is true.
* `ON_FALLING` - when input becomes false.
* `ON_RISING` - when input becomes true.
* `ON_TRANSITION` - when input changes state.

```java
Trigger t = xbox.a();
t = t.activate(ActivationCondition.ON_RISING);
```

