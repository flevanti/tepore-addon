# Tepore

A local-first heating engine that runs beside Home Assistant. Every heating decision is made in your house, with no
vendor cloud in the control loop.

## Before updating to 0.87.0

0.87 is the first version that sends temperatures to your valves and thermostats (Sending setpoints, below). To be safe,
the update mutes every device once and says so in a Home Assistant notification: nothing is sent until you unmute a
device. Your rooms, schedules and changes by hand stay as they are.

1. Turn on the add-on option **Include store in backups** (`include_store_in_backups`) **before you update**, then take a
   Home Assistant backup that includes Tepore (the update dialog offers one). Without that option, the backup holds no
   Tepore data.
2. Update. If the database update fails, Tepore rolls it back and enters safe mode with the database unchanged:
   reinstall 0.86.0, which opens it as it is. Do not choose Start fresh.
3. A version cannot be downgraded once it has updated the database: to go back to 0.86.0 after a successful update,
   reinstall 0.86.0 and restore the backup from step 1.
4. Reload any open Tepore panel after the update.
5. Check each room's schedule, then unmute only the devices Tepore should control (Mute, below).

## What this version does

This is an early release. It sets the target temperature of the valves and thermostats you unmute; it does not control
the boiler yet. It:

- starts, opens its local database and records a heartbeat every 5 minutes;
- reads Home Assistant's devices (thermostats, TRVs, temperature and humidity sensors, window and presence sensors)
  and follows their state; at `log_level: debug` the add-on log lists them and every change;
- keeps the links to the Home Assistant entities of bound devices up to date after every full read;
- records the readings of every device bound to a room, and a decision record for every change you make;
- has a panel in the Home Assistant sidebar where you use and set up your home (below), see the engine's status, and read
  its log lines, decisions, readings and timeline in Developer tools. Every Home Assistant user sees it: admins get all of
  it, and the people in your household who are not admins get the everyday screens (Home, the rooms' temperatures,
  Resume, the schedules and how each room is doing); users in Home Assistant's read-only group see Home only, with
  nothing to press. Settings and Developer tools are for admins, and the engine refuses everything else to the others.
  Home's last line names your role: admin, household or read-only;
- judges every commissioned room: which of its sensors drives it, whether each reading is valid (your calibration
  offsets now apply), its health, and whether it would call for heat;
- follows each room's schedule, and the changes you make by hand, to know what temperature the room should have;
- works out what to set on each room's valves and thermostats, sends it to every unmuted one, and shows what came of
  it.

**Everyday use.** The panel has two tabs, **Home** and **Settings**. Home has a tile per room: its temperature, four bars
that show how much heat it asks for, and its target on a small coloured pill ("Off" in the same place). The tile has the
colour of the room's temperature; a hand means that somebody changed the target. A room that does not heat, for any
reason (not in use, setup not finished, or unable to heat), is a grey tile with a large ✕; a warning sign appears only
when you need to act. Tap a tile to open the room, and move the slider to change its temperature, from Off (5 °C) to
30 °C. Above the tiles: the outside temperature, **Away** and **Boost** (coming in a later version), and
**Resume schedule · N** while N rooms are set by hand, which opens the rooms as small tiles to pick and resumes them
together. Under the tiles, a short line such as "2 rooms heating · 3 set by hand", and the **Insights** tile, which lists
what later versions will show.

**Changes by hand.** A change lasts 1 hour, or until the next scheduled change when that comes first. The sentence under the
slider says when it ends. The pencil opens a 12-hour line to choose how long: drag along it (5-minute steps up to 2 hours,
15 minutes up to 4, 30 minutes up to 12), use − and + for single minutes, tap the calendar for "until the next scheduled
change" or ∞ for "until I resume". A change may last past the next scheduled change, up to 12 hours. **Resume schedule**
goes back after 1.5 seconds, with Undo. A new temperature during a change keeps its end. A change by hand ends at its time also when Tepore or
Home Assistant restarts. A change made on a thermostat itself is put back to the room's target, unless you allow
thermostats to change the temperature (Wall thermostats, below).

**Schedules.** Every room has one; a new room's is off all day. Open it with the calendar sign on the room's page (a room
has that page once it is in use). Choose whether every day is the same, whether Monday to Friday, Saturday and Sunday differ, or
each day has its own. Then add times, on any minute, with your phone's time picker: each block shows when it ends, and a
coloured bar shows the day. A block lasts until the next one starts; the last lasts until midnight. Nothing changes until
you press **Save**, and **Also save to these rooms** gives the same schedule to other rooms. The times are in Home
Assistant's time zone, which Tepore reads when it connects. A scheduled change happens within 30 seconds of its time.

**Temperature profiles.** A profile is a temperature with a name, for example Comfort 21° or Night 17°, the two a home starts
with. In a schedule, choose for each block either a profile or a plain temperature. An administrator changes the profiles in
**Settings › Temperature profiles**: up to 5, from Off to 30° in steps of half a degree. A new temperature reaches every
schedule that uses the profile at once, and a room that is in such a block now follows it, unless its temperature was changed
by hand. Deleting a profile leaves its temperature in those schedules as a plain number, so no room changes.

**How a room is doing: Room insight.** The small pulse sign on a tile (and the warning sign, when there is one) opens Room
insight, one page for the room: the most important problem in one sentence ("and 2 more" opens the rest), or "All good";
then four sections that open in place, each showing its main value while closed. **Temperature**: which sensor is used,
the backups and each reading. **Heating**: whether the room asks for heat, where it starts and stops, and its health.
**Target**: the room's target and today's schedule as a bar. **Devices**: each device with a coloured dot and when it
was last heard; a valve or thermostat Tepore sends a target to also shows what it was sent and whether it confirmed it,
with the room's note at the top. A device opens to its plan (the value, how it follows the room, and why it differs from
the room's target), its connection, its last ping, what it does (its roles, the child lock among them, and "Heating state" on an entity one of its heating conditions
reads), what Tepore read about it
(integration, maker and model) and whether it is muted. The page only shows: rooms and devices are changed in **Settings**, which the tab bar opens.
A room that is not in use opens this page too.

**Ping now.** A valve or thermostat that sleeps to save its battery can look silent while it is alive. In Room
insight › Devices, open the device and press **Ping now**: Tepore sends it the target temperature Home Assistant
already shows for it and, on a device it reaches directly, switches its child lock and back and moves its target one
step and back, all at once, then keeps listening. The dialog says when the ping was fired and, when the device reports,
when it was heard; it never closes by itself. Admins and household members can press it. Tepore says why when it cannot
ping: the device is muted, Tepore cannot reach or hear it, or Home Assistant shows it as unavailable. A silent device
can be pinged too. Tepore also pings a quiet device by itself before the silence limit, and a silent one every hour
until it reports (Settings › Advanced › Silent devices). Every ping, and every action it skipped with why, is in
Developer tools › Decisions (`command.pinged`, `command.ping_pressed`).

**The two halves of the panel.** Home, a room's temperature and schedule and Room insight are for every day; Settings
is for setting up. Nothing on one side leads into the other: the **Home** and **Settings** tabs do. The panel's own Back
arrow returns along the pages you opened, inside the tab you are in. On a room's temperature page, moving the slider
back to where it was sends nothing ("No change"), and while you drag, sliding into a bottom corner of the screen and
lifting your finger there drops the change.

**Appearance.** Settings › Appearance: Automatic, Light or Dark; the colour scale for temperatures; whether tiles are
always coloured or only while heating; whether the target pill is coloured. These are kept on each phone, not in Tepore.

**Outside.** Settings › Home › Outside chooses where the outside temperature on Home comes from: **Automatic** (the first
weather service in Home Assistant that works) or a weather service you pick. It is shown only; heating uses it from a later
version.

**Room health.** A room in use shows its health in Room insight (Heating), and its demand ("Asking for heat"
with a percentage, or "Not asking for heat"):

- **OK**: the first sensor in its list drives the room.
- **Degraded sensing**: a lower sensor drives it, because the first is not healthy. When the first has been healthy
  for 5 minutes it takes over again; the API's `rooms.refresh_sensors` switches at once.
- **Blind**: no sensor is healthy; the room does not ask for heat.
- **Missing actuator**: the heating type needs a valve or thermostat and none works; the room is left out.

Demand drives the valves' plans (bang-bang follows it; Sending setpoints, below); the boiler is not controlled yet.

**Alerts** arrive as Home Assistant notifications, also when Tepore runs in Docker with `ha_url`: the main sensor
offline, a room blind, a missing actuator (each after 60 s), a device missing for 10 minutes, and a reading below
5 °C (at once). They also put the warning sign on the room's tile. A notification clears itself when the problem is gone. What to do: for a sensor offline or a
device missing, check its battery and its connection in Home Assistant (or replace it in the panel); for a blind room,
check all its sensors; for a missing actuator, check its valve or thermostat; below 5 °C, check that the heating works. While Home Assistant is unreachable, rooms keep
their state for 10 minutes, then show Blind.

**What Tepore sets.** In Room insight (Devices), each valve or thermostat that
Tepore sends a target to shows the target it gives it, and why. A wall thermostat that only takes the target shows the
room's target itself ("Shows the room's target."). A device that controls the heating is set as you chose, for example "Offset, 23°: the valve reads
3.0 °C warmer than the room". A valve sits next to a hot radiator and often reads warmer than the room, so its own target
has to differ from the room's: ignore the number the device shows, and change the temperature in Tepore. You choose how
each valve follows its room (Settings › Rooms › the room › **How the valves follow the room**, or **How it follows the room**
on the device's page), and Tepore never changes your choice. Room insight still uses the short names in brackets:

- **Adjust its target** (Offset), the default: the valve's target is the room's target plus how much warmer (or colder) the valve reads than the
  room, at most 5 °C either way. Right for most valves. The target moves at most once in 10 minutes, to spare the battery,
  except when you change the room's target.
- **Fully on until warm, then off** (Bang-bang): 5 °C above the room's target while the room needs heat, and 5 °C when it does not. Pick it for a valve that
  reports no temperature of its own, or does not hold the room steady otherwise. It moves the valve more and overshoots more. A valve
  left on 5 °C stays there if Tepore stops without a clean shutdown, until you or Tepore change it.
- **Send it the room's reading** (Remote temperature), for a valve that can take one (Remote temperature, below).

Tepore never goes above the room's target + 5 °C or below 5 °C. A device that cannot go as low or as high as Tepore wants
gets the nearest value it allows within that limit, and Room insight says so; the one exception is a wall thermostat whose
lowest setting is above that limit, which gets its lowest setting (it does not heat, so it is safe). When the valve is unavailable or silent, its
last plan stays, and Room insight says what to check. When a room has had no working sensor for a minute, its valves get
the room's plain target, and the room still does not ask for heat. While Home Assistant is unreachable, every plan stays.

**Measured by its own valve.** A room with smart TRVs whose sensor is on the same device as its valve says so in
Room insight: such a sensor usually reads high near a hot radiator. A separate room sensor is better; without one, correct its
reading (Setting up your home, below). If the device is a vendor's zone that measures with a wall thermostat, you can ignore the warning.

**Silent devices.** Home Assistant can keep showing a battery device's last value for hours after it died. Tepore
watches every bound device itself: any real update of any of its entities counts as the device talking. A device
with no update for the silence limit (4 hours unless you change it, below) is **silent**, and Tepore treats it as
unavailable: a silent sensor no longer drives its
room, a silent actuator counts as missing, and after 10 minutes the missing-device alert says it has had no update.
Tepore is stricter than Home Assistant on purpose, and the device's page (Settings › Rooms › the room › Devices › the device)
says when the two differ: that the device is silent, and when Tepore last heard it. The first real
update clears it. After the add-on or Home Assistant restarts, every device gets the full limit again, but a device
that was silent stays silent until it is heard.

**The silence limit and pings.** Settings › Advanced › **Silent devices** sets the limit for every device, from 1 to
12 hours in steps of 15 minutes, and shows when the pings fall. A shorter time marks quiet devices silent sooner,
sensors too, and their rooms may stop heating until they report; raising it again brings back every device last heard
within the new time (while Tepore is connected to Home Assistant: a device left silent by a raise saved during an
outage comes back at its next report). Battery devices often sleep while nothing changes, so Tepore **pings** each unmuted valve or thermostat it sends
targets to, several times before the limit: once it has been quiet for 40% of the limit, then at 55, 70, 80, 90 and
95%. At each ping Tepore sends the device the target it already shows, so nothing moves, and, on a device Home
Assistant reaches locally, switches its child lock to the other state and back (5 seconds after Home Assistant shows
it); near the limit (90 and 95%) it also moves the target one step down (or up) and back. It does all of it at once and
does not wait for an answer: Tepore hears the device on any of its entities, and Room insight shows when it was next
heard. A device that stays quiet still goes silent at the limit, and Tepore keeps pinging it every hour until it
reports. The child lock is the switch in the device's **Child lock** answer: Tepore fills it once,
when it first reads the device, with the one switch on the device itself that Tepore's built-in catalogue names (an
entity named "Child lock", or with Home Assistant's `child_lock` key, unless the catalogue says otherwise for the
model), and after that it is yours to change on the device's page; after "It has no child lock" it is not filled back, and a switch that a
condition reads (Settings it needs to heat, below) cannot be the lock. A renamed switch stays the lock; a disabled one is not used. A device
written through its maker's cloud, or whose connection is not known, only gets its target again. While Tepore
switches a locked valve during a ping, it is unlocked for a few seconds. Room insight shows each device's ping types on its **Pings**
row. If Tepore cannot switch a child lock back, or a device is muted while its lock is switched, Home Assistant shows
a notification naming the device and the state the lock was left in; switching it back clears it. A quiet device
gets up to six pings before the limit; a device written through its maker's cloud is pinged through the cloud too,
and counts against the maker's limit (Tado allows about 100 calls a day). Every ping, and every action it skipped
with why, is in Developer tools › Decisions (`command.pinged`, then `command.sent` reason `ping` with the action, or
`command.dropped` with the reason). A device is heard only when it reports a value that changed, on any of its
entities: with Zigbee2MQTT, enabling its **Last seen** setting and the device's Last seen entity in Home Assistant is
expected to make every report visible. After the update, the clock
starts again: the first ping falls 40% of the limit later.

Some live devices only report when a value changes, and can stay quiet longer than the limit. To give Tepore
something to hear, in Home Assistant open the device (**Settings → Devices & services → Devices**), and under
**Diagnostic** enable its signal strength entity (often called "Linkquality" or "Signal strength"). If you use
Zigbee2MQTT, enabling a device's **Last seen** entity works too: it changes on every message.

**Attention dot.** The **Settings** tab shows a dot while a device needs attention: it is silent, Home Assistant has
shown it unavailable for 2 minutes, or one of its links is broken. Settings › Rooms says which device under the room's name,
and so do the room's Devices page and the device's own page; Room insight opens with that device and says why.

Its only writes to Home Assistant are the target temperatures of unmuted devices (Sending setpoints, below), their
heating mode, a valve's child lock during a ping, the room's reading and the sensor choice of a valve on Remote
temperature (below), and persistent notifications: the room alerts above, and one when the engine enters safe mode on a problem it can explain (what is wrong and what you can do, at
most once an hour for the same problem). A fixed problem's notification is cleared at the next healthy start.

For this, the add-on uses Home Assistant's API through the Supervisor (`homeassistant_api`).

## Setting up your home

Everything is done in the Tepore panel, as a Home Assistant admin: open **Tepore** in the Home Assistant sidebar, then
**Settings**: Rooms, Add rooms, Home, Appearance and Advanced (Developer tools, the version, Clear the setup). A household
member who is not an admin sees only Appearance there, and a card saying who Tepore thinks they are. From 900 px wide the list stays on the left.
Tepore suggests an answer to most questions and says why; you decide. Rooms and devices set up before 0.99.0 keep their settings.

An empty Tepore's Home says "No rooms yet. Add them in Settings.": open the **Settings** tab, then **Add rooms**.

**Add rooms** adds one room at a time. Pick a Home Assistant area, or **A new room**, and check its name. A room is one
heating system: a space with radiators and underfloor heating is two rooms. Two rooms cannot have the same name, whatever the
capitals, and a room that is not made from an area cannot take an area's name. Later changes in Home Assistant do not change
the room: names and devices are not kept in sync.

**The five steps.** Each answer is saved as you go. **Finish later**, on each step, stops there: the room then says "Setup not
finished" under Settings › Rooms, and **Continue setup** on its page goes on from there, on any phone.

1. **Devices.** Tick the devices Tepore uses in the room. The list has the devices of the room's area; **Add a device from
   another area** lists the others; in a room made without an area the button is **Add a device**. A device you cannot tick says why: another room uses it, it is not reporting now (wake it, for
   example by pressing its button), or it neither measures a temperature nor can be set to one. A sensor or thermostat that belongs
   to no Home Assistant device, such as a template sensor, is listed under its own name. Every device starts muted (Mute,
   below).
2. **What each device does.** For each device that can be set to a temperature Tepore first asks **Does it control this room's
   heating?** Please check this one yourself: Home Assistant shows a radiator valve and a wall thermostat the same way. Then all
   the suggested answers are on one page, each with its reason. Tap one to see its choices or to change it; **All correct**
   marks them all as checked by you. An answer Tepore cannot suggest must be chosen first. The questions are listed below.
3. **Room type.** Radiators with smart valves, radiators with simple valves (turned by hand), radiators without valves, or
   underfloor heating. The first and the last need a device that controls the heating.
4. **How the room heats.** With two or more sensors, **Temperature sensor priority**: Tepore uses one sensor at a time, the first
   that works, and the others are backups. Drag them into order; put first one that is not on a valve or near heat. Then how each
   valve follows the room (What Tepore sets, above).
5. **Start.** Check the room and press **Put … in use**. Its devices are still muted and its schedule is off, so nothing heats
   yet: unmute each device on its page when you are ready (Mute, below), and set the schedule from Home.

**The questions about a device.** Only those that apply to it are asked:

- **Measures the temperature.** Whether it measures the room, and with which reading when it has two or more. A valve's own
  reading counts only if you say yes here. The correction (−5.0 to +5.0 °C, default 0) is added to the reading when you know it
  reads wrong; the recorded readings stay as Home Assistant reports them. Set it in one place only: a correction set on the device
  itself is already in its reading. Choosing another reading resets it to 0.
- **Controls the heating.** Whether Tepore controls this room's heating with it.
- **When someone changes its temperature.** Whether Tepore sets it back, or changes the room's temperature. The second needs
  **Settings › Advanced › Devices can change the room's temperature** too (Wall thermostats, below). For a device that does not control
  the heating the other choice is "Nothing": Tepore only reads it.
- **Takes a reading from another sensor**, and **Its two options**: for a valve that can work from the room's sensor (Remote
  temperature, below).
- **Settings it needs to heat**: the settings the device must be on (below).
- **Child lock**: the switch Tepore flicks to wake a quiet device (The silence limit and pings, above). Pick a switch only if it
  really is the child lock: Tepore switches it on and off.
- **How it follows the room**: asked in step 4.

A choice that cannot be taken now is greyed and says which answer to change first. **Show details** lists the Home Assistant
entities behind a question.

**A room set up before.** Settings › Rooms lists the rooms. **Change order** under the list shows a grip on each room: drag
the rooms (or use the up and down arrow keys on a grip) and press **Save order**; Home shows the rooms in that order on every
phone, and a new room goes last. A room's page has Name, Room type, Devices, Temperature sensor priority, How the valves follow
the room, the **In use** switch, **Run setup again** and **Delete this room**. Name, Room type, the priority and
how the valves follow each open one answer, with Cancel and Save; Devices opens the list of the room's devices.
A sensor added to a room whose setup is finished goes last in the priority.

**In use.** Tepore considers a room only while this switch is on. It needs a device that measures the temperature, and one that
controls the heating when the room type has smart valves or underfloor heating; until then the switch is greyed and says what is
missing. It is greyed too until the room's setup is finished: the setup's last step puts the room in use. A room not in use is a grey ✕ on Home. Turning it off asks first; a change by hand running in it goes. A change that
would leave a room in use without what it needs says so on the choice, and **Save** asks again: **Save and stop heating** takes
the room out of use until you add what is missing and turn the switch on again.

**A device's page** (the room › Devices › the device) has one row per question, then **Window input** and **Presence
input** in grey, as Tepore does not use them yet, then **Muted**, move to another room, replace,
**Run setup again for this device** and **Remove from Tepore**. An answer marked **Not checked yet** was filled by Tepore and works as
it is; opening it and pressing Save marks it as checked. After the update to 0.99.0 the valves and thermostats you already had show
this mark on what Tepore had filled: nothing else changes for them.

**Replace this device** puts a new device in the place of a broken or old one. Pick the new one: the room, the place in the
priority and the history stay, and the new device's questions are asked. It starts muted, with no correction, and on "Adjust its
target". A window or presence sensor of the old device is not carried over, and the page says so.

Your choices are checked when you save, and a refused one says why above the buttons, with what you chose kept. When the same
room or device was changed elsewhere meanwhile, the page says so and shows the present answers. While Home Assistant cannot
be reached, the questions that need it wait, and what you answered so far is saved.

Every change you make is a decision record, and a log line when `log_level` is `info` or `debug`.

### Mute

Mute is a safety switch, per device. A muted device is read, recorded and used like any other, but the engine never
sends it a command. Every device starts muted when you add it, and only you unmute it, with the **Muted** switch on its page. The room's Devices
list marks the muted ones.

Mute is how you bind real devices before trusting the engine with them. While another system still controls your
heating, keep the devices it controls muted: unmute only a device you have proven is not linked to it (set it high by
hand; the other system's boiler setpoint must not move). Moving from a running system, bind everything, watch what the
engine would do, and unmute devices one at a time. Mute and commissioning are separate: commissioning decides whether the
engine considers a room, mute decides whether it may write to a device. There is no room-wide or home-wide mute. A
muted device is never written, except a send already on its way when you mute it: that one cannot be recalled.

The update that started sending setpoints (0.87.0) muted every device once and said so in a Home Assistant
notification. Check each room's schedule, then unmute the devices Tepore should control.

### Sending setpoints

Tepore sends each unmuted valve or thermostat its plan as a target temperature (`climate.set_temperature`), and waits
for Home Assistant to show it. A ping may also switch the device's own child lock (`switch.turn_on`, `switch.turn_off`),
only that one switch on the device itself; its own setpoint step during a ping is not a change on the device. Room
insight › Devices shows, in each such device's row:

- a slowly spinning ring: Tepore is sending, or waiting for the device to answer;
- a ring with "!": no answer yet, or Home Assistant refused it; Tepore tries again at about 30 seconds, 1½ and 3½ minutes;
- a green check: the device shows the value Tepore planned;
- a small triangle: something needs you: no answer after 5 minutes (Tepore stops trying until the plan changes or the
  device is heard again), a device that is not in the mode it needs and that Tepore could not switch, or a setting changed on
  the device again and again;
- a grey dot: muted.

A value outside the safe limits is never sent: the device's row shows "Not sent: … is outside the safe limits", the
room shows a problem, and Tepore sends again as soon as the value is safe. Home Assistant is never sent a target below
5 °C or above 35 °C.

### Wall thermostats

From 0.91.2 Tepore writes the room's target to every unmuted wall thermostat whose answer to **When someone changes its
temperature** is "Change the room's temperature", including ones unmuted before this version and any that gets this answer
while unmuted. One answered "Nothing" is only read. It gets the room's target itself, at once, whatever the room's sensors say; a valve keeps getting the value of the way you chose.

**Changes on the thermostat** (from 0.95.0). By default, changing the temperature on the thermostat is put back to the
room's target, and turning it off is put back to heat when Tepore knows its heating mode (otherwise the room says it
cannot switch it). To let the thermostat change the room instead, turn on **Settings › Advanced › Devices can change
the room's temperature**; it is off after the update. Then a change on an unmuted thermostat becomes the room's change by hand,
as if made in the app: Tepore waits until the knob has not moved for 5 seconds, takes the last value (rounded to 0.5 °C),
sends it to the room's other devices, and ends it after an hour or at the next scheduled change, as a change in the app
does. Turning the thermostat off sets the room to Off. A value Tepore itself sent in the last minute, a change made while
Home Assistant or Tepore was down, and a change older than the room's latest change are put back. The thermostat's own
schedule or a Home Assistant automation that changes its setpoint also changes the room, with no warning: turn those off.
Turning the setting off later leaves a change already made running until its end or until you resume the schedule.
Home's line under the tiles says which way the home is controlled. A thermostat whose lowest setting
is above the room's target + 5 °C is sent its lowest setting, and its row says so: lower its minimum in the device's
own settings. Tepore pings it and can check it like a valve. **To stop Tepore writing to a thermostat, mute it.** A
device that controls the heating is written as a valve, whatever that answer is.

### Keeping a device in the mode it heats in

From 0.90.0 Tepore switches an unmuted valve (from 0.91.2, any device it sends a target to) to the mode it heats in, and puts it back when the valve leaves it (its
own schedule, a change on the device, a reload in Home Assistant). **Updating to 0.90.0 does this at once for every
unmuted valve that was sitting in another mode**: before, Tepore only told you. A muted device is left alone.

- Tepore sets the temperature first when the valve shows another one, then each mode or preset that does not match,
  one at a time, then (for most valves) the temperature once more. The room shows "Switching to heating…" meanwhile.
- For most valves the mode is Home Assistant's own (Heat). For some models the real switch is a preset. From 0.97.0
  each device stores which (**Settings it needs to heat**, below), filled once when the device is first read: in 0.97.0 from Tepore's
  built-in profiles, from 0.98.0 from its built-in catalogue.
- A condition on another setting of the device (for example its own window sensor or mode select) is only read:
  while it does not match, Tepore still sends the valve its targets but switches nothing, and the room shows a note
  ("Moes TRV: Window is on and should be off. Tepore cannot change it, and still sends temperatures."). There is no notification. Once it
  matches, Tepore switches the valve back as above.
- A valve that has just come back from "unavailable" is left alone for a minute first.
- Tepore never switches a valve off: a room that is Off is held at 5 °C.
- If a valve keeps being switched away (3 times in an hour), or does not switch within 5 minutes, or Tepore cannot
  switch it at all (nothing it may switch is checked, Tepore has not read it from Home Assistant yet, or Home
  Assistant does not offer the mode), the room says so and
  Home Assistant shows a notification.

A change made on the device itself is set back to Tepore's value (at most once every 30 seconds), except a change on a
wall thermostat when you allow it (Wall thermostats, above); after three in an hour the room warns you: look for the device's own schedule, or turn on its child lock. A device that Home Assistant reaches
through its maker's cloud is marked "Maker's cloud": it can be slower to confirm. When the add-on stops, or a device
leaves its room, Tepore sends the room's scheduled target, never a temporary change. In safe mode nothing is sent: each
device keeps the last value Tepore wrote.

On a room's temperature page, a change waits 1.5 seconds before it is sent, with Undo, so a quick correction is one change.
**Resume schedule** there waits the same time: Undo, or a new temperature, keeps the change by hand.

### Remote temperature (valves that take the room's reading)

From 0.96.0 a valve can regulate on the room's own sensor instead of the one in its body, when it can take a reading
from outside. Choose **Send it the room's reading** in **How it follows the room**. It needs:

- **Takes a reading from another sensor** answered Yes on the valve's page, and **Its two options**: the valve's setting that
  switches between its own sensor and the room's reading, with which option is which. For the Sonoff valves Tepore suggests all of
  it. For another valve it suggests nothing it cannot know: with several numbers in °C, choose one only if it takes a room
  temperature, since Tepore writes to it every 20 minutes. Tepore cannot check the two options: a swapped pair is not
  detected, so pick them carefully (each valve's entry below says which is which).
- A temperature sensor on another device in the same room. A valve never gets its own reading, nor the reading of
  another valve that is sent the room's reading. Until both hold, the choice is greyed and says what is missing.

Tepore then gives the valve the room's target as it is (no offset), writes the room sensor's reading to the number,
and once the number shows it, sets the select to the remote reading. An unchanged reading is written again every 20
minutes, a change of 0.1 °C or more at most every 5 minutes. If the valve switches back to its own sensor by itself,
Room insight says so and Tepore switches it back, up to three times; then it stops and Room insight tells you. When Tepore
stops using it (another choice, the device leaves the room, the add-on stops) it sets the select
back to the valve's own sensor. A muted valve gets nothing; in safe mode nothing is sent.

**If Tepore or the room sensor stops**, the valve keeps the last reading it was given until it falls back to its own
sensor by itself, if it does; meanwhile it may keep heating or stay shut. A room sensor that stops reporting is noticed
only after the home's silence limit (Silent devices, above), so the worst case is that limit plus the valve's own
fallback time. The choice states it. Lowering the silence limit shortens it, at a price: every device is called silent
sooner. A valve's number that was never written reads unknown in Home Assistant, and "Yes, use them" is greyed until
it shows a value: set it once in Home Assistant (any value), then answer again. If it reads
unknown later, Room insight says it is missing and Tepore sends nothing until it shows a value again.

### Vendor features to turn off

Tepore makes every heating decision, so a device's own schedule, open-window cut-off, eco mode or geofencing fights
it. Turn these off in Home Assistant (or the maker's app) for each device you bind. The entity names are as Home
Assistant shows them on the reference home, with `…` for your device's name.

- **SONOFF TRVZB (TRV, Zigbee2MQTT).** Open window: `switch.…_open_window` off. Built-in schedule: the
  `text.…_weekly_schedule_<day>` entities run in the valve's auto mode; keep it in heat (Tepore switches an unmuted
  valve to heat, Keeping a device in the mode it heats in, above). Leave temporary mode (`select.…_temporary_mode_select`) unused. Remote temperature: the number is
  `number.…_external_temperature_input`, the setting is `select.…_temperature_sensor_select`, the room's reading is
  `remote_temperature`, its own sensor is `local_temperature` (the third option, `remote_source_offline`, is what the valve
  shows when it has fallen back). Measured on the reference home: it falls back to its own sensor about **2 hours** after
  the last reading.
- **SONOFF TRV-ZBT (TRV Gen2, Zigbee2MQTT).** As the TRVZB, with the same Remote temperature entities and options and the same ~2-hour
  fallback. Also turn off **Thermostat Linkage** (`switch.…_remote_temperature_linkage`, with
  `number.…_remote_setpoint_temperature`): it links the valve to a Sonoff thermostat, a second brain. Leave
  `select.…_temporary_mode_mode` disabled. It also shows `binary_sensor.…_open_window_detected` (the open-window
  switch's result) and `select.…_schedule_active_group` and `…_schedule_group_to_edit` (the built-in schedule's groups,
  unused in heat mode).
- **AVATTO TS0601_thermostat_14 (TRV).** Window detection: `switch.…_window_detection` off. Built-in schedule
  (`text.…_schedule_<day>`), eco and comfort temperatures: keep the valve's preset on manual so they do not apply;
  `switch.…_boost_heating` off.
- **Tuya TS0601_thermostat_4 (TRV).** As the AVATTO: schedule, eco and comfort presets and boost unused, boost off. No
  window detection entity in Home Assistant.
- **Moes TRV801_1 (TRV).** Window detection: `switch.…_window_detection` off. Mode: `select.…_mode` not on its
  schedule or eco mode; built-in schedule `text.…_schedule_<day>` unused.
- **Moes BRT-100-TRV (TRV).** `switch.…_window_detection`, `switch.…_eco_mode` and `switch.…_boost_heating` off; the
  programme (`text.…_programming_mode`) unused.
- **Moes ZTRV-S01 (TRV).** `switch.…_window_detection` and `switch.…_eco` off; built-in schedule
  `text.…_schedule_<day>` unused.
- **Moes ZHT-S03 (wall thermostat).** Built-in schedule (`text.…_schedule_weekday`, `…_schedule_holiday`,
  `select.…_working_day`) unused: keep its preset on manual. Frost protection can stay as it is.
- **Tuya ZWT198/ZWT100-BH (wall thermostat).** As the Moes ZHT-S03.
- **tado Smart Thermostat ST01 and Smart Radiator Thermostat SRT01 (through HomeKit Controller).** These belong to
  tado's own controller, which runs the boiler until cut-over: keep them muted. Their schedule, open-window detection,
  early start and geofencing live in tado's app, not in Home Assistant: turn them off there for any room Tepore drives.
- **tado zones through a cloud integration.** As above: early start, open-window prediction, smart boost and the
  schedule live in tado's cloud, and are turned off in tado's app.
- **Aqara Climate Sensor W100, Bosch Room Thermostat II BTH-RM, Sonoff Thermostat Core TP-WGZBA.** Not yet seen in Home
  Assistant on the reference home: turn off any built-in schedule they offer.
- **EPH Controls CP4D, Honeywell T6 wired.** Fallback OpenTherm thermostats with no Home Assistant integration: nothing
  to turn off in Home Assistant.

### Settings it needs to heat, and the catalogue

Some devices heat only when certain settings are right. **Settings it needs to heat**, on the page of each valve or
thermostat Tepore sends a target to, says which settings must be right, up to three conditions, all of which must match. The
settings and the values offered are the device's own, read from Home Assistant:

- **Mode**: Home Assistant's mode of the device, only Heat. Tepore switches it.
- **Preset**: one of the presets the device offers, such as `manual`, never `off`. Tepore switches it.
- **Another setting of the same device**: a select, a switch or a listed binary sensor (window, door, opening,
  presence or occupancy), with one of its values (`off` allowed). Tepore only reads it and never changes it (Keeping a device
  in the mode it heats in, above). The child lock and the setting of Remote temperature are greyed, since Tepore writes them.

**Add a condition** adds one, the bin beside a condition removes it, and nothing changes until you press Save. **Send the
temperature again after Tepore changes one of these** is for valves that forget it then. With no condition, or only settings
Tepore reads, Tepore never switches the device's mode. A saved change applies at once.

**The catalogue.** Tepore has a catalogue built in that says what it knows about some models: that the Moes ZTRV-S01 heats only
on preset `manual`, how the Sonoff TRVZB and TRV-ZBT take the room's reading, and how to find a child lock. It only suggests:
when Tepore first reads a device it fills what is checked and the child lock from the catalogue, marked **Not checked yet**, and
from then on they are yours; how a valve takes a reading is only suggested, and stored when you save it. A device the catalogue
does not know gets Heat, with the target sent again.

The same can be done through the engine API, in Developer tools › API console, with `devices.set_heat_state`; `devices.get` shows
what is stored.

**Profiles are gone.** The capability profiles, which filled these settings in 0.97.0, and the **dev profile** are
removed. A dev profile's text is kept in one decision record (Developer tools › Decisions, `config.changed`, "dev
profile removed"); the devices it filled keep their settings.

### Clear the setup

**Settings › Advanced › Clear the setup** removes every room and device (with their answers, sensor orders, corrections and
mute flags), every schedule and every change by hand, and opens Settings › Add rooms to start again. The confirmation names how many rooms and devices will go; if
the setup changed in the meantime, the panel shows the new counts and asks again. It keeps the home and its name, the
recorded history (decisions, readings and the rooms' and outside history, until retention removes them), the add-on options and the sign-in token. This
is not the same as **Start fresh** in safe mode, which sets the whole database aside.

### Developer tools

Developer tools (Settings › Advanced) are for checking what the engine does, without a shell. They are visible to Home
Assistant admins (and to the API token in Docker). The Back arrow returns to the page they were opened from
(Settings › Advanced, or the safe-mode page), whichever of the views below is open.
- **Status:** the engine's status, key fields first, then the whole of it.
- **Logs:** the engine's most recent 1 000 log lines, live, filtered by level and module, with a pause control. It shows
  the engine's `log_level`: lines below it are not kept, so an empty view at `warn` is expected. Tokens are replaced by
  `[redacted]`. The lines live in memory only and are lost when the add-on restarts; the add-on's Log tab keeps its own.
- **Decisions:** the decision records with filters; select one to see its explanation and the records that share its
  trace.
- **Telemetry:** the recorded readings, by room, device and field.
- **Timeline:** decisions and readings of a room or a device over a chosen window.
- **API console:** pick a method, write its parameters as JSON, and **Send**. It has your full permissions, changes
  included, and keeps the last 20 calls in the page only. `engine.hello`, `subscribe` and `unsubscribe` act on the
  panel's own connection.

In safe mode, Status, Logs and the console work; the other views say the engine is in safe mode.

## Options

| Option | Default | Meaning |
|---|---|---|
| `log_level` | `info` | Minimum log level: `debug`, `info`, `warn` or `error`. |
| `retention_months` | `12` | How many months of decision records, device readings and the rooms' and outside history to keep (1 to 120). Older ones are deleted. |
| `include_store_in_backups` | `false` | Whether Home Assistant backups include a copy of the engine's database. |

An invalid option puts the engine in safe mode at startup; the panel and the add-on log say which option is wrong.

## Backups

The live database is never put in a backup: copying it while the engine writes could produce a broken copy.

- **Option off (the default):** backups contain no engine data. Restoring one starts the engine with a fresh,
  empty database.
- **Option on:** just before each backup the engine writes a consistent snapshot of its database, the backup
  includes that snapshot, and the snapshot is deleted again once the backup is done. The database holds the readings of
  every device bound to a room, so backups grow with it: a few MB a day, up to 1–2 GB at 12 months.

Restoring is automatic. When the add-on starts with no database but with a snapshot from a restored backup, it checks
the snapshot and uses it. If the snapshot is damaged, was written by a newer version of the add-on, or cannot be put in
place, the engine enters safe mode instead: the panel explains it, the snapshot stays where it is, and you choose
between starting fresh (the snapshot is kept at `/data/backup/engine.db.rejected`) and restoring another backup.

## Safe mode

When the engine meets a problem it can explain, at startup or when its database stops accepting writes, it does not stop. It stays up in safe mode: it makes no
decisions, writes nothing to any device, and the Tepore panel shows what is wrong and what you can do. The add-on log
repeats it every 5 minutes, and Home Assistant shows a notification.

| Problem | What you can do |
|---|---|
| An option is invalid, or the options file is unreadable | Correct it in the add-on's Configuration tab (saving rewrites the file) and restart the add-on. |
| The database was written by a newer version | Install that version or a later one: it opens the database as it is. |
| A database update failed (it was rolled back) | Reinstall a version of Tepore that uses the schema the panel names (for 0.81.0: 0.8.0): it opens the database as it is. Do not start fresh: nothing is lost. Or restore a Home Assistant backup that includes Tepore's data. |
| The database cannot be opened or read | **Start fresh** from the panel: the database files are moved aside (renamed with `.bad.` and a time), never deleted, and the engine starts with an empty database. Or restore a Home Assistant backup that includes Tepore's data (taken with `include_store_in_backups` on). |
| A restored backup's data was rejected or could not be put in place | **Start fresh** from the panel (the backup's file is kept), or restore another backup. |
| The check for a restored backup failed | Fix the cause named in the panel (for example a permission) and restart the add-on. |
| Tepore's built-in catalogue cannot be loaded | Update Tepore, or restore the backup Home Assistant made before the update. The panel names the catalogue and the reason. |
| The database stopped accepting writes while running (for 2 minutes) | Fix the cause (for example free disk space) and restart the add-on. Or restore a Home Assistant backup that includes Tepore's data, or, last, **Start fresh**, which sets the database aside. |

A version cannot be downgraded once it has updated the database. Going back to an older version is only possible by
restoring a backup of that older version taken with `include_store_in_backups` on. Without such a backup, the older
version can only start with a fresh database.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Stopped normally |
| 1 | Unexpected error (please report it, with the add-on log) |
| 2 | Bad arguments, or `engine devices` with unusable options |
| 5 | The engine could not serve its page (see below) |
| 6 | The backup snapshot could not be written (Home Assistant reports it in the backup's log) |
| 7 | `engine devices` could not read Home Assistant (developers only) |
| 8 | `engine call` or `engine timeline` could not connect or sign in, or the engine refused the request (Docker) |
| 11 | `engine token reset` could not remove the token file (Docker) |

## If the add-on stops with exit code 5

The engine could not serve its page: another process holds its port, or serving failed. Restart the add-on; if it
happens again, report it with the add-on log.

## Running in Docker without Home Assistant OS

The same image runs on its own, next to any Home Assistant you can reach. The Docker engine has its own database,
separate from any add-on's.

1. Pick the image for your machine: `ghcr.io/flevanti/tepore-amd64` or `ghcr.io/flevanti/tepore-aarch64` (Apple
   silicon, Raspberry Pi), tagged with the version, for example `0.81.0`.
2. Create a writable volume for `/data` and put an `options.json` in it, readable only by you (mode `0600`):

   ```json
   {"ha_url": "http://192.168.1.10:8123", "ha_token": "<long-lived access token>"}
   ```

   The token comes from Home Assistant: your profile → Security → Long-lived access tokens, for an administrator user.
   `ha_url` must be reachable from inside the container: use an IP address when `.local` names do not resolve there.
   The add-on's options (`log_level`, `retention_months`, `include_store_in_backups`) work here too. Do not set
   `SUPERVISOR_TOKEN`: with it the engine behaves as the add-on and refuses every browser.
3. Start it, publishing port 8099:

   ```
   docker run -d --name tepore -v tepore-data:/data -p 8099:8099 ghcr.io/flevanti/tepore-aarch64:0.81.0
   ```

4. Read the one-time setup code from `docker logs tepore` (the line "setup code for the first sign-in"). Open
   `http://localhost:8099`, paste the code, and keep the token the page shows: `engine call` needs it. Then set up the
   home in the page, as in "Setting up your home" above.
5. Optionally, call the engine API from a shell with `engine call`, inside the container. The first time, the setup
   code can stand in for the token, and the token is printed:

   ```
   docker exec -e TEPORE_API_TOKEN=<setup code> tepore engine call engine.status
   docker exec -e TEPORE_API_TOKEN=<token> tepore engine call rooms.create '{"name":"Lounge","heating_type":"ufh"}'
   ```

   Keep the token out of shell history you share.
6. Lost the token? `docker exec tepore engine token reset`, then `docker restart tepore`, and a new setup code is in
   the log.
7. Read what happened with `engine timeline`: decisions and device readings as readable lines, in Home Assistant's
   time zone. `--from` and `--to` take a time (RFC 3339) or how long ago (`2h`); a window is at most 7 days.

   ```
   docker exec -e TEPORE_API_TOKEN=<token> tepore engine timeline --from 2h
   docker exec -e TEPORE_API_TOKEN=<token> tepore engine timeline --room <room id>
   docker exec -e TEPORE_API_TOKEN=<token> tepore engine timeline --decision <id> --window 30m
   ```

   `--decision` explains one decision: its record, the decisions that share its trace, and the readings before it.
   `--json` prints the raw result. The panel's Developer → Timeline shows the same.

The engine serves plain HTTP. Before it leaves your machine, put TLS in front of it with a reverse proxy, which must pass
the original `Host` header (for nginx, `proxy_set_header Host $host;`).
