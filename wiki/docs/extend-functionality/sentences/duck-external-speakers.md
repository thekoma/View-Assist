---
title: Duck External Speakers
---

# Duck External Speakers

### Description

View Assist ducks its own player through the `ducking_volume` setting in the master
configuration, so a satellite lowers the audio it is playing itself. Speakers in the same room
that are not the satellite's own player keep going at full volume, which makes a wake word
spoken over music hard to hear and the answer harder still.

This automation lowers whatever is playing in the satellite's area while the satellite listens
and answers, then puts the volume back.

### Requirements

- The satellite's device must be assigned to an area, and so must the speakers you want ducked.
- The speakers must support `media_player.volume_set`.

### Configuration

| Option | Description | Default |
| ------ | ----------- | ------- |
| Satellites | The Assist satellites whose wake word ducks the room they are in | required |
| Duck level | The volume to duck to, as a percentage of what each speaker is playing at | 30% |
| Restore timeout | How long to wait for the satellite to return to idle before restoring anyway | 30 s |
| Never duck these | Extra media players to leave alone | empty |

### What gets ducked

Every `media_player` in the satellite's area that is playing, except:

- players on the satellite's own device, which handles its own audio
- players provided by the companion app, which View Assist ducks natively
- anything listed in "Never duck these"

If a Music Assistant entity mirrors the satellite's own speaker, it sits on a different device
and survives both exclusions. Add it to "Never duck these" if it ever turns up ducked.

### Notes

The volume is restored only if it is still the value the automation wrote. Turn the music up
during the exchange and the automation leaves your change alone.

Nothing is stored outside the running automation, so a Home Assistant restart in the middle of
an exchange leaves the music low until the next one.

Two satellites sharing one area can still duck the same speakers twice, because each run
snapshots what it finds.

### Changelog

| Version | Description                                                                                        |
| ------- | --------------------------------------------------------------------------------------------------- |
| v 1.0.1 | Fixed a follow-up turn starting a second run that re-ducked already-ducked speakers and never fully restored them |
| v 1.0.0 | Initial release                                                                                     |
