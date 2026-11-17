# TFT EAS 943

The TFT EAS 943 is a telephone access unit that can interface directly with the EAS 911 via a user calling in by telephone who enters commands via DTMF.

The RJ11 jack on the 943 needs to be connected to a telephone network of some kind, and the DE-9 port should be connected to the COM3 port on the EAS 911 with a straight-through cable.

In the EAS 911 settings, make sure COM3 is configured for `DTMF INTERFACE` and port speed is `9600`.

## DTMF Commands

Commands below are provided by _[Cable](https://cctl.me)_.

```TFT EAS 911 COM 3 Commands:
FORMAT: *PPPXX#
(PPP = PIN, XX = Command)
Available commands:
    09 > Voice Record (1,33,222)
    11 > Voice Playback (33,222)
    20 > Live Patch with On-Air Relay (1,22)
    21 > Announcement Record (1,33,222)
    22 > Announcement Playback (33,222)
    30 > Weekly Test (2)
    31 > Weekly Test with ATTN Tone (2)
    40 > Originate (2)
    41 > Originate with Prerecorded Audio (2)
    42 > Originate with Live Patch (2)
    43 > EOM (2)
    91 > Reboot

For Record Commands (And Live Playback) use # to stop.
Originate Commands are in the format CMD, EEE, FX, DUR (Live)
CMD > *PPP4X#
EEE > Event Code (Refer to Event Sheet)
FX > Front Panel Location Keys (Numbered) <EX. "1" would be the key with "1" on it.>
DUR > Duration. Lead with 0 for minutes (Ex, 01 is 15)
(Live) > Add # when done patching live audio if needed.

943:
DTMF: All DTMF keys from phone are sent
G: This key means "Hangup". TFT Responds with "0"

TFT RESP:
0: DENY
1: RECVR AUDIO > 943, EAS AUDIO ON (ACK/RECORD)
2: RECVR AUDIO > EXT, EAS AUDIO ON (ACK/RESET)
3: RECVR AUDIO > EXT, EAS AUDIO OFF (ACK/MUTE)
```

### Event Sheet

Event codes are from the EAS 911+ manual.

| Code | Description | Number |
|---|---|---:|
| EAN | National Emergency Action Notification | N/A |
| EAT | National Emergency Action Termination | N/A |
| NIC | National Information Center Message | N/A |
| NPT | National Periodic Test | N/A |
| ADR | Administrative Message | 1 |
| AVA | Avalanche Watch | 2 |
| AVW | Avalanche Warning | 3 |
| BZW | Blizzard Warning | 4 |
| CAE | Child Abduction Emergency | 5 |
| CDW | Civil Danger Warning | 6 |
| CEM | Civil Emergency Message | 7 |
| CFA | Coastal Flood Watch | 8 |
| CFW | Coastal Flood Warning | 9 |
| DSW | Dust Storm Warning | 10 |
| EQW | Earthquake Warning | 11 |
| EVI | Immediate Evacuation Notice | 12 |
| FRW | Fire Warning | 13 |
| FFA | Flash Flood Watch | 14 |
| FFW | Flash Flood Warning | 15 |
| FFS | Flash Flood Statement | 16 |
| FLA | Flood Watch | 17 |
| FLS | Flood Statement | 18 |
| FLW | Flood Warning | 19 |
| HMW | Hazardous Materials Warning | 20 |
| HWA | High Wind Watch | 21 |
| HWW | High Wind Warning | 22 |
| HUA | Hurricane Watch | 23 |
| HUW | Hurricane Warning | 24 |
| HLS | Hurricane Statement | 25 |
| LEW | Law Enforcement Warning | 26 |
| LAE | Local Area Emergency | 27 |
| NMN | Network Message Notification | 28 |
| TOE | 911 Telephone Outage Emergency | 29 |
| NUW | Nuclear Power Plant Warning | 30 |
| DMO | Practice/Demo Warning | 31 |
| RHW | Radiological Hazard Warning | 32 |
| RMT | Required Monthly Test | 33 |
| RWT | Required Weekly Test | 34 |
| SVA | Severe Thunderstorm Watch | 35 |
| SVR | Severe Thunderstorm Warning | 36 |
| SVS | Severe Weather Statement | 37 |
| SPW | Shelter in Place Warning | 38 |
| SMW | Special Marine Warning | 39 |
| SPS | Special Weather Statement | 40 |
| TOA | Tornado Watch | 41 |
| TOR | Tornado Warning | 42 |
| TRA | Tropical Storm Watch | 43 |
| TRW | Tropical Storm Warning | 44 |
| TSA | Tsunami Watch | 45 |
| TSW | Tsunami Warning | 46 |
| VOA | Volcano Watch | 47 |
| VOW | Volcano Warning | 48 |
| WSA | Winter Storm Watch | 49 |
| WSW | Winter Storm Warning | 50 |

## Audio Wiring

The EAS 943 has two sets of audio connections on the back: EAS audio in/out and receiver audio in/out.

Receiver out from the EAS 943 can be connected to one of the inputs on the EAS 911 (may need to be Input 1) and the receiver in of the EAS 943 can be wired to the audio out of the EAS 911. This should allow recording and playback of audio for an event.

The exact purpose of the EAS in/out are not entirely known, but it may be some type of passthrough for an EAS audio input to the EAS 911.
