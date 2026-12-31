# Devices reach the Server with their own key; rules count only with the Admin's signature

The Admin changes settings on a Device from a distance without a remote help session: the Device fetches its rules from the Server (ADR-0002). That connection crosses the internet, and whoever controls it controls the Device. Decided on 2026-11-27:

- **Device to Server:** HTTPS with certificates on both sides (mutual TLS). The Server is reachable from the internet. Its interface for Devices refuses, in the TLS handshake, every connection without the certificate of an enrolled Device. The Device's private key is created on the Device in the Android Keystore and never leaves it. The Device accepts only the Server key it was given at enrolment.
- **Admin to Server:** the Admin signs in with a passkey, not a password, on an interface separate from the one for Devices.
- **Rules:** a Device applies a rule only if it carries the signature of an admin key the Device trusts. The admin key is not stored on the Server. The signature also covers the Device the rule is for and a rising number. A Device refuses a rule for another Device, and a rule whose number is not higher than the last one it applied. An approval is a rule in this sense. So is the order to install an APK from the Server; it names the APK by its hash.
- **Handover:** the list of admin keys a Device trusts is itself changed by a signed rule. So an Admin can hand over to another person, move to a new phone, or add a second Admin.
- **Loss:** a recovery key, created at setup and kept offline, can do one thing only: put a new admin key in place of all earlier ones. So it also helps when an admin key is stolen. Whoever has the recovery key can take over the Devices. If it is lost too, the way out on the Device remains, and the Device is enrolled again.

## Considered Options

- **Server reachable only through a VPN:** a little less to attack, but every Device needs a third-party VPN app that is always on (against ADR-0005), and no rule arrives while the VPN is down.
- **Rules only at home on the Wi-Fi:** contradicts ADR-0002, which wants Devices managed while away.
- **A list of apps that may talk to the Server:** rejected. A package name can be forged; the Server admits a Device by its key.
- **Passkeys for Devices:** a passkey needs a person who confirms. The key in the Android Keystore is the same technique without one.
- **Trusting whatever the Server sends:** simpler, but then whoever takes over the Server has all Devices.
- **Signatures only for rules that lock:** fewer confirmations for the Admin, but two paths in the code.

## Consequences

- This narrows a consequence of ADR-0002: whoever takes over the Server can still read the reports and withhold rules, but can no longer lock a Device, install or remove apps, or change rules. Withholding has an effect: a locked Device stays locked, and a Device keeps trusting a stolen admin key until the change reaches it.
- An approval (ADR-0003) counts only with the Admin's signature. The Server stores it and passes it on.
- The Admin confirms every change of rules with the admin key, so the Admin needs a tool that holds it.
- The way out on the Device must work without the admin key and without the recovery key.
- Not decided yet:
  - How a Device is enrolled and gets the Server key and the first admin key. The QR code of ADR-0001 is the candidate for the factory reset; the way with `adb` has none yet.
  - Where the admin key lives, and how the tool that holds it shows the Admin what is signed without trusting the Server.
  - The form of the recovery key. A printed code is the candidate.
  - How the rising number works with two Admins and after a recovery.
  - How the Server shuts out a lost Device, and how Devices get a new Server key.
  - Whether the Server asks a Device for key attestation, to show that the key sits in real hardware inside PDM.
