# How the user works with Orbi

This document explains the reasoning behind product decisions and identifies open questions. The [requirements](requirements.md) describe the expected behavior for the first release.

## What makes the daily workflow effective

The user can spend an entire workday without remembering to open an app. The display stays in sight on the desk. The user cycles through the queue, leaves the task they expect to do next in focus, and acts when an opportunity arises. A refresh that changes the selection can remove that reminder. Keeping undated tasks only on the phone carries the same risk.

The user creates tasks, adjusts routines, and records completions away from the desk on their phone. Most tasks repeat. The user configures routines occasionally but checks and completes tasks several times a day. Keep common routines quick to set up and advanced settings optional. A PWA also helps keep development and maintenance simple.

## Scenarios for evaluating proposals

- **Priority and execution order.** Taking medication and filling the water bottle should appear early because both are quick morning tasks. Issuing an invoice can be equally important but requires time and access to the user's personal computer. For much of the day, only the work laptop is on. Priority orders the queue. The user decides what fits the moment. Frequent ties already take mental effort to resolve. Persistent manual ordering may help.
- **Water bottle.** The user currently has one morning reminder and sometimes forgets to refill the bottle in the afternoon. The most appealing option was to bring the task back a few hours after completion. This avoids duplicate routines with artificial priorities. Four hours, three completions, and a 20:00 cutoff are examples to test. The user has no fixed preference for those values.
- **Travel and overdue tasks.** The firmware had to reschedule overdue TickTick routines to avoid requiring one completion per missed day. Check that one completion clears the backlog after a trip when the policy keeps one occurrence pending. Keep independent obligations separate when the policy accumulates occurrences.
- **Timing and visibility.** In TickTick, the user makes tasks available at the start of the day, rarely uses notifications, and has never set individual task times. Setup complexity limited experimentation. The user is open to trying other approaches. Evaluate whether hiding or reordering tasks helps without causing missed opportunities.
- **History.** The user does not currently review statistics. They want to keep records for future analysis, potentially with AI, to identify improvements to routines and the user experience.

## Device constraints and room for change

The [active task-display firmware](https://github.com/lfalcaolopes/task-display/tree/main/firmware/esp32-oled) lives in a separate repository. On the original development machine, the checkout is at `~/dev/task-display`. Check `firmware/esp32-oled` for current behavior. The USB Arduino prototype is legacy hardware.

The 128 × 64 OLED has limited space. The user tested several combinations of fonts, task counts, and counter placement on the device. Preserve legibility when evaluating new features. The prototype has one button, but the breadboard allows experiments with more controls if a frequent action warrants them. Both projects can evolve together.

At revision `eb96b96`, the firmware reads up to 16 Inbox tasks due today or earlier. It polls every 30 minutes and refreshes after certain actions. For Orbi, check how to navigate beyond 16 items without hiding pending tasks, include undated tasks, and identify each occurrence consistently. Showing two tasks at a time is a deliberate interface choice. The 16-item memory limit is a firmware decision.

## Planning and open decisions

The initial product scope is documented. The agreed sequence is to discuss architecture and technology choices, the domain model, the API contract, mobile design, and testable milestones before implementation.

- **Architecture.** The [technology and deployment choices](architecture.md) reflect personal use in Brazil, low operating costs and a possible future move to a shared VPS. A public release is a distant possibility. Public registration, subscription plans and collaboration are outside the first release.
- **Synchronization.** Changes from another client are infrequent. A delay of 15 to 30 minutes is acceptable. Start with the current 30-minute display cadence and measure actual usage before shortening it. Keep the phone available independently of the display. Revisit push delivery only if this delay causes missed opportunities.
- **Integrations.** Use [revocable device credentials](api.md#access) with limited permissions. Defer agent access. Whether agents use the API directly or through MCP remains open.
- **Scope.** The user does not use lists, tags, or categories. Revisit these features only when a concrete need arises.
