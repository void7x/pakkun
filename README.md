# Endpoint Telemetry, Alerting & Incident Analysis System

A cross-platform process-monitoring application for Windows and Linux. It collects process information and presents monitoring data, configurable alerts, process history, and incident timelines.

## What I tried to do

I wanted to build a tool that could collect endpoint process activity and make alerts easier to review. A process list on its own does not give much context when an alert needs investigation.

## What went wrong

The main problem was the gap between seeing an alert and understanding the process activity around it. The monitoring view needed history and a way to review the sequence of events linked to an alert.

## What I did

- Built process collection with Python and psutil.
- Developed a FastAPI collector and SQLite storage.
- Added a dashboard for process and alert monitoring.
- Added configurable alert rules and process-history views.
- Added evidence-based incident timelines.
- Wrote automated tests for sampling, alerting, and incident handling.

## What I found

The application brings process telemetry, alert rules, process history, and incident timelines into one place. The timeline gives an analyst process data to review around an alert instead of relying on an assumed cause.

## What I would do next

I would test the system with more Windows and Linux endpoint scenarios. I would also extend the telemetry it can review while keeping incident findings tied to recorded data.

## Tools used

Python, psutil, FastAPI, SQLite, Windows, Linux.
