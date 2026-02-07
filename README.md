# MyQ Garage Automation Service

A secure, Dockerized garage automation API deployed on AWS that integrates with MyQ and works with iOS Shortcuts to enable location based open and close. When you enter a geofence around home, it can auto open. When you exit the geofence, it can auto close.

Public repo note: this is a portfolio overview. The production implementation is kept private to avoid exposing security sensitive details such as tokens, device identifiers, and hardened access controls.

## What it does

This service provides an HTTPS API to open and close a MyQ connected garage door. It is designed to pair with iOS Shortcuts automations that run on the phone using a configured geofence around the home. On arrival the Shortcut calls the open endpoint. On departure the Shortcut calls the close endpoint. The API validates the request, calls MyQ, and returns a simple response suitable for Shortcuts. 

## High level architecture

```mermaid
flowchart LR
  P[iPhone<br/>iOS Shortcuts Automations] -->|HTTPS request| A[Garage Automation API<br/>Python service in Docker]
  A -->|MyQ API calls| M[MyQ Cloud]
  M -->|device actions and status| G[Garage Door Opener]
  A --> L[(Logs)]
  A --> S[(Secrets Store<br/>env or parameter store)]
