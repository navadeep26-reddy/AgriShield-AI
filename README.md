# AgriShield AI

AgriShield brings climate alerts, crop advice and relief payments into one dashboard for farmers. The exported app uses the name **AgriSense**. A separate authority view covers decisions, complaints and fraud review.

## Skills demonstrated

React component design, JSON data modeling, multilingual interfaces and browser speech APIs.

## Explore the source

[All source sections](all%20codessss.txt) are collected in one text file. Search for these names to follow a feature across the app.

| Start with | What to look for |
| --- | --- |
| `ClimateAlert` | How the app represents drought, flood and heatwave warnings |
| `generateClimateData` and `Climate` | How sample conditions reach the dashboard |
| `Advisory` and `VoiceAssistant` | How farmers access guidance in different languages |
| `Wallet` and `Authority` | How the interface separates farmer and administrator tasks |

## Running the app

This repository contains an export. The [HTML shell](agri%20sheld.htm) points to JavaScript and CSS bundles under `/assets/` that are absent from this checkout. Opening it alone cannot render the dashboard.

To run the project locally, restore the original React project files, package manifest and Base44 configuration, then rebuild the assets. The export includes generated climate data, so treat dashboard examples as simulations.
