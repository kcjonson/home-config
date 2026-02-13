# Gentle Wake

A gradual wake-up system that fades on lights and music before the alarm time.

## Requirements

### Alarms

- Two independent alarms: **Alarm A** (primary) and **Alarm B** (secondary)
- Each alarm has:
  - A configurable time
  - An on/off toggle
  - Day-of-week selection (e.g. weekdays only, specific days)

#### Overlap

- Two alarms overlap when their full wake windows (including light fade and music offset) would intersect
- The UI should prevent the user from saving an overlapping configuration when possible (e.g. warning or blocking the time/day change)
- If overlapping alarms occur despite this (e.g. config changes to fade duration create a new overlap), Alarm A takes priority and Alarm B is skipped for that day

### Lights

- A configured set of lights fades from off to on over a configurable duration
- The fade begins before the alarm time so that lights reach full brightness at the alarm time
- Example: alarm at 6:30 AM with a 20-minute fade starts the lights at 6:10 AM

### Music

- Music begins playing at volume 0 and fades to a configurable maximum volume
- The fade begins before the alarm time by a configurable offset
- Music reaches max volume at the alarm time
- The music source is configurable (e.g. web stream URL, playlist, or any media type supported by the playback platform; default: KEXP stream)
- The target media player is configurable
- Example: alarm at 6:30 AM with a 10-minute offset starts music at 6:20 AM at volume 0, reaching max volume at 6:30 AM

### Fade Curves

Human perception of brightness and loudness is logarithmic (Weber–Fechner law), not linear. A linear fade in raw values feels like a sharp jump at the start and barely any change at the end. Fade curves should account for this:

- **Lights** — use an ease-in curve (slow start, gradual acceleration), mimicking a natural sunrise. Barely perceptible at first, then steadily brightening. This is gentler for waking.
- **Volume** — use a logarithmic curve (audio taper). This is the audio industry standard and makes the volume increase feel perceptually even throughout the fade.

Neither fade should be linear.

### Color Temperature

If the target lights support color temperature adjustment, the fade should simulate a natural sunrise color progression alongside the brightness fade:

| Phase         | Color Temperature | Description                  |
|---------------|-------------------|------------------------------|
| Fade start    | ~1,800 K          | Deep red/orange (sunrise)    |
| Mid-fade      | ~2,700 K          | Warm white (soft incandescent)|
| Alarm time    | ~4,000 K          | Neutral white (morning light)|

- The color temperature shifts from warm to cool over the same duration as the brightness fade
- The transition should follow the same ease-in curve used for brightness — slow at first, accelerating toward the end
- If lights do not support color temperature control, this step is skipped — brightness-only fade is still valid
- The final color temperature (~4,000 K) is chosen as a comfortable morning light; full daylight (5,500–6,500 K) is too harsh for waking

This mimics the natural sky progression at sunrise: deep red from Rayleigh scattering (long atmospheric path) → orange → warm white → neutral daylight as the sun rises above the horizon.

### Wake Log

Each time an alarm is resolved, the system records an entry:

| Field        | Description                                                        |
|--------------|--------------------------------------------------------------------|
| Timestamp    | When the user acted (wall-clock time)                              |
| Alarm        | Which alarm (A or B)                                               |
| Scheduled    | The configured alarm time (e.g. 6:30 AM)                          |
| Action       | The stop type: **I'm Up**, **Snooze**, or **Dismiss**             |
| Fade elapsed | How far into the fade the action occurred (e.g. 12 of 20 minutes) |

- A single alarm session may produce multiple log entries (e.g. one or more Snoozes followed by an I'm Up)
- The log is append-only and retained indefinitely for analysis
- **Purpose:** if a user consistently hits "I'm Up" halfway through the fade, the alarm time may be set too early — the actual wake time is later than intended. Conversely, if the user always acts before the fade finishes, the fade duration could be shortened or the alarm time shifted forward. This data enables manual tuning and could support future automation.

### Shared Configuration

Both alarms share a single base configuration:

- **Target lights** — which lights to control
- **Target speaker** — which media player / speaker to use
- **Music source** — what to play (default: KEXP stream); could be a web stream URL, playlist, or other media supported by the playback platform
- **Light fade duration** — how long the light fade takes
- **Max volume** — target volume at alarm time
- **Music offset** — how long before alarm time music starts
- **Snooze duration** — how long a snooze lasts

These settings apply to both alarms equally. Per-alarm settings are limited to time, days, and on/off.

### UI

#### Goals

- Optimized for a vertical phone screen
- Core alarm controls must be visible without scrolling ("above the fold")
- Everyday actions (toggle, change time) require minimal taps
- Advanced configuration is accessible but not prominent

#### Main Screen

- Two alarm cards, stacked vertically, each showing:
  - **On/off toggle** — large, obvious, single-tap
  - **Alarm time** — displayed prominently; tappable to edit
  - **Day-of-week selector** — compact row of day buttons (M T W T F S S); tappable to toggle individual days
  - **Skip next** — a button/toggle to skip the next scheduled occurrence
- No other controls on the main screen

#### Skip Next Behavior

- When "skip next" is active, the alarm will not fire on its next scheduled day
- After that day passes (or the alarm would have fired), "skip next" automatically clears
- The alarm card should visually indicate when skip is active (e.g. muted styling, "Skipping tomorrow" label)
- Skipping does not change the on/off state — the alarm remains enabled for all subsequent days

#### Settings Screen

- Accessible from the main screen (e.g. gear icon or "Settings" link)
- Contains shared configuration (applies to both alarms):
  - Target lights
  - Target speaker
  - Music source
  - Light fade duration
  - Max volume
  - Music offset
  - Snooze duration

#### Wireframe

```
┌──────────────────────────┐
│       Gentle Wake        │
│                    ⚙     │
├──────────────────────────┤
│                          │
│  ┌────────────────────┐  │
│  │  6:30 AM       [ON]│  │
│  │  M T W T F · ·     │  │
│  │          Skip next ○│  │
│  └────────────────────┘  │
│                          │
│  ┌────────────────────┐  │
│  │  7:45 AM      [OFF]│  │
│  │  · · · · · S S     │  │
│  │          Skip next ○│  │
│  └────────────────────┘  │
│                          │
└──────────────────────────┘
```

- `[ON]` / `[OFF]` — large toggle switch
- `M T W T F · ·` — active days highlighted, inactive days dimmed
- `⚙` — link to settings screen
- `○` — skip-next toggle (fills/checks when active)

#### Active Alarm

When an alarm is firing (the fade is in progress or has completed), the UI replaces the normal alarm card with an active alarm screen showing three actions:

- **Dismiss** — turns off lights and stops music; the wake-up is cancelled
- **Snooze** — lights and music hold at their current levels; after a configurable snooze duration, the fade resumes from where it left off
- **I'm Up** — lights go to full brightness and music jumps to max volume immediately

##### Behavior

- The active alarm state begins when the fade starts (i.e. at the earliest of the light fade or music fade)
- If no action is taken, lights and music remain at their alarm-time levels indefinitely until the user interacts
- After **Dismiss**, the system resets — no further fading, lights off, music off
- After **Snooze**, a countdown begins; when it expires, the fade resumes from its paused levels
- Multiple snoozes are allowed
- After **I'm Up**, lights and music stay at max — no further action needed from the system
- In all cases, the alarm card returns to its normal idle state once the active alarm is resolved

##### Wireframe (Active Alarm)

```
┌──────────────────────────┐
│       Gentle Wake        │
├──────────────────────────┤
│                          │
│  ┌────────────────────┐  │
│  │                    │  │
│  │      6:30 AM       │  │
│  │     Waking up...   │  │
│  │                    │  │
│  │  ┌──────────────┐  │  │
│  │  │   I'm Up ☀   │  │  │
│  │  └──────────────┘  │  │
│  │                    │  │
│  │  ┌──────┐┌──────┐  │  │
│  │  │Snooze││Dismiss│  │  │
│  │  └──────┘└──────┘  │  │
│  │                    │  │
│  └────────────────────┘  │
│                          │
└──────────────────────────┘
```

- **I'm Up** is the largest, most prominent button (the happy path)
- **Snooze** and **Dismiss** are smaller, side-by-side below

## Implementation

### Alarm Configuration

Alarms are configured via Home Assistant input helpers.

### Light Parameters

| Parameter | Description |
|-----------|-------------|
| Target lights | The lights to control |
| Fade duration | How long the fade-on takes (minutes) |

### Music Parameters

| Parameter | Description |
|-----------|-------------|
| Media player | The player to use |
| Music source | What to play (playlist, station, etc.) |
| Max volume | The target volume at alarm time |
| Music offset | How long before alarm time to start (minutes) |
