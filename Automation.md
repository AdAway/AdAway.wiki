# Sending Commands to AdAway

## Concept

AdAway application can receive commands from other Android application.

To do so, it first requires to:

- Request a custom permission defined by AdAway named `org.adaway.permission.SEND_COMMAND`
- Send a broadcast intent to AdAway with the command to apply
  - The intent action must be `org.adaway.action.SEND_COMMAND`
  - The intent must have an extra String to specify the command where its key is `COMMAND` and its value the command name (in uppercase).
  - The intent package must be specified to `org.adaway` on modern Android versions (4.0+) for security reason.

The currently available commands are:

- `START` to enable ad-blocking,
- `STOP` to disable ad-blocking.

All available commands can be found [here](https://github.com/AdAway/AdAway/blob/master/app/src/main/java/org/adaway/broadcast/Command.java).

_Note:_ In order to request the custom permission, the automation application must declare it in its manifest. This might require an update from its developer. Until it is done, check the compatibility mode below.

## Compatibility mode

If your automation application does not declare the AdAway custom permission, you still can use the _compatibility mode_.

This mode consist in installing the AdAway Automation application that will catch the broadcast intent with your command and safely forward them to AdAway application. So instead of sending command to AdAway, you must send command the AdAway Automation application by sending a broadcast intent:
 
  - The intent action must be `org.adaway.action.SEND_COMMAND_INSECURE`
  - The intent must have an extra String to specify the command where its key is `COMMAND` and its value the command name (in uppercase).
  - The intent package must be specified to `org.adaway.automation` on modern Android versions (4.0+) for security reason.

_Note:_ Compared to the default integration, action and package of the intent are different. Only the command extra is the same.

### Example: Tasker

Below are the demonstration about how to create two Tasker tasks using _compatibility mode_:

[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/1-create-tasks.jpg"
    alt="Create tasks"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/1-create-tasks.jpg)
[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/2-enable-adblock-task.jpg"
    alt="Enable ad-block task"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/2-enable-adblock-task.jpg)
[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/5-disable-adblock-task.jpg"
    alt="Enable ad-block task"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/5-disable-adblock-task.jpg)

Where the `Send intent` of `Enable Adblock` is configured according:

[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/3-enable-adblock-task-details1.jpg"
    alt="Create tasks"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/3-enable-adblock-task-details1.jpg)
[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/4-enable-adblock-task-details2.jpg"
    alt="Create tasks"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/4-enable-adblock-task-details2.jpg)

And the `Send intent` of `Disable Adblock` is configured according:

[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/6-disable-adblock-task-details1.jpg"
    alt="Create tasks"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/6-disable-adblock-task-details1.jpg)
[<img src="https://github.com/AdAway/AdAway/blob/master/Resources/tasker/7-disable-adblock-task-details2.jpg"
    alt="Create tasks"
    height="512">](https://github.com/AdAway/AdAway/blob/master/Resources/tasker/7-disable-adblock-task-details2.jpg)

Additional information about Tasker `Send intent` can be found in [the Tasker documentation](https://tasker.joaoapps.com/userguide/en/intents.html). 