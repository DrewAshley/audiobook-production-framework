# Audiobook Production Framework
Independent demonstration of a proposed production SOP, drawing on professional spoken-word editing and mastering experience. Not a claim of completed audiobook client credits.

## Workflow & acceptance gates
| Stage | Owner | Output / gate |
|---|---|---|
| Intake | Producer + rights holder | Locked manuscript, narration permissions, outlet-specific specs, schedule and glossary |
| Pilot | Narrator + engineer | 3–5 minute chapter excerpt; approved voice, pacing, room and processing |
| Recording | Narrator | Lossless WAV, consistent mic placement and room; slate and identify retakes |
| Editing | Dialogue editor | Match manuscript; retain natural breaths; repair noise and edit audible seams |
| Proof | Independent listener | Full real-time or attentive chapter proof against manuscript; timestamp pickup list |
| Pickup | Narrator + editor | Resolve every flagged error; match tone and timbre |
| Master | Engineer | Chapter-consistent levels, transparent dynamics; lossless archive and delivery encoding |
| QC | Engineer + proofreader | Automated report plus human listening, metadata, chapter order and file review |
| Delivery | Producer + rights holder | Final approval, secure handoff, receipt, version manifest |

## Recording & organization
Record a short room-tone sample, avoid clipping and heavy baked-in processing, maintain stable setup. Always preserve untouched source. Use project-local, access-controlled folders:
```
01_manuscript/
02_raw/ch01/
03_edit/ch01/
04_pickups/
05_master/
06_delivery/
07_qc/
```
Name files `book_ch01_edit_v02.wav`; never overwrite an approved master. Use the supplied manifest and pickup log. Confirm target deliverable format and naming with distributor before export.

## Delivery specification worksheet
Fill in required codec, CBR/VBR policy, bit rate, channels, sample rate, maximum chapter duration, peak metric and ceiling, RMS or loudness range, room-tone/noise requirement, head/tail spacing, sample/credits requirements, and narration eligibility. Link the authoritative spec, log the revision date and obtain rights-holder approval. A generic QC preset is not a distribution guarantee. For ACX, start at [ACX Help](https://help.acx.com/) and verify both technical requirements and narration/distribution eligibility; AI acceptance varies by distributor/program.

## Sign-off
Use the QC toolkit to flag level/format problems. Check room-tone regions separately, all missing or substituted words, pronunciation, foreign terms, chapter headings, abrupt edits, repeated phrases, consistency, excessive noise reduction, and artifact-free encoded playback. No file goes to distribution with open critical defects. Keep approved checklist with delivery.
