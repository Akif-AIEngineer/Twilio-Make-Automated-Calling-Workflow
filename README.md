# Automated Multi-Branch Calling Workflow (Make.com + Twilio)

**Author:** MD AKIF AZAD

## Project Overview
A scheduled outbound calling automation prototype built on **Make.com** integrating **Twilio (`Create a Call`)** modules with a central **Router** for multi-branch call distribution.

## Workflow Architecture
- **Schedule:** Configured on Make.com to trigger `Every 15 minutes`.
- **Initial Module:** `Twilio` (`Create a Call`).
- **Branching Logic:** Central `Router` module splitting into **3 parallel `Twilio` (`Create a Call`) branches** for multi-destination or tiered calling flows.
- **Deployment Note:** Saved in prototype (`Inactive`) mode; production outbound calling requires active Twilio account credentials and calling credit.

## Workflow Screenshot
![Make.com Twilio Calling Router Workflow](Twilio-Make-Calling-Workflow.jpg)
