# Contents

* [About application](#about-application)
* [Setup the connection](#setup-the-connection)
* [Adding metrics](#adding-metrics)
* [Autogenerate metrics](#autogenerate-metrics)
* [Deleting and sorting metrics](#deleting-and-sorting-metrics)
* [Charts settings](#charts-settings)
* [Groups settings](#groups-settings)
* [Unlock the full version of the application](#unlock-the-full-version-of-the-application)
* [Feedback](#feedback)

# About application

Application Mqtt Iot is developed for easy work with a MQTT broker and your IoT devices.

# Setup the connection

When you first start the application, you must configure the connection to your Mqtt server:

1. Press the "Menu" button in the upper right corner of the screen.
2. Select the "Settings" item.
3. Select the "Connection Settings"
4. Enter the connection information.
5. Click the "Add" button, then press the "Connect" button.
6. When the connection is successful, you should see "Disconnect" button, if you connect an error occurs, check the entered data, as well as internet connection and Mqtt server.

![](https://stack.ee/upload/6/f06bac5d6864acd.png)
![](https://stack.ee/upload/6/3d00eb474f3ea8b.png)
![](https://stack.ee/upload/6/e7579781a82cb6d.png)
![](https://stack.ee/upload/6/8976da8a6a8efbb.png)
![](https://stack.ee/upload/6/873031fcd9b57a7.png)

# Adding metrics
Metric - this item displaying and/or changing the value of a topic. To add a metric, click in the upper right button "+".

Main fields:
* Name - the name of the metric, who will be displayed in the list of metrics.
* Group - specifies the group to which the given metric belongs (how to add a group, see below).
* Topic - the topic on the server
* Retained - if this flag is set, the message from this metric will be sent with a flag Will Retain, this flag means that the server will store the last sended value, and when you subscribe to this topic, it will return.
* Subscribe to push notifications - if the flag is set, then the minimized application, you will receive a push notification about changes in values ​​in this topic.
* Keep history - if this flag is set, then all the values ​​that come into this topic will be saved in the phone's memory, to these values ​​you can view the chart. (Learn more about charts, see below)
* Type - specifies the type of metrics. Currently the following types are available::

1) Switch

![](https://stack.ee/upload/6/521b38086bb770f.png)

The switch can take two states, ON and OFF, suitable for relay control, light, etc.

2) Slider

![](https://stack.ee/upload/6/6bdf1e22562bfeb.png)

The slider allows you to set the value of the range, you can specify minimum, maximum values, as well as a step.

3) Readonly Value

![](https://stack.ee/upload/6/625edb10967586e.png)

Meaning simply displays any values that come from a topic, if the metric is created with a flag of "Smart Value", then with the arrival of data from a broker, the data can be converted, for example, if the topic title contains the text of the uptime, it is assumed that it is specified in seconds, and It will automatically be converted to days/hours/minutes/seconds format.

4) Input

![](https://stack.ee/upload/6/344bb8a074f2048.jpg)

The input field allows you to send an arbitrary value in a given topic.

5) Button

![](https://stack.ee/upload/6/c7e0916add68d44.jpg)

Button sends preset value in the topic, when you click on it.

6) Indicator

![](https://stack.ee/upload/6/dae82056c48dbfc.png)

The indicator is similar to a switch, shows the value of OFF and ON, but you can not send value to the topic, only see..

7) Meter/Scale

![](https://stack.ee/upload/6/78bb66906a2ca5c.png)

The scale displays the value of the topic on a beautiful scale , you can specify minimum and maximum values of the scale , as well as the color template.

# Autogenerate metrics

For automatic generation of metrics need to go to "Settings", then select "Connection Settings" and click "Generate metrics automatically."
Autogenerate works only for topics, the values of which are stored on the server (so that the value stored on the server, your device should send data with a flag Will Retain)

# Deleting and sorting metrics

To delete a metric, click and hold on the specify metric, then in the dialog select "Delete"

To sort the metrics, click and hold on any metric, then click Sort. The icon (three horizontal lines) will then close with metrics, click on it and drag the metric to the desired position. After sorting is complete, press the "Save" button in the upper right corner.

# Charts settings

To see the chart for a specific metric, you need to edit the metrics, or add new metric with checked "Keep history (for charts)" checkbox, and then save the metric. Then press and hold on the metric for which you specify the "Keep history", and select "Show graph".


# Groups settings

To dividing metrics on logical blocks, use the groups of metrics. To add a new group of metrics, go to "Settings" and select "Configure groups of metrics." On the screen that opens, you can edit, add, and change the order of groups.

1) To add a group, press the "+" button in the upper right corner.

* Group name - the name that will appear on the main screen.
* Group code - code that is used to identify the element of the group in generating metrics. (example mqtt.example.com/user@example.com/group-code/bmpt, group-code - is a group code)

2) To edit the name of the group or delete a group, tap and hold on the group until a context menu will showed, select the action "Remove". The group name as well, you can change the home screen, press and hold on the name of the group (tab) until you see the window for editing group name.

# Showing multiple groups at the same time on one screen,

![](https://stack.ee/upload/6/c2707c6dccc2daa.png)

For simultaneous display of multiple groups on one screen, go to "Settings", then select "Advanced settings".
1. To change the number of visible groups only in the horizontal orientation - set checkbox "Amount of visible groups will change only if the application is in landscape orientation" to checked.
2. The amount of visible groups - sets the amount of visible groups of 1 to 4.

# Unlock the full version of the application

To unlock the full version, go to "Settings" and select "Buy full version".

# Feedback

Slack: https://flymon.slack.com Channel: mqtt-iot_ru

IRC

Server: irc.forestnet.org

Port: 6667

Channel: #mqttiot

Web Client: http://chat.forestnet.org (to the Channels field enter #mqttiot)
