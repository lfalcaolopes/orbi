# Current context

Orbi has completed Discover and Define and is ready for Develop. The [approved design brief](design/02-define/design-brief.md) focuses on keeping up with personal routines while traveling and making routines easy to change. The [next-action prototype](design/prototypes/next-action.html) compares three alternatives. The owner has not selected one. Product scope, behavior, platform and architecture remain open.

The following accounts describe the owner's current setup.

## Everyday use

The owner captures tasks in TickTick on a phone, often when unable to act. They also adjust routines and record completions away from the desk. They can go a workday without remembering to open an app. At the desk, they cycle through tasks and leave a likely next action visible. They worry that a change of selection during refresh could displace that reminder, or that an undated item kept only on the phone could be forgotten.

Most tasks repeat. The owner configures routines occasionally, rarely uses notifications and reports that setup effort has limited experimentation with individual task times. They use priority mainly to influence display order and report that ties take effort to resolve. They do not currently use tags, categories or multiple lists, or regularly review statistics.

## Examples from daily life

- A morning reminder helps with water, but afternoon refills sometimes slip. Stretching usually happens during coffee.
- Issuing an invoice requires the personal computer. Often only the work laptop is on. Logging work hours can wait until the next morning or longer when a competing task takes the available break.
- After travel, missed water refills no longer matter, while household chores may still need attention. The owner reports that TickTick can require a completion for each missed day. Their display firmware works around this by rescheduling late recurring tasks.
- The owner shortens titles to fit the display. Checking the bins can fulfill the intention even if no trash needs taking out.

## Current device

The owner built a desk display with one button and a 128 × 64 OLED. They tried different fonts, task counts and counter positions before choosing to show two tasks at a time. The [active ESP32 firmware](https://github.com/lfalcaolopes/task-display/tree/main/firmware/esp32-oled) is in a separate repository. Check `~/dev/task-display/firmware/esp32-oled` when available. The USB Arduino prototype is legacy hardware.

## Research sources

Choose sources for the question at hand. The participant accounts describe one person's experience. The walkthrough replaced the diary study. There are no longitudinal observations.

- [Interview](design/01-discover/user-interview.md) covers capture, reminders, interruptions and travel.
- [Task walkthrough](design/01-discover/task-walkthrough.md) separates the screenshot description, recalled examples, scenario responses and subsequent corrections.
- [Domain research](design/01-discover/domain-research.md) reviews published evidence on noticing, remembering and acting.
- [Competitive research](design/01-discover/competitive-research.md) compares documented product behavior without hands-on testing.
- [Analogous research](design/01-discover/analogous-research.md) explores other settings and the limits of each comparison.
