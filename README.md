# Flight Ride Planner

Time your airport Uber to your flight, and hear about it when the flight changes.

**Status: in progress.** This is a design and a starter skill. The Zapier automation is not built yet.

## What it will do
1. Find flight confirmations in your email and calendar.
2. Work out a pickup time with your own buffer.
3. Give you an Uber estimate and booking link.
4. Put the flight and ride on your calendar.
5. Watch for flight changes and alert you (design still to come).

## What it will not do
It does not book or change rides for you. You reserve in the Uber app, where you can add your flight number for airport pickups.

## Setup
1. Copy `settings.example.yaml` to `settings.yaml` and fill in your details.
2. Add `SKILL.md` as a skill in your AI assistant, and give it your settings.

Never commit `settings.yaml` or an API key.

## Planned pieces
- Zapier for the parts that run on their own
- A flight data service such as FlightAware AeroAPI for status checks
