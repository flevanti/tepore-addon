# Changelog

## 0.100.0

**Temperature profiles: name a temperature once, and use it in your schedules.**

**New**

- **Settings › Temperature profiles** holds up to five named temperatures for your home. It starts with Comfort (21°) and Night (17°),
  which you can change or delete.
- In a room's schedule, a block can follow a profile or keep a plain temperature, as before. The list shows the profiles first.
- When you change a profile's temperature, every schedule that uses it follows at once. A temperature you set by hand in a room stays
  until it ends.
- When you delete a profile, the schedules that used it keep its temperature.
- Tepore tells you when a profile has the same temperature as another one, or is within 1° of it.

**Changed**

- Questions, such as the one before a room is deleted, can now be answered with the keyboard alone.
- "Not connected to Tepore" goes away by itself when the connection returns.

**When you update**

- **Reload any Tepore page you left open.** A page from before the update does not know about profiles, and saving a schedule there would
  replace them with plain temperatures.
- Your schedules stay as they are: no block uses a profile until you choose one. The update itself sends nothing to your devices.
- Take a Home Assistant backup first, with **Include store in backups** turned on. To go back to an older version you need
  that backup.

## 0.99.1

**Clearer words in the setup, and Undo for Resume schedule.**

**Changed**

- **Resume schedule** on a room's temperature page waits 1.5 seconds, with Undo, like a temperature change.
- In Add rooms, **A new room** is at the top of the list. A room without a Home Assistant area says why its device page starts empty.
- "Checked before sending a temperature" is now **Settings it needs to heat**.
- The switch "Thermostats can change the temperature" is now **Devices can change the room's temperature**: it covers valves too.
- A room that does not heat yet names the muted device that controls its heating.
- When a change made on a device is set back, the message says what happened and where to change the room's temperature.

**When you update**

- Only words and screens change. Your settings stay as they are, and the update itself sends nothing to your devices.

## 0.99.0

**Setting up a room is now guided.** Tepore asks plain questions, suggests an answer to each and says why.

**New**

- A room is set up in five steps: its devices, what each device does, the room type, how the room heats, and Start. Every
  answer is saved as you give it, so you can stop and go on later.
- Every device has its own page in **Settings**, where you change one answer at a time.
- A choice that is not possible now is greyed, with the reason and what to change first.
- For the Sonoff TRVZB and TRV-ZBT valves (Zigbee2MQTT), Tepore suggests how they take the room's reading from another sensor.

**Changed**

- Rooms are added one at a time, from a Home Assistant area or by hand. Adding several areas at once is gone.
- The table of entities is gone: the questions replace it.
- When you replace a device, Tepore asks the questions again for the new one.

**When you update**

- Your rooms and devices keep their settings, and the update itself sends nothing new to your devices.
- Some answers may show "Not checked yet": Tepore filled them in, and you can confirm or change them.
- Take a Home Assistant backup first, with **Include store in backups** turned on. To go back to an older version you need
  that backup.
