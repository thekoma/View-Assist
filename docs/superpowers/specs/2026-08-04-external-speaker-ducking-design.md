# External speaker ducking on wake word — design

Date: 2026-08-04

## Problem

View Assist ducks its own media player when a satellite starts listening: the master
configuration carries a single `ducking_volume` value, applied to the satellite's
`mediaplayer_device`. Speakers that are not the satellite's own player keep playing at full
volume, so a wake word spoken over music in the same room gets drowned out and the answer is
hard to hear.

Home Assistant Voice PE and the companion app already handle their own audio. What is missing
is the rest of the room.

## Scope

One automation blueprint, `blueprint-duckexternalspeakers.yaml`, that lowers the volume of the
speakers in the satellite's area while the satellite listens and answers, then puts them back
where they were. It is installed like any other View Assist blueprint, under
`blueprints/automation/`; where it would live in the upstream repository is a question for the
pull request, since the existing folders under `View_Assist_custom_sentences/` all hold
sentence-triggered blueprints and this one is triggered by satellite state.

Out of scope: changing the integration's native ducking, ducking on anything other than a wake
word, and per-speaker duck levels.

## Signal

An `assist_satellite` entity moves through `idle` → `listening` → `processing` → `responding` →
`idle` (`AssistSatelliteState` in `homeassistant/components/assist_satellite/entity.py`).

`listening` is the wake-word edge. Returning to `idle` marks the end of the whole exchange,
including the spoken answer.

## Inputs

| Input | Selector | Default |
| --- | --- | --- |
| `satellites` | entity, domain `assist_satellite`, `multiple: true` | required |
| `duck_percent` | number 5–95, unit `%` | 30 |
| `restore_timeout` | number 5–300, unit seconds | 30 |
| `excluded_players` | entity, domain `media_player`, `multiple: true` | empty |

`duck_percent` is a fraction of each speaker's current volume, not an absolute level, so a
speaker already playing quietly does not jump up.

## Choosing the speakers

Computed at run time from the satellite that fired, so one automation covers every room:

```
candidates = area_entities(area_id(trigger.entity_id))   filtered to media_player
           - device_entities(device_id(trigger.entity_id))   the satellite's own speaker
           - integration_entities('vaca')                    already ducked natively
           - excluded_players
           kept only when state == 'playing' and volume_level is not none
```

Verified against a live instance: the Soggiorno area holds nine media players, and the rule
selects exactly one, the Music Assistant speaker that is playing. The satellite's own esphome
player and the companion-app player are dropped by the two exclusion sets.

A Music Assistant entity that wraps the satellite's own speaker sits on a different device, so
it survives both exclusions. It only matters if that entity is the one playing; list it in
`excluded_players` when that happens.

## Ducking and restoring

1. On `listening`, snapshot `{entity_id: volume_level}` for the selected speakers into a
   variable.
2. Set each speaker to `volume_level * duck_percent / 100`, rounded to two decimals.
3. `wait_for_trigger` for the same satellite entity going to `idle`, with
   `timeout: restore_timeout` and `continue_on_timeout: true`.
4. Restore each snapshot entry, but only when the speaker's current volume is still within
   0.02 of the value written in step 2.

The guard in step 4 is what makes the design safe:

- Raise the music by hand during the exchange and the automation leaves it alone.
- Two wake words in quick succession in one room produce two runs. Each run only restores a
  speaker it still recognises, so whichever order they finish in, the volume ends at the
  original level rather than at an intermediate one.

State lives in the run, so no helper entities are needed. The timeout in step 3 covers every
failure that leaves the satellite stuck. One case it cannot cover is a Home Assistant restart
mid-exchange, which discards the run along with its snapshot and leaves the music low until the
next exchange ducks and restores it. Helper entities would survive that, at the cost of one
helper per speaker created by hand before the blueprint can be used.

## Failure modes

| Case | Behaviour |
| --- | --- |
| Satellite never returns to `idle` | Timeout fires, volumes restored |
| Satellite's device has no area | Candidate list is empty, automation does nothing |
| Speaker stops playing mid-exchange | Restored to its previous volume, inaudible either way |
| Speaker does not support volume | Dropped by the `volume_level is not none` filter |
| Two rooms listening at once | `mode: parallel`, `max: 10`, one run per satellite |

## Verification

Before speaking to it:

- Render the selection template through `/api/template` against a real satellite and confirm
  the candidate list, the exclusions and the snapshot values.
- Render the duck arithmetic for a few volume levels, including one already below the target.

Then, with music playing in the room: speak the wake word, watch `volume_level` drop and come
back, and check the automation trace for both service calls.
