# Contents

* [About application](#About-application)
* [Setup the connection](#Setup-the-connection)
* [Adding metrics](#Adding-metrics)
* [Autogenerate metrics](#Autogenerate-metrics)
* [Deleting and sorting metrics](#Deleting-and-sorting-metrics)
* [Charts settings](#Charts-settings)
* [Groups settings](#Groups-settings)
* [Unlock the full version of the application](#Unlock-the-full-version-of-the-application)
* [Feedback](#Feedback)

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

Для автоматической генерации метрик необходимо зайти в "Настройки", затем выбрать пункт "Настройки подключения" и нажать кнопку "Сгенерировать метрики автоматически".
Автогенерация работает только для топиков, значения которых хранятся на сервере (для того, чтобы значение хранилось на сервере, Ваше устройство должно посылать данные с флагом Will Retain)

# Удаление и сортировка метрик

Для удаления метрики, нажмите и удерживайте на выбранной метрике до появления диалога с действиями, затем в диалоге выберите пункт "Удалить"

Для сортировки метрик, нажмите и удерживайте на любой метрике до появления диалога, затем выберите пункт отсортировать, после этого рядом с метриками появится иконка (три горизонтальные полосы), нажмите на неё и перетаскивайте метрику на нужную позицию. После завершения сортировки, необходимо нажать кнопку "Сохранить" в правом верхнем углу.

# Настройка графиков

Для того, чтобы увидеть график по определённой метрике, необходимо в редактировании метрики, либо при создании поставить галку в поле "Хранить историю (для графиков)" и затем сохранить метрику, затем нажать и удерживать на метрике, для которой Вы указали хранение истории, и выбрать пункт "Показать график".


# Настройка групп

Для разделения метрик на логические блоки, существуют группы метрик. Для добавления новой группы метрик, зайдите в "Настройки" и выберите пункт "Настройка групп метрик". На открывшемся экране вы можете редактировать, добавлять и менять порядок групп.

1) Для добавления группы нажмите кнопку "+" в правом верхнем углу.

* Название группы - название, которое будет отображаться на главном экране.
* Код группы - код, который используется для идентификации группы элемента при генерации метрик. (прим. mqtt.example.com/user@example.com/group-code/bmpt, group-code - код группы)

2) Для редактирования названия группы, либо удаления группы, нажмите и удерживайте на группе, пока не появится контекстное меню, в котором выберите интересующее вас действие. Название группы так же можно изменить на главном экране, нажмите и удерживайте на названии группы (вкладке) пока не появится окно для редактирования названия.

# Отображение одновременно нескольких групп на одном экране

![](https://stack.ee/upload/6/c2707c6dccc2daa.png)

Для одновременного отображения нескольких групп на одном экране зайдите в "Настройки", затем выберите пункт "Дополнительные настройки".
1. Менять количество видимых групп только в горизонтальной ориентации - если значение установлено, то количество видимых групп будет меняться только если приложение находится в горизонтальной ориентации.
2. Количество видимых групп - задаёт количество видимых групп от 1 до 4.

# Разблокировка полной версии приложения

Для разблокировки полной версии зайдите в "Настройки" и выберите пункт "Купить полную версию".

# Обратная связь

IRC

Сервер: irc.forestnet.org

Порт: 6667

Web Client: http://chat.forestnet.org (в поле Channels ввести #mqttiot)




 
