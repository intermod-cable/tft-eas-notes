# TFT EAS 943

The TFT EAS 943 is a telephone controller that can interface directly with the EAS 911 via a user calling in by telephone.

The RJ11 jack on the 943 needs to be connected to a telephone network of some kind, and the DE-9 port should be connected to the COM3 port on the EAS 911 with a straight-through cable.

In the EAS 911 settings, make sure COM3 is configured for `DTMF INTERFACE` and port speed is `9600`.

# DTMF Commands

Commands below are provided by _Cable_.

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
3: RECVR AUDIO > EXT, EAS AUDIO OFF (ACK/MUTE)```
