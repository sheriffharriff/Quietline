# Quietline
QUIETLINE 1.0.0
Private chats, groups and channels for Windows 10 and 11 (64-bit)

START
1. Unzip the folder and run Quietline.exe. Windows may say the publisher is
   unknown, because the app is not signed. Choose "More info", "Run anyway".
2. Choose a name and a passphrase. There is no reset if you lose it.
3. Choose "Run the relay on this PC", or paste a relay code from someone else.
4. Start a chat, group or channel, and send the invite code to the person.
   Each code lets in one person, once, within 7 days.
5. Compare the safety number in person or on a call (Details, Safety number).

GOOD TO KNOW
- Everyone needs Quietline on a Windows PC. There is no phone version.
- Messages move only while the PC with the relay is on and Quietline runs
  there. It keeps working while locked. "Start with Windows" is in Settings.
- The owner's Quietline has to be open and unlocked to let a new person in.
- Closing the window leaves Quietline beside the clock. Right-click it to quit.
- Files can be up to 25 MB. Chats, groups and channels hold up to 100 people.
- Only the owner writes in a channel. Only the owner invites and removes.

WHAT PROTECTS YOU
- Every message has its own key. Keys change when someone joins or leaves.
- X25519 with ML-KEM-1024 and Ed25519 with ML-DSA-87: both of each pair would
  have to be broken. Messages use AES-256-GCM, in the MLS protocol (RFC 9420).
- Everything on this PC is encrypted under your passphrase (Argon2id), and a
  key file if you chose one.
- All traffic goes through Tor. The relay sees scrambled data of rounded
  sizes, and when it comes and goes. It sees no names and no addresses.
- There is no hidden way in for anyone, including whoever runs the relay.

LIMITS
- Nobody independent has checked this app. If a leak could put someone in
  danger, use Signal.
- It cannot protect a PC that is hacked, or stop anyone from photographing
  a screen. Someone who is removed keeps what they already received.
- Your network can see that you use Tor. Some networks block it.

Quietline includes Tor, made by the Tor Project, which does not endorse it.
Licences are in the "licences" folder.
