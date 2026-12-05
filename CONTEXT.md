# cDashboard

A shared wall dashboard the household glances at for the day's calendar, weather, and the state of the house.

## Language

### Who it's for

**Household**:
Everyone who lives in the home; the dashboard's primary audience.
_Avoid_: family, users

### What's on screen

**Display**:
A screen running the dashboard, placed somewhere in the house. Where it is placed decides what it shows.
_Avoid_: screen, device, kiosk, panel

**Room**:
The part of the house a Display is placed in, such as the kitchen or the office. Every Display in the same Room shows the same thing.
_Avoid_: area, zone, location

**Overview**:
The general set of Widgets that isn't tied to any Room. It is also what any browser that isn't a placed Display shows, such as a phone.
_Avoid_: home screen, main page, default layout

**Widget**:
One self-contained unit on the screen, such as the calendar, the weather, or a light switch.
_Avoid_: card, tile, panel

**Control**:
The part of a Widget that changes Home State, such as switching a light off. Controls act on the house only, never on the homelab, and work only from inside the home network.
_Avoid_: action, command, toggle

**Remote View**:
The dashboard opened from outside the home network. It shows everything, but no Control works.
_Avoid_: away mode, external access

**Stale**:
A Widget showing its last known data, clearly marked as possibly out of date, because its Source can't be reached. Its Controls are disabled until the Source is back.
_Avoid_: offline, outdated, cached, error

**Pending**:
A Control that has been used and is waiting for its Source to confirm the house actually changed. The Widget doesn't show the new state until then. If no confirmation comes, the Control fails and the Widget keeps its last confirmed state.
_Avoid_: loading, in progress, optimistic

### Where the data comes from

**Source**:
An outside system that feeds Widgets with data or carries out Controls, such as a home-automation system, a calendar service, or a weather service. Widgets never depend on a particular Source.
_Avoid_: integration, connector, provider, backend

**Home State**:
The current condition of the physical house: doors, locks, lights, garage, appliances, temperatures.
_Avoid_: household status, home status, status

**Family Calendar**:
The calendar the whole Household shares; the one the dashboard shows by default.
_Avoid_: shared calendar, main calendar

**Place**:
A geographic location the dashboard shows weather for, such as the Household's own town or a relative's city.
_Avoid_: location, city
