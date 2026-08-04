# External Speaker Ducking Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a View Assist automation blueprint that lowers the volume of the speakers in a satellite's area while that satellite listens and answers, then restores it.

**Architecture:** One automation, `mode: parallel`, triggered by any selected `assist_satellite` entity entering `listening`. The run computes its targets from the triggering satellite's area, snapshots their volumes into a run variable, ducks them to a percentage of the snapshot, waits for the satellite to return to `idle` (or a timeout), and restores each speaker only if its volume is still the one the run wrote.

**Tech Stack:** Home Assistant automation blueprint YAML (2024.10+ plural keys `triggers:` / `actions:`, `- trigger:` / `- action:`), Jinja templates with `area_id`, `area_entities`, `device_id`, `device_entities`, `integration_entities`. Verification through the Home Assistant REST API (`/api/template`, `/api/states`, `/api/config/automation/config/<id>`) and the WebSocket API (`blueprint/save`, `trace/get`) against the live instance at `$HASS_SERVER`.

## Global Constraints

- Blueprint version string in the description: `View Assist duckexternalspeakers v 1.0.0`.
- Duck level is a percentage of each speaker's current volume, never an absolute level.
- Exclusions, in this order: entities on the satellite's own device, `integration_entities('vaca')`, the user's `excluded_players`.
- Only speakers whose state is `playing` and whose `volume_level` is not `none` are touched.
- Restore only when the speaker's current volume is within `0.02` of the value this run wrote.
- Blueprint text (names, descriptions) in English, to match the rest of the repository.
- No helper entities: all state lives in the automation run.
- `HASS_SERVER` and `HASS_TOKEN` are already in the environment. The scratchpad for throwaway files is `/private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad`.
- Live reference satellite: `assist_satellite.assistant_soggiorno_assist_satellite`, area `Soggiorno`, speaker under test `media_player.soggiorno` (Music Assistant).

---

### Task 1: Verify the selection and arithmetic templates against the live instance

No repository files change in this task. It produces the exact template text that Task 2 pastes into the blueprint, proven against real entities.

**Files:**
- Create: `<scratchpad>/duck_select.json` (throwaway request body)
- Create: `<scratchpad>/duck_math.json` (throwaway request body)

**Interfaces:**
- Consumes: nothing.
- Produces: two verified template bodies. Task 2 embeds them as the `targets` and `snapshot` variables and as the `volume_level` expressions.

- [ ] **Step 1: Write the selection template request**

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
python3 - <<'PY'
import json
tmpl = """
{% set satellite = 'assist_satellite.assistant_soggiorno_assist_satellite' %}
{% set excluded_players = [] %}
{% set own = device_entities(device_id(satellite)) %}
{% set vaca = integration_entities('vaca') %}
{% set ns = namespace(items=[]) %}
{% for e in area_entities(area_id(satellite)) if e.startswith('media_player.') %}
  {% if e not in own and e not in vaca and e not in excluded_players
        and is_state(e, 'playing') and state_attr(e, 'volume_level') is not none %}
    {% set ns.items = ns.items + [{'entity_id': e, 'volume': state_attr(e, 'volume_level')}] %}
  {% endif %}
{% endfor %}
{{ ns.items }}
"""
json.dump({"template": tmpl}, open("duck_select.json", "w"))
PY
```

- [ ] **Step 2: Render it and check the result**

```bash
curl -s -m 15 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d @duck_select.json "$HASS_SERVER/api/template"
```

Expected, with music playing in the Soggiorno: a one-item list naming the Music Assistant speaker and its current volume, for example
`[{'entity_id': 'media_player.soggiorno', 'volume': 0.35}]`.

Expected, with nothing playing in that area: `[]`.

If the list contains `media_player.assistant_soggiorno_media_player` or
`media_player.soggiorno_assistant_soggiorno_media_player`, the exclusion sets are wrong: stop and
fix the template before continuing.

- [ ] **Step 3: Render the same template with the speaker excluded**

```bash
python3 - <<'PY'
import json
d = json.load(open("duck_select.json"))
d["template"] = d["template"].replace(
    "{% set excluded_players = [] %}",
    "{% set excluded_players = ['media_player.soggiorno'] %}")
json.dump(d, open("duck_select_excluded.json", "w"))
PY
curl -s -m 15 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d @duck_select_excluded.json "$HASS_SERVER/api/template"
```

Expected: `[]`. This proves the `excluded_players` input path.

- [ ] **Step 4: Write and render the duck arithmetic**

```bash
python3 - <<'PY'
import json
tmpl = """
{% set duck_percent = 30 %}
{% for v in [1.0, 0.5, 0.35, 0.1, 0.03] %}
{{ v }} -> {{ (v * duck_percent / 100) | round(2) }}
{% endfor %}
"""
json.dump({"template": tmpl}, open("duck_math.json", "w"))
PY
curl -s -m 15 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d @duck_math.json "$HASS_SERVER/api/template"
```

Expected exactly:

```
1.0 -> 0.3
0.5 -> 0.15
0.35 -> 0.1
0.1 -> 0.03
0.03 -> 0.01
```

`0.35` gives `0.1`, not `0.11`: the product is `0.105` and `round(2)` breaks that tie downwards.
Blank lines between the rendered rows come from the loop's own newlines and mean nothing here.

Every result stays inside 0–1 and never rises above the input, which is the property the design
depends on. No commit: nothing in the repository changed.

---

### Task 2: Write and install the blueprint

**Files:**
- Create: `View_Assist_custom_sentences/Duck_External_Speakers/blueprint-duckexternalspeakers.yaml`
- Create: `<scratchpad>/check_bp.py` (throwaway YAML check)

**Interfaces:**
- Consumes: the two template bodies verified in Task 1.
- Produces: the blueprint installed at path `dinki/blueprint-duckexternalspeakers.yaml` on the live instance, with inputs named `satellites`, `duck_percent`, `restore_timeout`, `excluded_players`. Task 3 creates an automation against exactly those input names.

- [ ] **Step 1: Create the blueprint file**

```yaml
blueprint:
  name: View Assist - Duck External Speakers
  description:
    Lower the volume of the speakers in the room while a View Assist satellite is
    listening and answering, then put it back (View Assist duckexternalspeakers
    v 1.0.0)
  domain: automation
  input:
    satellites:
      name: Satellites
      description: The Assist satellites whose wake word should duck the room they are in
      selector:
        entity:
          filter:
            - domain: assist_satellite
          multiple: true
    duck_percent:
      name: Duck level
      description:
        The volume to duck to, as a percentage of what each speaker is playing at.
        30 means a speaker at 0.5 drops to 0.15.
      default: 30
      selector:
        number:
          min: 5
          max: 95
          step: 5
          unit_of_measurement: "%"
          mode: slider
    restore_timeout:
      name: Restore timeout
      description:
        How long to wait for the satellite to return to idle before restoring the
        volume anyway, in seconds
      default: 30
      selector:
        number:
          min: 5
          max: 300
          step: 5
          unit_of_measurement: s
          mode: box
    excluded_players:
      name: Never duck these
      description:
        Extra media players to leave alone. The satellite's own speaker and the
        companion app players are already excluded, since View Assist ducks those
        itself.
      default: []
      selector:
        entity:
          filter:
            - domain: media_player
          multiple: true
mode: parallel
max: 10
triggers:
  - trigger: state
    entity_id: !input satellites
    to: listening
variables:
  duck_percent: !input duck_percent
  excluded_players: !input excluded_players
  satellite: "{{ trigger.entity_id }}"
  snapshot: >
    {% set own = device_entities(device_id(satellite)) %}
    {% set vaca = integration_entities('vaca') %}
    {% set ns = namespace(items=[]) %}
    {% for e in area_entities(area_id(satellite)) if e.startswith('media_player.') %}
      {% if e not in own and e not in vaca and e not in excluded_players
            and is_state(e, 'playing') and state_attr(e, 'volume_level') is not none %}
        {% set ns.items = ns.items + [{'entity_id': e, 'volume': state_attr(e, 'volume_level')}] %}
      {% endif %}
    {% endfor %}
    {{ ns.items }}
actions:
  - condition: template
    value_template: "{{ snapshot | count > 0 }}"
  - repeat:
      for_each: "{{ snapshot }}"
      sequence:
        - action: media_player.volume_set
          target:
            entity_id: "{{ repeat.item.entity_id }}"
          data:
            volume_level: "{{ (repeat.item.volume * duck_percent / 100) | round(2) }}"
  - if:
      - condition: template
        value_template: "{{ not is_state(satellite, 'idle') }}"
    then:
      - wait_for_trigger:
          - trigger: template
            value_template: "{{ is_state(satellite, 'idle') }}"
        timeout: !input restore_timeout
        continue_on_timeout: true
  - repeat:
      for_each: "{{ snapshot }}"
      sequence:
        - if:
            - condition: template
              value_template: >
                {{ (state_attr(repeat.item.entity_id, 'volume_level') | float(-1)
                    - ((repeat.item.volume * duck_percent / 100) | round(2))) | abs <= 0.02 }}
          then:
            - action: media_player.volume_set
              target:
                entity_id: "{{ repeat.item.entity_id }}"
              data:
                volume_level: "{{ repeat.item.volume }}"
```

- [ ] **Step 2: Check that it parses and that the inputs are the expected four**

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
cat > check_bp.py <<'PY'
import yaml
class L(yaml.SafeLoader): pass
L.add_multi_constructor("!", lambda l, s, n: f"!{s}")
BP = "/Users/koma/src/View-Assist/View_Assist_custom_sentences/Duck_External_Speakers/blueprint-duckexternalspeakers.yaml"
d = yaml.load(open(BP, encoding="utf-8"), Loader=L)
print("inputs:", sorted(d["blueprint"]["input"]))
print("mode:", d.get("mode"), "max:", d.get("max"))
print("trigger:", d["triggers"])
assert sorted(d["blueprint"]["input"]) == ["duck_percent", "excluded_players", "restore_timeout", "satellites"]
assert d["mode"] == "parallel" and d["max"] == 10
print("OK")
PY
./venv/bin/python check_bp.py
```

Expected: the four input names, `mode: parallel max: 10`, a single state trigger, and `OK`.

- [ ] **Step 3: Install it on the live instance**

Home Assistant validates the blueprint schema during `blueprint/save`, so a malformed blueprint
fails here rather than at run time.

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
./venv/bin/python - <<'PY'
import asyncio, sys
sys.path.insert(0, ".")
from ha_ws import call
BP = "/Users/koma/src/View-Assist/View_Assist_custom_sentences/Duck_External_Speakers/blueprint-duckexternalspeakers.yaml"
r = asyncio.run(call({"type": "blueprint/save", "domain": "automation",
                      "path": "dinki/blueprint-duckexternalspeakers.yaml",
                      "yaml": open(BP, encoding="utf-8").read(),
                      "allow_override": True}))[0]
print("success:", r["success"], r.get("result") or r.get("error"))
PY
```

Expected: `success: True` with `{'overrides_existing': False}` the first time.

- [ ] **Step 4: Commit**

```bash
cd /Users/koma/src/View-Assist
git add View_Assist_custom_sentences/Duck_External_Speakers/blueprint-duckexternalspeakers.yaml
git commit -m "Add Duck External Speakers blueprint (v 1.0.0)"
```

---

### Task 3: Create the automation and prove duck and restore

**Files:**
- Create: `<scratchpad>/duck_automation.py` (throwaway: creates the automation, drives the test)

**Interfaces:**
- Consumes: the installed blueprint path and its four input names from Task 2.
- Produces: automation id `1785860000001` with alias `View Assist - Duck External Speakers`, referenced by Task 4.

- [ ] **Step 1: Create the automation from the blueprint**

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
./venv/bin/python - <<'PY'
import json, os, subprocess
TOKEN, SERVER = os.environ["HASS_TOKEN"], os.environ["HASS_SERVER"]
cfg = {"alias": "View Assist - Duck External Speakers",
       "description": "Abbassa le casse della stanza quando il satellite ascolta",
       "use_blueprint": {"path": "dinki/blueprint-duckexternalspeakers.yaml",
                         "input": {"satellites": ["assist_satellite.assistant_soggiorno_assist_satellite"],
                                   "duck_percent": 30, "restore_timeout": 30}}}
r = subprocess.run(["curl","-s","-m","15","-X","POST","-H",f"Authorization: Bearer {TOKEN}",
                    "-H","Content-Type: application/json",
                    f"{SERVER}/api/config/automation/config/1785860000001","-d",json.dumps(cfg)],
                   capture_output=True, text=True)
print(r.stdout.strip())
PY
```

Expected: `{"result":"ok"}`.

- [ ] **Step 2: Start music in the room and record the volume**

Start playback on `media_player.soggiorno`. The quickest way is the voice command that already
works, spoken or through the conversation API:

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
./venv/bin/python - <<'PY'
import asyncio, sys
sys.path.insert(0, ".")
from ha_ws import call
r = asyncio.run(call({"type": "conversation/process", "text": "metti i beatles", "language": "it",
                      "device_id": "cd414d1ea59e0eec5601ff98f7ac966f"}))[0]
print(r["result"]["response"]["speech"]["plain"]["speech"])
PY
```

Then read the volume it is playing at:

```bash
curl -s -m 10 -H "Authorization: Bearer $HASS_TOKEN" "$HASS_SERVER/api/states/media_player.soggiorno" \
 | python3 -c "import json,sys; a=json.load(sys.stdin); print('stato', a['state'], 'volume', a['attributes'].get('volume_level'))"
```

Expected: `stato playing` and a volume above 0.1, so the ducked value is clearly distinguishable.
Write the number down: it is the value the restore must return to.

- [ ] **Step 3: Simulate the wake word**

Posting a state overrides the entity until its integration pushes the next update, which is enough
to fire the trigger without speaking. View Assist's own listeners watch that entity too, so the
display may show the assist prompt for a moment: expected, and it clears when the state goes back
to `idle` in Step 4.

```bash
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"state":"listening"}' \
  "$HASS_SERVER/api/states/assist_satellite.assistant_soggiorno_assist_satellite" >/dev/null
sleep 2
curl -s -m 10 -H "Authorization: Bearer $HASS_TOKEN" "$HASS_SERVER/api/states/media_player.soggiorno" \
 | python3 -c "import json,sys; print('volume duckizzato:', json.load(sys.stdin)['attributes'].get('volume_level'))"
```

Expected: the volume from Step 2 multiplied by 0.3 and rounded to two decimals.

- [ ] **Step 4: Simulate the end of the exchange**

```bash
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"state":"idle"}' \
  "$HASS_SERVER/api/states/assist_satellite.assistant_soggiorno_assist_satellite" >/dev/null
sleep 2
curl -s -m 10 -H "Authorization: Bearer $HASS_TOKEN" "$HASS_SERVER/api/states/media_player.soggiorno" \
 | python3 -c "import json,sys; print('volume ripristinato:', json.load(sys.stdin)['attributes'].get('volume_level'))"
```

Expected: exactly the volume from Step 2.

- [ ] **Step 5: Read the trace to confirm both service calls**

```bash
cd /private/tmp/claude-501/-Users-koma-src-View-Assist/516cab55-d6eb-4658-bc2c-79cc1c1e6508/scratchpad
./venv/bin/python ha_ws.py '{"type":"trace/list","domain":"automation","item_id":"1785860000001"}' \
 | python3 -c "import json,sys; d=json.load(sys.stdin)['result']; print('run:', d[-1]['run_id'], d[-1]['state']); open('duck_run.txt','w').write(d[-1]['run_id'])"
./venv/bin/python - <<'PY'
import asyncio, json, sys
sys.path.insert(0, ".")
from ha_ws import call
rid = open("duck_run.txt").read().strip()
t = asyncio.run(call({"type":"trace/get","domain":"automation","item_id":"1785860000001","run_id":rid}))[0]["result"]
for path, steps in (t.get("trace") or {}).items():
    for s in steps:
        p = (s.get("result") or {}).get("params") or {}
        if p: print(f"{path}: {p.get('domain')}.{p.get('service')} {json.dumps(p.get('service_data'), ensure_ascii=False)}")
        if s.get("error"): print(f"{path}: ERRORE {s['error']}")
PY
```

Expected: two `media_player.volume_set` calls, the first with the ducked level and the second with
the original, and no error lines. No commit: only the live instance changed.

---

### Task 4: Prove the restore guard

**Files:**
- No new files.

**Interfaces:**
- Consumes: automation id `1785860000001` from Task 3.
- Produces: nothing.

- [ ] **Step 1: Duck again, then change the volume by hand**

```bash
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"state":"listening"}' \
  "$HASS_SERVER/api/states/assist_satellite.assistant_soggiorno_assist_satellite" >/dev/null
sleep 2
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"media_player.soggiorno","volume_level":0.55}' \
  "$HASS_SERVER/api/services/media_player/volume_set" >/dev/null
```

- [ ] **Step 2: End the exchange and check the guard held**

```bash
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"state":"idle"}' \
  "$HASS_SERVER/api/states/assist_satellite.assistant_soggiorno_assist_satellite" >/dev/null
sleep 2
curl -s -m 10 -H "Authorization: Bearer $HASS_TOKEN" "$HASS_SERVER/api/states/media_player.soggiorno" \
 | python3 -c "import json,sys; print('volume finale:', json.load(sys.stdin)['attributes'].get('volume_level'))"
```

Expected: `0.55`. The automation must leave the manual change alone, because the current volume no
longer matches what the run wrote.

- [ ] **Step 3: Restore the room to a sane volume and stop the test music**

```bash
curl -s -m 10 -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"media_player.soggiorno","volume_level":0.35}' \
  "$HASS_SERVER/api/services/media_player/volume_set" >/dev/null
```

No commit.

---

### Task 5: Document the blueprint

**Files:**
- Create: `wiki/docs/extend-functionality/sentences/duck-external-speakers.md`
- Modify: `wiki/docs/extend-functionality/sentences/index.md` (gallery table, alphabetical position after "Device Functions")

**Interfaces:**
- Consumes: the input names and defaults from Task 2.
- Produces: nothing.

- [ ] **Step 1: Write the page**

```markdown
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

### Changelog

| Version | Description     |
| ------- | --------------- |
| v 1.0.0 | Initial release |
```

- [ ] **Step 2: Add the gallery row**

In `wiki/docs/extend-functionality/sentences/index.md`, immediately after the `Device Functions`
row, insert:

```markdown
| [Duck External Speakers](sentences/duck-external-speakers)      | Lower the room's speakers while a satellite listens and answers                        | Universal                                           |
```

- [ ] **Step 3: Check the table still renders as a table**

```bash
cd /Users/koma/src/View-Assist
python3 - <<'PY'
p = "wiki/docs/extend-functionality/sentences/index.md"
rows = [l for l in open(p, encoding="utf-8") if l.startswith("|")]
bad = [l for l in rows if l.count("|") != rows[0].count("|")]
print(f"{len(rows)} righe di tabella, colonne coerenti:", not bad)
for l in bad: print("  KO", l.strip()[:80])
assert not bad
print("OK")
PY
```

Expected: consistent column count and `OK`.

- [ ] **Step 4: Commit**

```bash
cd /Users/koma/src/View-Assist
git add wiki/docs/extend-functionality/sentences/duck-external-speakers.md \
        wiki/docs/extend-functionality/sentences/index.md
git commit -m "Document Duck External Speakers blueprint"
```
