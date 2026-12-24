# Quietline

Private chats, groups and channels for Windows and Mac. The only way into a conversation is an invite code that works once.

![Quietline showing a group chat](screenshot.png)

> **Nobody independent has checked this app's security.** If a leak could put someone in danger, use [Signal](https://signal.org) instead.

## What it does

- **Chats, groups and channels.** Everyone writes in a group. Only the owner writes in a channel. Up to 100 people each.
- **One-time invite codes.** Each code lets in one person, once, within 7 days. No phone number or email address is needed.
- **Encrypted from end to end**, with protection against future quantum computers.
- **The fun part.** Emojis and text memes by name (`/fire`, `/shrug`), reactions, your own stickers, polls, messages that burn after reading, and four themes.
- **Files** up to 25 MB, **disappearing messages**, and **safety numbers** to rule out an impostor.
- **Your own relay.** One person's computer passes the messages on, through Tor. It can't read them, and nothing has to be rented.

## Download

| System | File | Status |
|---|---|---|
| Windows 10 and 11, 64-bit | [Quietline-1.1-Windows.zip](downloads/Quietline-1.1-Windows.zip) | Works on a real Windows PC |
| macOS 11 or later, Apple and Intel | [Quietline-1.1-Mac.zip](downloads/Quietline-1.1-Mac.zip) | Test version. 1.0.1 has connected with a Windows PC on a real Mac. 1.1 is new, and has not run on a Mac yet. |

To check a download, compare it with [SHA256SUMS.txt](downloads/SHA256SUMS.txt).

### Windows

1. Unzip the file and run `Quietline.exe`.
2. Windows may say the publisher is unknown, because the app isn't signed. Choose **More info**, then **Run anyway**.

### Mac

1. Unzip the file and drag Quietline to your Applications folder.
2. Open it. macOS blocks it the first time, because it isn't registered with Apple.
3. Go to **System Settings, Privacy & Security**, scroll down, and choose **Open Anyway**. You do this once.

### Updating from an earlier version

Quit the old version first, or the new one only brings the old one back up. Closing the window is not enough.

- **Windows:** right-click the Quietline icon beside the clock and choose **Quit**. If you can't find it, end **Quietline private messenger** in Task Manager. Then replace `Quietline.exe` with the new one.
- **Mac:** quit Quietline from the menu bar, replace the app in Applications, and choose **Open Anyway** once more.

Your passphrase and chats are kept.

## Start talking

1. Choose a name and a passphrase. **There is no reset.** If you lose the passphrase, nobody can open your messages.
2. To join someone, choose **Use a code** and paste the code they gave you.
3. To invite someone, first choose a relay. **Run the relay on this PC** (or Mac) is the simplest. Then start a chat, group or channel and send them the code.
4. Compare the safety number in person or on a call, under **Details, Safety number**.

## Type / for the fun part

| Type | What happens |
|---|---|
| `/fire`, `/shrug`, `/tableflip` | The name turns into the emoji or text meme. A list helps as you type. |
| `/poll pizza or tacos` | Everyone can vote. `/poll Are we on tonight?` gets Yes and No. |
| `/burn the code is 4711` | Each person can open it once. Then it is deleted. |
| `/sticker` | Turns any picture into a sticker. Send it with `/` and its name. |

Point at a message and choose **React** to add an emoji. Themes are in **Settings**. In a channel, members can react and vote, and everyone there can see who did.

## Good to know

- Everyone should update to 1.1. Older versions still work, but show polls as text and stickers as files, don't show reactions, and can't open `/burn` messages.
- Messages move only while the computer with the relay is on, awake and running Quietline. It keeps working while Quietline is locked.
- The owner's Quietline has to be open and unlocked to let a new person in.
- Closing the window leaves Quietline running, beside the clock on Windows or in the menu bar on a Mac.
- There is no phone version.

## How it protects you

| Part | How |
|---|---|
| Messages | AES-256-GCM in the MLS protocol (RFC 9420). Every message has its own key, and keys change when someone joins or leaves. |
| Key exchange | X25519 together with ML-KEM-1024. An attacker has to break both. |
| Signatures | Ed25519 together with ML-DSA-87. Both must be valid. |
| Your computer | Everything is encrypted under your passphrase (Argon2id), and a key file if you choose one. |
| Network | Everything goes through Tor, so the relay sees no names and no internet addresses. |

There is no hidden way in for anyone, including whoever runs the relay.

## Limits

- It can't protect a computer that is hacked, or stop someone from photographing a screen. That includes `/burn` messages.
- Someone who is removed keeps what they already received.
- The relay can see when scrambled data comes and goes, and its rounded size.
- Your network can see that you use Tor. Some networks block it.
- On a Mac, the relay's own key is in a private file, so turn on FileVault if your Mac runs the relay.

## Questions

**Is it free?** Yes. There are no accounts, ads or subscriptions.

**Can whoever runs the relay read my messages?** No. The relay only passes on scrambled data.

**What if I forget my passphrase?** Your messages can't be recovered. You can erase everything, set up again and ask for new invite codes.

**My code doesn't work.** Each code works once and expires after 7 days. Ask for a new one.

**It says it is connecting for a long time.** The first connection through Tor can take a minute. Some work, school and public networks block Tor.

**Can I read the source code?** It isn't published at the moment, so you can't check these claims for yourself.

## Help and problems

Something broken? [Open an issue](../../issues/new/choose). Never post an invite code, relay code or passphrase. For a security problem, read [SECURITY.md](SECURITY.md) first. Changes in each version are in [CHANGELOG.md](CHANGELOG.md).

Quietline includes Tor, made by the Tor Project, which does not endorse it. Licences for the parts made by others are in [licences](licences).
