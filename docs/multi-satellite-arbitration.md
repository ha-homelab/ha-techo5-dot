# One response when several satellites hear a wake word

TECHO5 can choose one responding device before starting its assistant. Home
Assistant also has a separate duplicate-wake filter. They solve different
parts of the problem: TECHO5 compares how clearly devices heard the wake word;
HA accepts the first matching wake phrase and rejects closely following ones.
Neither is a universal, failure-proof lock across unrelated voice products.

This review uses TECHO5 shared-source revision
`2ae3c75776eb04f614295ceba7de3cfcf60e531f` and HA Core `2026.10.4`. The reviewed
TECHO5 nearest-device source also matches pre-release revision `892cdef6663`.
Check the installed software on every participating device; the Dot or Show
hardware name alone does not establish compatibility.

## TECHO5 nearest-device selection

Enable **Nearest device answers** on each participating TECHO5 device and
enter the same private **House word** through each device's admitted setup
page. Keep device names unique. A 300 ms window and 0 dB offset are the default
starting point; the supported ranges are 100–500 ms and −30 to +30 dB.
[Settings source](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/config/nearest.go)

Devices discover each other through `_techo5._tcp.local` and exchange signed
claims directly over the device HTTP port, at `/nearest`. Claims identify the
source, one wake attempt, the wake-word identifier and a numeric score. They
do not carry recorded audio. The reviewed protocol is version 2 and does not
accept version 1 claims. Its signature uses a key derived from the House word
and binds the claim to its recipient; timestamp and nonce checks prevent
accepting stale or repeated claims. Device clocks must agree within five
seconds. The API key, HA token and House word are separate credentials.
[Discovery](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/announce/peers.go),
[authentication](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/nearest/auth.go#L18-L44)

The score measures speech standing out above that device's own noise floor,
using the preceding 1.2 seconds, plus the configured offset. It is not the
wake classifier's confidence and does not measure physical distance. A tie
goes to the name that sorts first. A device already answering retains the
turn. The selected device forwards microphone history so the short election
does not discard speech immediately after the wake word.
[Selection](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/nearest/nearest.go#L294-L431),
[measurement](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/hardware/mic/standout.go)

**Match the active model identifiers, not only their visible phrase.** The
reviewed TECHO5 code uses the active wake-model ID in its claim and compares
that field exactly. Two separately named models can recognize the same
spoken phrase yet participate in different elections. Check the active ID
and deployed model on each device before adjusting thresholds or offsets.
[Claim identifier](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/nearest/nearest.go#L156-L166),
[matching](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/nearest/nearest.go#L381-L406)

Wi-Fi client isolation, multicast filtering, unreachable HTTP endpoints,
different House words, incompatible protocol versions or detections farther
apart than the election window can prevent coordination. TECHO5 deliberately
fails open: a device still answers when it cannot coordinate. Settings
sharing and automatic intercom answering (**Drop In**) can remain off; they
are not prerequisites for nearest-device selection.

## Mixing Dots with Echo Show or another satellite application

If a Show runs a compatible TECHO5 build with the same protocol, model ID and
House word, it can participate in the same election as a Dot. Different
microphones can require measured per-device offsets. A Show running EchoMuse,
Kiosk Satellite, stock Alexa or another application is not automatically a
TECHO5 peer merely because it appears in the same HA installation. Verify
that application's actual arbitration implementation first.

For satellites using the same HA Core instance, the built-in duplicate-wake
filter is a useful additional layer. Core `2026.10.4` remembers the exact
`wake_word_phrase` string for two seconds. When an on-device wake request
supplies that field, the check runs before speech recognition. The first
request wins; there is no comparison of microphone quality or distance.
Direct LLM/realtime backends that bypass the HA pipeline do not use this
filter. Omitting the phrase or sending differently spelled phrases prevents
the requests from sharing the same filter key.
[HA policy](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_pipeline/run.py#L309-L318),
[cooldown](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_pipeline/const.py#L15-L16),
[pre-STT check](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_pipeline/default_pipeline.py#L1063-L1072)

The HA phrase and the TECHO5 election ID are different checks. TECHO5 normally
reports the model's spoken phrase to HA, while using its active model ID for
the direct election. Validate both when coordinating independently trained
models across applications.
[Phrase mapping](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/voice/conversation.go#L1248-L1264)

For a mixed installation, first inspect the supported
`assist_satellite/get_configuration` metadata on each HA satellite. Compare
the active models' `wake_word` strings, including capitalization, punctuation
and suffixes such as `(personal)`. Where the other application supports an
outgoing wake-phrase setting, aligning that metadata with the working Dot is
a smaller change than replacing either firmware or model weights. Also keep
its pipeline selection consistent: the ESPHome integration uses the reported
phrase to choose a wake slot's pipeline.
[HA configuration endpoint](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_satellite/websocket_api.py#L77-L108),
[pipeline selection](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/esphome/assist_satellite.py#L574-L587)

On the reviewed TECHO5 on-device-wake path, the satellite sends that model
phrase unchanged with a request to start at STT. A turn continuing a
server-side wake-word run follows a different path; a first-slot turn opened
after closing such a run can deliberately send an empty phrase. Do not assume
every button press, follow-up or server-side wake goes through the same
duplicate check as a normal on-device wake. Confirm behavior for the actual
mode being tested.
[Turn start](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/voice/conversation.go#L932-L944),
[wire request](https://github.com/HuskerMinion/go-esphome-device/blob/c95d595dafe6/voice.go#L152-L178)

## Verified mixed-installation findings — 29 October 2026

The reviewed installation has two TECHO5 Dots and two Echo Show 5 Gen2
devices running VACA `0.13.4+myshka.10-sip.1`. All four use the same HA Core
instance and the local assistant pipeline. Their primary wake model IDs
match, but their HA phrase metadata does not:

- Both Dots report `Привет, Мышка (personal)`.
- Both Shows advertise `Привет, Мышка` in their Wyoming model information.

VACA sends a model ID in its Wyoming detection event. HA resolves that ID
to the advertised model phrase before applying its duplicate filter.
Matching IDs across different transports therefore does not compensate
for the different phrase strings. Existing run metadata also showed a
Show and a Dot reaching STT about 289 ms apart and both reaching intent
processing. No new recording was needed for this inspection.

The minimal planned change is to give all four devices one exact outgoing
HA phrase, preserving the working model IDs, weights and audio frontend.
Choose the side with a supported metadata update path, refresh the affected
integration's model information, and read it back before testing. This
review did **not** deploy that alignment or verify cross-device suppression
with all four devices.

The reviewed VACA code already handles `duplicate_wake_up_detected` as a
quiet duplicate cancellation, without its recognition-error chime or toast.
Its screen can still wake before the server rejects the turn. A Show may
also reach HA before a Dot finishes its existing 300 ms local election;
HA's winner is consequently not guaranteed to be the nearest microphone.

There are two additional client metadata issues to address before claiming
complete behavior: VACA currently reports its configured primary ID for
manual and auxiliary wake events, and some TECHO5 manual starts also carry
the model phrase. One Show still had an auxiliary `hey_jarvis` model active
at inspection. Manual starts should have an explicit, tested bypass and
auxiliary events should identify the model that actually fired. Normal VACA
continuations already omit a new detection event.

Acceptance should cover overlapping acoustic wakes, each room separately,
manual starts, any retained auxiliary word, and independent users. HA's
two-second phrase gate is global, so independent users saying the same
phrase in that window may suppress each other. It is not a lock lasting
through the entire conversation. A true nearest-device election across
both applications requires a compatible pre-pipeline protocol and
comparable audio scores in VACA; a shared HA automation alone cannot
provide that behavior.

## Why a late HA automation is only a fallback

TECHO5 exposes a **Cancel request** button. It can stop a running assistant
turn, including its speech, but by then an intent may already have controlled
a light or another device. Reacting to several satellites becoming active is
therefore not equivalent to choosing one before their pipelines begin.
Do not cancel unrelated conversations, music, calls or alarms globally.
[Native cancellation](https://github.com/HuskerMinion/techo5/blob/2ae3c75776eb04f614295ceba7de3cfcf60e531f/echod/internal/feature/voice/voice.go#L224-L235)

HA's wake interception endpoint consumes one upcoming on-device wake and ends
that attempted pipeline; it is not a buffered pause-and-resume election API.
Likewise, a WebSocket client can cancel the pipeline it started by
unsubscribing, but this does not provide a general stop service for other
satellites. A robust coordinator across incompatible applications needs an
explicit pre-pipeline hook, buffered audio and a shared turn decision in
those applications or their server integration. That is a separate software
feature, not a Lovelace setting.
[Wake interception](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_satellite/entity.py#L454-L480),
[owned pipeline cancellation](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/assist_pipeline/websocket_api.py#L247-L255)

## Verify without overclaiming the result

First inventory each application's version, active model ID, reported HA
phrase and assistant backend. Then test a genuine wake from each room and
from an overlapping listening position. Record which device answered and
inspect the corresponding bounded logs.

- `nearest device: another heard it better` identifies a verified peer claim
  and names the winning device.
- `nearest device: another had already answered` indicates a verified reply
  that caused this device to yield.
- `another device answered first` records the separate HA duplicate policy.
- `nearest device: answering` alone proves only this device's local decision.

One audible answer in one trial does not establish coordination: perhaps
only one microphone detected the wake word. Discovery counts and the absence
of authentication warnings are also insufficient. Keep the working wake
model unchanged while verifying coordination, and tune election timing or
hardware offsets only after collecting repeatable evidence.
