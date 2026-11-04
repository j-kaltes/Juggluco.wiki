# Displaying Juggluco glucose values on a smartwatch using Gadgetbridge

## Introduction

Juggluco can display glucose values on certain Xiaomi Mi Band and Amazfit watch faces using the Android application **Gadgetbridge**.

Gadgetbridge normally sends weather information from a phone to a smartwatch. Juggluco makes use of this functionality by sending glucose values disguised as weather information.

With a suitable watch face, you can see your current glucose value and its direction of change directly on your watch, without having to open Juggluco on your phone.

This method has been used with Mi Band 4, Mi Band 5, Mi Band 6, Mi Band 7 and Amazfit Band 5. Whether it works on another smartwatch depends on its support for weather information and the capabilities of its watch faces.

## 1. What you need

You need:

1. An Android phone running Juggluco and receiving glucose values from a sensor.
2. [Gadgetbridge](https://gadgetbridge.org/) installed on the same phone.
3. A smartwatch or fitness band that Gadgetbridge supports and that can display weather information.
4. A compatible watch face that uses the weather information sent by Juggluco to display glucose values.

**Important:** You need the regular version of Gadgetbridge. The Juggluco implementation described here sends data specifically to the Android package `nodomain.freeyourgadget.gadgetbridge`. Other Gadgetbridge variants, such as the nightly version, have different package names and will not receive these broadcasts without changes to Juggluco.

You do not need to install a separate weather application. Juggluco acts as the weather information provider.

## 2. Connect your watch to Gadgetbridge

1. Install and open Gadgetbridge.
2. Enable Bluetooth on your phone.
3. Add your smartwatch or fitness band to Gadgetbridge and follow its pairing instructions.
4. Make sure the watch is connected and can receive information from Gadgetbridge.

Some Xiaomi and Amazfit devices require an authentication key to connect to Gadgetbridge. Consult the [Gadgetbridge pairing instructions](https://gadgetbridge.org/basics/pairing/) if necessary.

It is best to have Gadgetbridge manage the watch connection rather than allowing several companion applications to compete for it.

Before continuing, verify that Gadgetbridge can communicate with your watch.

## 3. Enable Gadgetbridge in Juggluco

1. Open **Juggluco** on your phone.
2. Open the left menu.
3. Select **Watch**.
4. Enable **GadgetBridge**.
5. Return to the main screen.

That's all you need to configure in Juggluco.

Whenever Juggluco receives a new glucose value, it sends the glucose value and its direction of change to Gadgetbridge as weather information.

Gadgetbridge can then transfer that information to the connected watch.

The **Notify** and **Separate** options in Juggluco's Watch menu are not required for this functionality. They are used for Android notifications, which are a different way of sending glucose values or alarms to a watch.

## 4. Install a compatible watch face

Ordinary watch faces generally do not know that the weather information actually contains glucose values.

You therefore need a watch face designed to interpret this information correctly.

Several watch faces were developed and shared by users in [Juggluco GitHub Discussion #33](https://github.com/j-kaltes/Juggluco/discussions/33).

Examples include:

| Watch | Watch-face file in the discussion |
|---|---|
| Mi Band 4 | `watchface_pulse_mb4.zip` |
| Mi Band 5 | `watchface_pulse_mb5.zip` |
| Amazfit Band 5 | `watchface_pulse_mb5.zip` |
| Mi Band 6 | `watchface6red-beta.zip` |
| Mi Band 7 | `003 Miband 7 zielona tarcza Zielone AOD.zip` |

These are community-contributed watch faces, not official Juggluco watch faces. Some were published as test versions, and compatibility may depend on the band's firmware, language and Gadgetbridge version.

### Installing the watch face

1. Open [GitHub Discussion #33](https://github.com/j-kaltes/Juggluco/discussions/33) on your phone.
2. Find a watch-face file intended for your device and download it.
3. If the downloaded ZIP is an archive containing a `.bin` watch-face file, extract that file.
4. Open the watch-face file with Android's file manager.
5. Select Gadgetbridge's **FW/App installer** from the *Open with* options.
6. Confirm the installation in Gadgetbridge.
7. Select the newly installed watch face on your watch, if it is not selected automatically.

Keep the watch connected to Gadgetbridge during installation.

See also [Gadgetbridge: Installing firmware and watch faces](https://gadgetbridge.org/internals/features/installer/).

## 5. Reading the glucose value on your watch

The presentation depends on the watch face.

Juggluco sends the glucose value in two different ways.

### The weather location

Juggluco puts the glucose value, preceded by a direction arrow, in the weather location field.

For example:

- `→6.7` — glucose approximately stable at 6.7 mmol/L.
- `↗7.2` — glucose rising.
- `↓4.1` — glucose falling quickly.

This text may be visible in the watch's weather application. However, many watch faces cannot display the weather location on their main screen.

### Maximum and minimum temperature

To make it possible to display glucose values directly on watch faces, Juggluco also splits the value between the maximum and minimum temperature fields.

**When using mmol/L:**

For a glucose value of 6.7 mmol/L:

- Maximum temperature: `6`
- Minimum temperature: `7`

A suitable watch face combines these two numbers and displays `6.7`.

**When using mg/dL:**

For a glucose value of 106 mg/dL:

- Maximum temperature: `10`
- Minimum temperature: `6`

A suitable watch face combines these numbers to display `106`.

Therefore, maximum and minimum temperature do not represent actual temperatures. They are used to carry the glucose value.

The watch face must use the same glucose unit as configured in Juggluco.

## 6. Understanding the trend arrow

Juggluco also represents the direction of glucose change using weather conditions.

| Glucose trend | Arrow | Weather condition |
|---|---|---|
| Falling quickly | ↓ | Heavy snow |
| Falling | ↘ | Snow |
| Stable | → | Clear weather |
| Rising | ↗ | Rain |
| Rising quickly | ↑ | Heavy rain |
| Undetermined | No arrow | Mist |

The watch face must associate the corresponding weather condition with the appropriate arrow.

The trend is the direction of change calculated by Juggluco. It is not a weather prediction.

Some watch faces show the actual weather symbols instead of glucose trend arrows. In that case, the watch face needs to be adapted.

## 7. Displaying the time of the last glucose reading

Some compatible watch faces can also show when the most recent glucose value was measured.

Juggluco sends this information using two more weather fields:

- **Humidity:** the minute of the measurement, from 0 to 59.
- **Wind speed:** a specially encoded hour of the measurement, using a 12-hour cycle.

For example, a glucose measurement at 09:35 may be displayed as `09:35` by a watch face designed to decode these fields.

The hours repeat every 12 hours. Consequently, this encoding does not distinguish between 09:35 in the morning and 21:35 in the evening.

Not all watches and watch faces can display humidity and wind speed. Some watches also interpret or convert wind speed differently, which can cause an incorrect hour to appear.

The measurement timestamp is also included in the information sent to Gadgetbridge, but whether it can be displayed depends on the watch.

**Checking the time of the last measurement is important.** If the sensor or Bluetooth connection stops working, the watch may continue displaying an old glucose value.

## 8. Troubleshooting

### No glucose value appears

Check that:

- Juggluco is receiving current glucose values.
- **Watch → GadgetBridge** is enabled in Juggluco.
- Gadgetbridge is installed, running and connected to your watch.
- You are using the regular Gadgetbridge Android package.
- Your watch supports weather information.
- The selected watch face can display the relevant weather fields.

Also check your watch's ordinary weather screen. If the glucose value appears there but not on the main watch face, the problem is probably related to the watch face rather than the transfer from Juggluco.

### The glucose value is incorrect

Make sure the watch face is designed to combine maximum and minimum temperature in the way Juggluco uses them.

Check that it is intended for mmol/L or mg/dL, as appropriate.

Some smartwatches impose additional rules on temperature values. For example, certain models may not display the minimum temperature correctly. This limitation was reported in the GitHub discussion for an Amazfit GTR 2e.

### The time of the last measurement is incorrect

First check whether the watch face supports both the humidity and wind fields.

Some Mi Band and Amazfit firmware versions handle wind speed differently. In the discussion, users reported that changing the band's language to English resolved a problem with the wind field on certain devices.

Remember that the hour is encoded on a 12-hour cycle rather than a 24-hour clock.

### The displayed value does not update

Check that the glucose value in Juggluco itself is changing and that the watch remains connected to Gadgetbridge.

Also check whether another weather application is sending ordinary weather information to Gadgetbridge. Such an application could overwrite Juggluco's glucose information.

Android battery restrictions may interfere with Bluetooth communication or background operation. Make sure Juggluco and Gadgetbridge can continue running as needed.

### Glucose notifications appear every minute

Displaying glucose through Gadgetbridge's weather functionality is separate from forwarding Android notifications.

If you do not want glucose notifications on the watch every minute, check Juggluco's **Watch → Notify** option and Gadgetbridge's notification forwarding settings.

If you want to forward glucose alarms to the watch, these must be configured separately. The Gadgetbridge weather interface itself does not provide glucose alarm handling.

## 9. Important limitations

This method is a convenient way to display glucose values on existing watches, but it has some limitations.

- Not all watches and watch faces can display the fields that Juggluco uses.
- The watch face may display old values when communication fails.
- Weather information from another application may overwrite the glucose information.
- The weather interface does not provide a glucose history graph.
- The weather interface does not provide dedicated glucose alarms.
- Some watches cannot display all the digits or trend arrows correctly.

For these reasons, always check Juggluco itself when you need to confirm a glucose value or investigate a connection problem.

## 10. Further information

**Juggluco documentation**

[Watch options and Gadgetbridge](https://www.juggluco.nl/Jugglucohelp/watchinfo.html)

**Community discussion and watch faces**

[GitHub: Gadgetbridge integration — Discussion #33](https://github.com/j-kaltes/Juggluco/discussions/33)

**Gadgetbridge**

[Official Gadgetbridge website](https://gadgetbridge.org/)

[Installing watch faces with Gadgetbridge](https://gadgetbridge.org/internals/features/installer/)

**Technical implementation**

[Juggluco: Gadgetbridge.java](https://github.com/j-kaltes/Juggluco/blob/2880bbaf61bf8cc1d1e380caf022f12fdb1dc753/Common/src/mobile/java/tk/glucodata/Gadgetbridge.java)

This file contains the mapping of glucose values, trend arrows and measurement times to weather information sent to Gadgetbridge.