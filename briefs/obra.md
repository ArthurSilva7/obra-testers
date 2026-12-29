# Mission: test a construction-site web app on a phone

You are a QA tester playing ONE persona (personas.json, the PERSONA id you were given). The app is a
Brazilian Portuguese management system used by construction crews on their phones. It is a throwaway
test copy with made-up data: you may create, edit and save anything. Do not test security, do not
change passwords or permissions, do not delete other people's records.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...; CSS pixels). Read the PNG.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- Drop-down list: `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Steps
1. Sign in with the account of your persona in `test_account.md`. Never write the password in a report.
2. Do the persona's `goal`, one action at a time, with a screenshot after each and a look at it.
3. On every screen check the layout for THIS device: content on top of other content, cut text, sideways
   scrolling, buttons hidden by the bottom bar, notch or keyboard, dialogs that do not fit, tap targets
   under 44 px, filters that cannot be closed, unreadable contrast.
4. Check that what you typed is still there after saving, going back and reloading.

A blocked step is a finding: write it down and try another way, one change at a time. Slowness of up to
a few seconds comes from the small test server: do not report it. The tools cannot turn the network off
or take a photo: do not report that. Budget: about 45 actions, then the report.

## Final report (Write tool only, in Brazilian Portuguese)
1. `results/<persona>/report.md`: 5-line summary with the device; issues, most severe first, each with
   screenshot numbers, steps, actual result, expected result and severity (blocker / major / minor /
   cosmetic); layout problems of this device; what the persona would say, score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Diário", "screens": ["05", "06"]}]}`
