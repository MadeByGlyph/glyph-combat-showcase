# GLYPH Combat

GLYPH Combat is a personal match journal for **WARDOGS** on Windows. Log kills, deaths and assists by hand, then compare the latest match with your full history. Your records stay on your PC.

## Development on hold

We’re enjoying WARDOGS so much that we built GLYPH Combat to keep track of our matches and see how we fare against familiar opponents. **WARDOGS is the only game we’re building for right now.** We may bring GLYPH Combat to other games if they offer reliable access to match data.

We tried using optical character recognition (OCR) to read combat events from the screen. It was too unreliable to trust the resulting match totals and opponent rankings. The Windows edition still supports manual entries and a fictional demo.

Development is on hold until BULKHEAD explains how players can access their own match data on official servers or announces a supported API, event feed or export. We need kills, deaths, assists and opponent names for each match. A live feed could update the overlay during play. A post-match export could let us import completed matches.

## Match dashboard

In this fictional match on Sabatula, the sample player finished with 11 kills, 4 deaths and 4 assists. Vanta topped the opponent list for that match, while JetJet led across all three matches. The two rankings sit side by side so you can spot how a rivalry changes over time.

![Demo dashboard showing match totals, opponent rankings, a personal event feed and three matches](screenshots/dashboard.png)

## Floating overlay

Press **F9** to show or hide the panel. It opens in click-through mode so you can keep playing. Press **F10** to move the panel, adjust its size and opacity, or switch between **Latest match** and **All time**. Select an opponent to copy your matchup stats.

![GLYPH Combat overlay with the five top opponents in the Sabatula demo match](screenshots/overlay.png)

## Match history and exports

Review past matches by player profile or export your records as CSV and JSON. The demo keeps its fictional matches separate from your own log.

**Windows x64 · Version 1.0.0**  
The standalone edition uses manual entries and works without screen capture or game modifications.
