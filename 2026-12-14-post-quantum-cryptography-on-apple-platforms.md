---
title: Post-Quantum Cryptography on Apple Platforms
author: Mattt
category: Cocoa
excerpt: >-
  Did your last URLSession request use post-quantum key exchange?
  I went looking for the answer in URLSessionTaskMetrics,
  but wound up in /usr/bin.
status:
  swift: 6.4
---

Of all the things I can find out about a request I make with `URLSession`,
the one that interests me at the moment is conspicuously absent:

Did we use [post-quantum](https://en.wikipedia.org/wiki/Post-quantum_cryptography)
[key exchange](https://en.wikipedia.org/wiki/Key_exchange)?

And while we're at it, what's the difference between
`X25519MLKEM768` and `XWingMLKEM768X25519`, anyway?

---

On December 2,
Apple [joined eight other companies](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
in backing the U.S. government's call to speed up the adoption of
<abbr title="National Institute of Standards and Technology">NIST</abbr>'s post-quantum standards.
Three days later, [OpenAI and Anthropic](https://openai.com/index/joint-statement-recent-advances-cryptography/)
said that researchers at each company had independently found weaknesses
in the mathematics behind some of the cryptography we use on the Internet.
Both companies had reported their findings to the U.S. government.

If, like me, you suspected Anthropic had buried the lede in one of the
[four papers on lattice cryptography](https://github.com/anthropics/formal-math/tree/main/lattices)
it published on November 30, you can stop looking.
The two companies said the findings were unrelated to those papers
and didn't affect NIST's post-quantum standards.
As for which algorithms _were_ affected,
[your guess is as good as mine](https://polymarket.com/event/cloudflare-ceos-encryption-warning-what-was-found).

In its [advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
for [National Security Systems](https://www.law.cornell.edu/uscode/text/44/3552),
the <abbr title="National Security Agency">NSA</abbr> recommends
taking inventory of the cryptography you use,
then getting your servers and load balancers on
[<abbr title="Transport Layer Security">TLS</abbr>](https://en.wikipedia.org/wiki/Transport_Layer_Security) 1.3
with post-quantum cryptography enabled where available.

Fair enough!
But let's start with that single <abbr title="Hypertext Transfer Protocol">HTTP</abbr> request.

<aside class="parenthetical">

If you have an app in the App Store that pins certificates,
you might want to [skip ahead](#server-certificates).
On December 10, Apple gave certificate authorities a deadline,
and your app could stop connecting well before then.

</aside>

## Checking Your Work

Since iOS 13, `URLSessionTaskTransactionMetrics` has been able to tell us
which version of TLS we used and which cipher suite the server picked.

```swift
final class TLSReporter: NSObject, URLSessionTaskDelegate {
    func urlSession(
        _ session: URLSession,
        task: URLSessionTask,
        didFinishCollecting metrics: URLSessionTaskMetrics
    ) {
        for transaction in metrics.transactionMetrics {
            guard let version = transaction.negotiatedTLSProtocolVersion,
                let suite = transaction.negotiatedTLSCipherSuite
            else { continue }

            print(String(version.rawValue, radix: 16),
                  String(suite.rawValue, radix: 16))
        }
    }
}

let url = URL(string: "https://example.com")!
_ = try await URLSession.shared.data(from: url, delegate: TLSReporter())
// 304 1302
```

In the Security framework's `SecProtocolTypes.h`,
[`tls_protocol_version_t.TLSv13`](https://developer.apple.com/documentation/security/tls_protocol_version_t/tlsv13)
has the raw value `0x0304` and
[`tls_ciphersuite_t.AES_256_GCM_SHA384`](https://developer.apple.com/documentation/security/tls_ciphersuite_t/aes_256_gcm_sha384)
has the raw value `0x1302`.

In other words,
the request used TLS 1.3 with the
[cipher suite](https://en.wikipedia.org/wiki/Cipher_suite)
[`TLS_AES_256_GCM_SHA384`](https://www.rfc-editor.org/rfc/rfc8446.html#appendix-B.4).

You could be forgiven for expecting to find an <abbr title="Ephemeral Elliptic Curve Diffie-Hellman">ECDHE</abbr> in there somewhere.
As of TLS 1.3 the cipher suite tells you how to encrypt the data
([<abbr title="Advanced Encryption Standard">AES</abbr>-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)-[<abbr title="Galois/Counter Mode">GCM</abbr>](https://en.wikipedia.org/wiki/Galois/Counter_Mode), in this case),
but how you came by the key is a separate negotiation.

Down a level, in Network.framework,
`sec_protocol_metadata_t` will get you... the same two numbers.
_Huh?_

I went through the Security, Network, and Foundation headers
in the macOS 27 SDK
looking for a way to get the name of the negotiated key exchange group.

Turns out I should have been looking in `/usr/bin`.

`nscurl` is a command-line tool that comes with macOS.
It makes requests using Apple's networking stack.
As of macOS 26, you can [ask it to report on the TLS handshake](https://support.apple.com/en-us/122756).

```terminal
$ nscurl --tls-diagnostics https://nshipster.com
Starting TLS Diagnostic

Negotiated TLS version (codepoint): 0x0304
Negotiated TLS key exchange group (name): X25519MLKEM768
Negotiated TLS ciphersuite (codepoint): 0x1302
```

See that line in the middle?
That's the property I'd like to have on `URLSessionTaskTransactionMetrics`.

These days, I host NSHipster on Cloudflare.
So I'm reasonably sure what `nscurl` negotiated with Cloudflare.
As for my app, I'm still none the wiser.
Even if I gave it the same URL,
who's to say it'd get the same server?

Of the 19 hosts I tried on December 14,
17 negotiated `X25519MLKEM768` and two negotiated X25519.

<details>
<summary>Expand for the command and the full list, as of <time datetime="2026-12-14T20:31Z">December 14, 2026, at 20:31 UTC</time></summary>

```shell
for host in \
    api.anthropic.com api.apple-cloudkit.com api.openai.com \
    api.push.apple.com api.storekit.itunes.apple.com apple.com \
    developer.apple.com example.com firestore.googleapis.com \
    gateway.icloud.com huggingface.co identity.apple.com \
    nshipster.com s3.amazonaws.com \
    www.cloudflare.com www.nist.gov www.nsa.gov \
    api.github.com api.stripe.com
do
    group=$(nscurl --tls-diagnostics "https://$host" | awk '/group/ { print $NF }')
    printf '%-31s%s\n' "$host" "$group"
done
```

```
api.anthropic.com              X25519MLKEM768
api.apple-cloudkit.com         X25519MLKEM768
api.openai.com                 X25519MLKEM768
api.push.apple.com             X25519MLKEM768
api.storekit.itunes.apple.com  X25519MLKEM768
apple.com                      X25519MLKEM768
developer.apple.com            X25519MLKEM768
example.com                    X25519MLKEM768
firestore.googleapis.com       X25519MLKEM768
gateway.icloud.com             X25519MLKEM768
huggingface.co                 X25519MLKEM768
identity.apple.com             X25519MLKEM768
nshipster.com                  X25519MLKEM768
s3.amazonaws.com               X25519MLKEM768
www.cloudflare.com             X25519MLKEM768
www.nist.gov                   X25519MLKEM768
www.nsa.gov                    X25519MLKEM768
api.github.com                 X25519
api.stripe.com                 X25519
```

</details>

What difference would the extra `MLKEM768` have made?

## Harvest Now, Decrypt Later

Say you sent me a password over a connection that negotiated plain X25519.

You and I could switch to post-quantum cryptography tomorrow.
For as long as I keep using that password, however,
anyone who recorded our exchange has an interest in the progress
of quantum computing 🔮

With a sufficiently large quantum computer,
[Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm)
would make short work of the
[public-key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography)
we've come to rely on, including
[<abbr title="Rivest, Shamir, and Adleman">RSA</abbr>](https://en.wikipedia.org/wiki/RSA_cryptosystem)
and [Diffie-Hellman](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)
in both its original and [elliptic curve](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) varieties.
Nobody's publicly demonstrated such a machine.
But the recording part of
["harvest now, decrypt later"](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later)
is well within the capabilities of a contemporary computer.

Now consider the [signature](https://en.wikipedia.org/wiki/Digital_signature)
that convinced your app it was talking to my server.
To impersonate my server in that conversation using Shor's algorithm,
our eavesdropper would have needed the quantum computer _then_.

Apple's own guidance, from
[a session at <abbr title="Worldwide Developers Conference">WWDC</abbr> 2025](https://developer.apple.com/videos/play/wwdc2025/314/),
puts key exchange first.

> The highest priority in the migration to quantum-secure cryptography
> is to defend against harvest now, decrypt later attacks.

Shor's algorithm doesn't give you the same shortcut for
[symmetric encryption](https://en.wikipedia.org/wiki/Symmetric-key_algorithm)
or [hashing](https://en.wikipedia.org/wiki/Cryptographic_hash_function).
Apple suggests 256-bit symmetric keys where you might have used 128.

And what would Apple have us replace X25519 with?

> Hybrid constructions give the best security assurances
> and are Apple's recommendation for quantum-secure cryptography.

In the case of TLS, we get to keep X25519.
The other half of this [hybrid](https://www.rfc-editor.org/info/rfc9794)
is [<abbr title="Module-Lattice-Based Key-Encapsulation Mechanism">ML-KEM</abbr>](https://en.wikipedia.org/wiki/ML-KEM).
It's been a standard for all of two years,
compared with twenty years of scrutiny for [X25519](https://en.wikipedia.org/wiki/Curve25519).
Should someone find a shortcut to solving the lattice problems
on which ML-KEM depends, I'd be awfully glad to have kept X25519 around.
By combining the two secrets we oblige our eavesdropper to recover both.

## X25519MLKEM768

`X25519MLKEM768` is a key exchange group for TLS 1.3,
standardized in August 2026 as [<abbr title="Request for Comments">RFC</abbr> 10024](https://www.rfc-editor.org/info/rfc10024).
As of iOS 26 and macOS 26,
URLSession and Network.framework offer it by default.

I pointed a Network.framework client on macOS 27
at `openssl s_server` on the same machine.
Here's an excerpt from the ClientHello.

```
ClientHello, Length=1505
  ...
  extension_type=key_share(51), length=1263
    ...
    NamedGroup: X25519MLKEM768 (4588)
    key_exchange:  (len=1216)
    NamedGroup: ecdh_x25519 (29)
    key_exchange:  (len=32)
```

<details>
<summary>Send a ClientHello from Swift and see what OpenSSL receives</summary>

In one Terminal window, start a server with a version of OpenSSL
that supports `-trace`.
I used OpenSSL 4.1.1.

```terminal
$ openssl s_server -accept 127.0.0.1:8443 -nocert -naccept 1 -trace -www
```

Save the following as `Hello.swift` and run `swift Hello.swift`
in a second window.

```swift
import Dispatch
import Network

let connection = NWConnection(host: "localhost", port: 8443, using: .tls)
let done = DispatchSemaphore(value: 0)
connection.stateUpdateHandler = { state in
    switch state {
    case .ready, .failed, .waiting:
        done.signal()
    default:
        break
    }
}
connection.start(queue: .global())
_ = done.wait(timeout: .now() + 5)
connection.cancel()
```

The handshake will fail.
We didn't give the server a certificate.
By then, the first window should have everything we came for.
Look for `key_share`.
The lengths may vary on your Mac.

</details>

The last entry ought to look familiar.
It's the 32-byte public key for plain old X25519.
The entry just above it contains another 32-byte X25519 public key,
preceded by the 1,184 bytes of an ML-KEM-768 encapsulation key.

Why send both?
So the server can get on with it.
Whether it sends back 1,120 bytes for the hybrid or 32 for X25519,
we're done in one round trip.
For a group we advertised but didn't send a share for,
we'd have to send another ClientHello.

{% info %}

Notice the length of that first message, though.
Even a server that's going to ignore all 1,216 bytes
of our unsolicited contribution to post-quantum cryptography
has to read past them.

Apple's support article,
[Prepare your network for quantum-secure encryption in TLS](https://support.apple.com/en-us/122756),
warns that devices may fail to connect to
"some legacy servers due to an incorrect TLS implementation
that fails to read large ClientHello messages".

{% endinfo %}

### When You Don't Get the Hybrid

If you got `X25519` (👎) instead of `X25519MLKEM768` (👍),
or didn't get a key exchange group at all,
here are the three questions I'd ask.

**Who answered?**
If you just enabled the hybrid on your web server
and `nscurl` persists in reporting X25519,
did you by any chance put a load balancer in front of it?
The load balancer (or your <abbr title="Content Delivery Network">CDN</abbr>) may be the one
[choosing the group](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.1.1).
It's free to prefer X25519 even if it supports both.
Any TLS connection it makes to the origin gets a negotiation of its own.

**Did you set a maximum TLS version?**
I tried setting TLS 1.2 as the _minimum_ on my Network.framework client.
It still offered TLS 1.3 and `X25519MLKEM768`.

Then I set TLS 1.2 as the _maximum_
with `sec_protocol_options_set_max_tls_protocol_version`.
That ruled out TLS 1.3, and with it, `X25519MLKEM768`.

Remember those two key shares I sent along just in case?
This time the client left out the entire `key_share` extension.
The ClientHello shrank from 1,505 bytes to 161.

If you're still using Secure Transport,
Apple says you're stuck at TLS 1.2.
Before you retire that code, check what it does with client identities
and how it evaluates trust.
You'll want to reproduce both behaviors.

**Did you supply a [pre-shared key](https://en.wikipedia.org/wiki/Pre-shared_key)?**
I got an even smaller ClientHello by going back to the default TLS settings
and calling `sec_protocol_options_add_pre_shared_key` on macOS 27.

```
ClientHello, Length=155
  cipher_suites (len=10)
    ...
    {0x00, 0xA8} TLS_PSK_WITH_AES_128_GCM_SHA256
    {0x00, 0xA9} TLS_PSK_WITH_AES_256_GCM_SHA384
    {0x00, 0xAF} TLS_PSK_WITH_AES_256_CBC_SHA384
    {0x00, 0xAE} TLS_PSK_WITH_AES_128_CBC_SHA256
```

Where'd TLS 1.3 go?
There's no `supported_versions` extension.
We're back to TLS 1.2, and for once you can read the entire key exchange
off the name of the cipher suite.

<abbr title="Pre-Shared Key">PSK</abbr>.
You already share a secret.

I'd be more interested in how you came by your TLS pre-shared key
than in replacing it with a [certificate](https://en.wikipedia.org/wiki/Public_key_certificate)
to get the hybrid back.
Did you generate a long, random key and deliver it securely to both parties?
Or did the app download it on first launch over the very connection
we've been worrying about?

In all four suites above, there's no public key for Shor's algorithm to work on.
There's also no [forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy).
Get hold of the pre-shared key and you can read past conversations.
And yes, that's AES-128 in first place.
To give AES-256-GCM precedence with `sec_protocol_options_append_tls_ciphersuite`,
you'll have to construct a `tls_ciphersuite_t` yourself
from the raw value `0x00A9`.

Incidentally, [RFC 8784](https://www.rfc-editor.org/info/rfc8784)
adds a pre-shared key to [Internet Key Exchange version 2 (IKEv2)](https://en.wikipedia.org/wiki/Internet_Key_Exchange)
expressly for protection against quantum computers.
That's what the curiously named `ppkConfiguration` property
on `NEVPNProtocolIKEv2` has been doing there since iOS 18.

---

If your app leaves the cryptography to `URLSession`,
you can [pick up again with the signatures Apple handles for you](#what-apple-signs-for-you).

## XWingMLKEM768X25519

Suppose I want to send you a private note.

```plaintext
Meet me at the usual place.
```

I've gone to all this trouble to keep anyone from reading it
on the way to the server, whereupon the server gets to read it.

I'd just as soon keep the rendezvous between you and me.
So I might write something like this in CryptoKit.

```swift
let secret = try myKey.sharedSecretFromKeyAgreement(with: yourPublicKey)
let key = secret.hkdfDerivedSymmetricKey(
    using: SHA256.self,
    salt: salt,
    sharedInfo: info,
    outputByteCount: 32
)
```

How much good did our fancy new TLS handshake do us
if someone makes off with the contents of the notes database?
For `myKey` of type `Curve25519.KeyAgreement.PrivateKey`
or its `P256` equivalent, we're back where we started.

Enter `XWingMLKEM768X25519`.
I don't think I've ever been quite so grateful for `typealias`.

```swift
typealias XWing = XWingMLKEM768X25519
```

X-Wing is a [key encapsulation mechanism](https://en.wikipedia.org/wiki/Key_encapsulation_mechanism)
(<abbr title="Key Encapsulation Mechanism">KEM</abbr>) built from the same two algorithms as the TLS group.
The two produce incompatible shared secrets.

<details>
<summary>How does X-Wing differ from the TLS group?</summary>

Here are the five post-quantum types CryptoKit added in iOS 26,
with `Curve25519` thrown in for scale.
(All sizes are in bytes.)

|                 | Kind      | Public key | Output |
| --------------- | --------- | ---------- | ------ |
| `MLKEM768`      | KEM       | 1,184      | 1,088  |
| `MLKEM1024`     | KEM       | 1,568      | 1,568  |
| [`XWing`](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/) | KEM       | 1,216      | 1,120  |
| [`MLDSA65`](https://en.wikipedia.org/wiki/ML-DSA) | Signature | 1,952      | 3,309  |
| `MLDSA87`       | Signature | 2,592      | 4,627  |
| `Curve25519`    | Either    | 32         | 32, 64 |

For a KEM, the last column is what you send along with the encrypted message.
For a signature algorithm it's the signature itself.
`Curve25519` does double duty here,
with a 32-byte ephemeral public key in <abbr title="Hybrid Public Key Encryption">HPKE</abbr> or a 64-byte signature.

You might be tempted to use X-Wing to implement `X25519MLKEM768`,
but the two don't interoperate.
The TLS key schedule takes all 64 bytes you get
by sticking the two shared secrets together.
[X-Wing](https://datatracker.ietf.org/doc/html/draft-connolly-cfrg-xwing-kem-11#section-5.3)
gives you 32 bytes.
It takes the [<abbr title="Secure Hash Algorithm 3">SHA3</abbr>-256](https://en.wikipedia.org/wiki/SHA-3) hash
of the two secrets, both X25519 public keys and a six-byte label.
(We'll get to those last six bytes.)

The names disagree about which part comes first, and the TLS name is the one that's wrong.
On the wire, the ML-KEM part of an `X25519MLKEM768` key share goes before the X25519 part.
RFC 10024 admits as much:
the order _"has been reversed"_,
and _"this is due to historical reasons"_ 🫠

</details>

### From Key Agreement to Encapsulation

What would it take to use X-Wing in our notes app?
Have another look at the argument to `sharedSecretFromKeyAgreement(with:)`.
Once you and I have exchanged public keys,
I can call it with yours and you can call it with mine.
We arrive at the same secret without having to trouble one another again.

With a KEM, I call `encapsulate()` on your public key.
I get two things back.

```swift
let recipient = try XWing.PrivateKey.generate()

// Sender
let result = try recipient.publicKey.encapsulate()
let secret = result.sharedSecret          // SymmetricKey
let envelope = result.encapsulated        // 1,120 bytes to send along

// Recipient
let recovered = try recipient.decapsulate(envelope)
assert(secret == recovered)
```

I keep the secret and send you the envelope.
Without those 1,120 bytes you can't recover the secret —
and even with them, how do you know it was me?
Everybody else has your public key too.

If your protocol relies on either party recognizing the other by their key
or on deriving a secret without exchanging another message,
I'd have a cryptographer review the protocol before changing it.

### Sending the Note

What if our notes app already uses [Hybrid Public Key Encryption](https://www.rfc-editor.org/info/rfc9180)
(<abbr title="Hybrid Public Key Encryption">HPKE</abbr>)
in its base mode ("encrypt this for that public key", and nothing more)?
We may be able to change just your key type and the cipher suite.

Why base mode?
CryptoKit requires Diffie-Hellman keys for the authenticated
and pre-shared key variants of HPKE.
Try either with X-Wing and you'll get a compiler error.

Where do you keep your private key?
Having a key in the [Secure Enclave](#keeping-keys) complicates matters.
And if you picked P-384 or P-521 to satisfy a particular requirement,
make sure X-Wing meets it.

And how do I know the public key I got from the server is _yours_?
If the server hands me its own public key instead,
we're back to letting it read my mail.

<details>
<summary>Encrypt and decrypt the note with HPKE and a software key</summary>

Let's assume I've verified that all 1,216 bytes of the public key belong to you.

```swift
let note = Data("Meet me at the usual place.".utf8)
let info = Data("com.example.notes v2".utf8)

// On my device, using your public key
var sender = try HPKE.Sender(
    recipientKey: yourPublicKey,
    ciphersuite: .XWingMLKEM768X25519_SHA256_AES_GCM_256,
    info: info
)
let ciphertext = try sender.seal(note)

// On your device, using your private key
var recipient = try HPKE.Recipient(
    privateKey: recipientKey,
    ciphersuite: .XWingMLKEM768X25519_SHA256_AES_GCM_256,
    info: info,
    encapsulatedKey: sender.encapsulatedKey
)
let plaintext = try recipient.open(ciphertext)
```

You might have spotted an `authenticatedBy:` overload of `HPKE.Sender.init`.
That [authenticates the sender](https://www.rfc-editor.org/rfc/rfc9180.html#section-9.1) to the recipient.
It helps you establish who sent the note.
It won't tell me whose key I got from the server.

</details>

"Meet me at the usual place." takes up 27 bytes in UTF-8.
I encrypted the note twice with HPKE, once with `Curve25519_SHA256_ChachaPoly`
and once with `XWingMLKEM768X25519_SHA256_AES_GCM_256`.
Both times I got 43 bytes of ciphertext.
Excellent news for anyone counting bytes in a push notification payload...
until you add the encapsulated key.
With Curve25519, that's another 32 bytes.
With X-Wing, it's another 1,120.
That's 1,163 bytes to say "Meet me at the usual place."

{% warning %}

Before you throw out the old private key,
how many notes do you still have encrypted to its
[P-256](https://csrc.nist.gov/pubs/sp/800/186/final) or Curve25519 public key?

You'll need that key to open each note and seal it again.
And if last night's backup is already in somebody else's possession,
you're in much the same position as I was with my password.
Change the password.
The same goes for any tokens you kept in those notes.

{% endwarning %}

<details>
<summary>Can the compiler stop me from using a key twice?</summary>

For a handshake where you need the private key just once,
CryptoKit has an awfully Swift-y way of holding you to that.

```swift
do {
    let key = try MLKEM768.OneTimePrivateKey.generate()
    let result = try key.publicKey.encapsulate()

    let secret = try key.decapsulate(result.encapsulated)
    let again = try key.decapsulate(result.encapsulated)
}
```

One process plays both parts here.
`OneTimePrivateKey` is noncopyable and `decapsulate(_:)` (_great name_) consumes it,
so that last line doesn't compile.

```
error: 'key' consumed more than once
```

Apple's sample code says that one-time keys are faster
_"because they skip the extra hardening that long-lived keys require"_.
One thing to watch for:
`OneTimePrivateKey` needs iOS 27 and macOS 27,
a year later than the rest.

</details>

### Keeping Keys

So where can you keep the private key you need to read my note?

Try typing `SecureEnclave.XWingMLKEM768X25519` into Xcode.
(Who am I kidding?
Nobody writes code by hand anymore.)

At any rate, there's no such type.

The enclave supports ML-KEM, but the only classical curve it supports is P-256.
X-Wing needs X25519.

For our notes app, using X-Wing would mean handling a private key
in the app's address space.
Between uses, the app can [save the bytes of your private key in the keychain](https://developer.apple.com/documentation/cryptokit/storing-cryptokit-keys-in-the-keychain)
as a generic password.

Could we use the enclave's ML-KEM key with `HPKE.Recipient` instead?
You won't find standalone ML-KEM in `HPKE.KEM.allCases`.
So we'd have to revisit the protocol.

<details>
<summary>Storing keys in the Secure Enclave and the keychain</summary>

As of iOS 26, the Secure Enclave supports
`SecureEnclave.MLKEM768`, `SecureEnclave.MLKEM1024`,
`SecureEnclave.MLDSA65`, and `SecureEnclave.MLDSA87`.
They take the same `accessControl` and `authenticationContext` parameters
as the P-256 keys that came before.
Omit `accessControl` and the key is available after the first unlock,
on this device only.
If the old key used to put up a Face ID prompt,
you'll have to ask for that protection again.

For keys you generate in software, `seedRepresentation` is the secret itself
(32 bytes for X-Wing and <abbr title="Module-Lattice-Based Digital Signature Algorithm">ML-DSA</abbr>, 64 for ML-KEM).
The `integrityCheckedRepresentation` adds a hash of the public key,
so a private key that no longer matches its public key fails when you load it.

Why a password?
There's no `kSecAttrKeyType` for X-Wing, ML-KEM or ML-DSA.
As with CryptoKit's Curve25519 keys, you serialize the key yourself
and add the data to the keychain with `kSecClassGenericPassword`.

</details>

## MLDSA65

Remember how anybody with your public key could send you a note?
Suppose you'd like some assurance that it came specifically from me.

I could sign it.
But how long do we have before we need to worry about that signature?

[As Cloudflare put it](https://blog.cloudflare.com/project-quantum-leap/),
"authentication could come second,
as long as it was done before anyone could break it."
Thanks to AI, Cloudflare's in rather more of a hurry now.

Say you make an accessory and burn a public key into it at the factory
to verify firmware updates.
How would you distribute a new public key?

In a firmware update, presumably.
Signed with... oh.

If your only means of replacing a key depends on the continued security
of that very key, I'd give some thought to hybrid signatures
while you can still change your mind.
The same question comes up for apps that ship their own key
to verify licenses or updates.

CryptoKit gives us `MLDSA65` and `MLDSA87` for
[<abbr title="Module-Lattice-Based Digital Signature Algorithm">ML-DSA</abbr>](https://csrc.nist.gov/pubs/fips/204/final) signatures.
What's missing is the equivalent of X-Wing.

In [Apple's sample](https://developer.apple.com/documentation/cryptokit/enhancing-your-app-s-privacy-and-security-with-quantum-secure-workflows),
you sign the same message with two different keys
and append one signature to the other.
The verifier checks both.

What happens if I cut the signature in two?

I can't satisfy both checks with half a signature.
But suppose version 1.0 of your app knows only about
[<abbr title="Elliptic Curve Digital Signature Algorithm">ECDSA</abbr>](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm)
and you kept the key around for 2.0.
I've got a perfectly good signature as far as 1.0 is concerned.

[RFC 10073](https://www.rfc-editor.org/info/rfc10073),
published in November 2026,
gets around this by having both keys sign a description of the message
and the pair of algorithms used to sign it.
Take the ECDSA half to version 1.0 and it won't verify against the message.
You still have to verify both halves and reserve both keys for this purpose.

<details>
<summary>What exactly do the two keys sign?</summary>

Here's what goes into the _representative_ that both keys sign
for the ML-DSA-65 and P-256 combination.

- The string `CompositeAlgorithmSignatures2025` (yes, 2025)
- A label identifying the pair of algorithms
- The length of the context, followed by the context, if any
- The [<abbr title="Secure Hash Algorithm">SHA</abbr>-512](https://en.wikipedia.org/wiki/SHA-2) hash of your message

You'll need that label in the second bullet one more time,
for the `context` argument to ML-DSA when you sign and verify.

You can still cut the ECDSA signature out of the pair
and verify it against the representative.
You can do the same with the ML-DSA signature if you supply the label.
Hence the restriction on reusing keys.

</details>

Here's how I wanted that to look in Swift:

```swift
let key = try CompositeMLDSA65P256.PrivateKey()
let signature = try key.signature(for: manifest)

key.publicKey.isValidSignature(signature, for: manifest)  // true
```

You'll need to supply your own `CompositeMLDSA65P256`.
Or you're welcome to [mine](https://github.com/mattt/swift-post-quantum/blob/main/Sources/CompositeSignatures/CompositeMLDSA65P256.swift).
It's about 350 lines of Swift in a single file,
checked against the test vectors in the RFC.

I went with P-256 for the rather prosaic reason
that it's the only classical curve the Secure Enclave supports.
The example above keeps both keys in memory.
If you're accustomed to keeping private keys in the enclave,
use `CompositeMLDSA65P256.SecureEnclavePrivateKey` instead.
It insists that you specify the access control.

<details>
<summary>Other curves and signature sizes</summary>

If you don't need the Secure Enclave, you could go with P-384.
[RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.txt)
lets you pair P-384 with ML-DSA-65 or ML-DSA-87.
[OpenSSH went with ML-DSA-87 on December 5](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94).

For `CompositeMLDSA65P256`,
a signature is 3,309 bytes of ML-DSA-65 followed by P-256 ECDSA in [<abbr title="Distinguished Encoding Rules">DER</abbr>](https://en.wikipedia.org/wiki/X.690#DER_encoding),
whose length varies:
mine came to between 3,379 and 3,381 bytes.
Don't use those bytes as an identifier.
Anyone can turn the ECDSA half of a valid signature
into a different one that's just as valid.

</details>

## What Apple Signs for You

Most of the signatures in an app's lifecycle aren't yours to change.

**Code signing.**
The macOS 27 SDK has two new flags in `CSCommon.h`,
`kSecCSUseClassicalSignature` and `kSecCSUsePostQuantumSignature`,
for choosing a "signature slot" in what the header calls a "dual-signed code object".
The `codesign` man page has new options
for use "when signing with hybrid PQC signatures".
On my Mac, Calculator has just the one:

```terminal
$ codesign -dvvv /System/Applications/Calculator.app
...
Total signatures=1
Chosen signature=1
```

**Passkeys.**
`ASCOSEAlgorithmIdentifier` in AuthenticationServices
has one constant, and it's `ES256`.

**App Attest.**
Nothing in the DeviceCheck headers mentions a post-quantum algorithm.

**iMessage.**
Since iOS 17.4, [PQ3](https://security.apple.com/blog/imessage-pq3/)
has used Kyber, the algorithm that became ML-KEM, to establish a shared secret.
The devices derive a fresh key for each message on their own.
To sign the public encryption keys it registers with Apple
and each message it sends, your device still uses ECDSA with P-256.
Why?
In Apple's words, _"these mechanisms can't be attacked retroactively with future quantum computers"_.

You do get a say on the server.
Which algorithms will you accept when somebody registers a passkey?
How long will you trust a key you've seen attested?

{% info %}

How did we end up with an X-Wing in CryptoKit, anyway?
Before NIST got involved, ML-KEM went by Kyber,
as in the crystals that power lightsabers.
Care to guess what the signature scheme was called?
Dilithium.
One fandom's crystal, and then the other's.
X-Wing commits to the bit.
To turn two shared secrets into one,
X-Wing hashes them together with both X25519 public keys
and a six-byte label.
The label is `\.//^\`, a drawing of the ship.

{% endinfo %}

### Server Certificates

Here's a way to get `X25519MLKEM768` today
and an error from `URLSession` in March.

On December 10,
Apple [changed its root program policy](https://github.com/apple/apple-root-program/blob/main/policy.md#171-ecdsa-p-256-keys-in-ca-certificates).
Starting January 15, 2027, certificate authorities (CAs) in the program
can't use a P-256 key to sign a subscriber certificate or precertificate.
On March 15, Apple will block all <abbr title="Certificate Authority">CA</abbr> certificates in the program
with a P-256 key, for every trust purpose.

Remember the connection to nshipster.com?
On December 14, I made a separate request with `curl`.
Here's the certificate chain Cloudflare sent back.

| Certificate | Public key |
| --- | --- |
| nshipster.com | P-256 |
| Google Trust Services WE1 | P-256 |
| GTS Root R4 | P-384 |

Which of those two P-256 keys do you suppose Apple objects to?
The second one.

WE1 is the intermediate CA that signed my certificate.
Even if I replaced my own key with an RSA key,
I'd be in exactly the same predicament if WE1 signed the replacement.

[Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
makes the same distinction for its March 15 change
to chains anchored in the Chrome Root Store.

And WE1 isn't long for this world, whatever Apple and Chrome do.
[Google Trust Services](https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults)
says it will revoke all of its P-256 intermediates by the same date.

So I've got a few months, I suppose.

As it happens, the certificate I got expires on March 1.
[Cloudflare](https://blog.cloudflare.com/pq-your-domain/)
plans to have replaced the affected certificates it manages at the edge
by _January_ 15, moving both CA and server keys to P-384.
If I pinned the old key in my app and none of my other pins match,
my deadline is whenever Cloudflare gets around to my domain.
Try the replacement chain against a copy of your app from the App Store.

If the key you pinned belongs to a CA, do you still need the pin?
Google's [advice to Android developers](https://blog.google/security/post-quantum-security-on-android/)
is to _"avoid pinning root or intermediate certificates"_.

Incidentally, how many of those three lines of output from `nscurl`
would you expect to change as a consequence of all this?
Quite possibly none.
We changed how the server proves its identity.
We can still agree on a secret in exactly the same way.
And P-384, being an elliptic curve, is every bit as susceptible
to Shor's algorithm as P-256.

## What to Do

Start with `nscurl`.
Go through your API's certificate chain
and check the public key of each intermediate CA and the root CA.
Where you go from there depends on how your app uses cryptography.

| What you have | Who can act | Where to start |
| --- | --- | --- |
| URLSession on iOS 26 or later | You | [Check the host with `nscurl`](#checking-your-work) |
| A connection that picked X25519 | Whoever terminates TLS | [Check supported groups and preferences](#when-you-dont-get-the-hybrid) |
| TLS capped at 1.2 | You | [Find out why and test without the cap](#when-you-dont-get-the-hybrid) |
| Secure Transport | You | [Migrate and preserve your trust checks](#when-you-dont-get-the-hybrid) |
| TLS with a pre-shared key | You and your peer | [Check key generation and delivery](#when-you-dont-get-the-hybrid) |
| HPKE, base mode | You | [Check key storage and policy before switching](#sending-the-note) |
| <abbr title="Elliptic Curve Diffie-Hellman">ECDH</abbr> between two parties | You, with expert help | [Review the protocol](#from-key-agreement-to-encapsulation) |
| Data sealed to an <abbr title="Elliptic Curve">EC</abbr> key | You, with expert help | [Plan for old keys and copies](#sending-the-note) |
| AES-128 | You | [Prefer AES-256 for new keys](#harvest-now-decrypt-later) |
| A long-lived verification key | You and your verifiers | [Plan how to distribute a new key](#mldsa65) |
| Server certificates | You and your provider | [Check the chain and test your pins](#server-certificates) |
| Passkeys | You | [Check which algorithms your server accepts](#what-apple-signs-for-you) |
| App Attest | You | [Check how long your server trusts an attested key](#what-apple-signs-for-you) |
| Code signing, iMessage | Apple | [See what Apple signs for you](#what-apple-signs-for-you) |

---

> Hey Claude, migrate to post-quantum Swift code.
> Make no mistakes.

...

> Wait, Claude.
> What cryptography does my app use in the first place?

---

## swift-post-quantum

Finding every call to `sharedSecretFromKeyAgreement(with:)` is easy enough.

What did I encrypt with the resulting key?
Where did I put the ciphertext?
Did it make it into last night's backup?
I'd have to go through the same checklist for every call
in every app and package.

So I wrote it down for something that doesn't get bored.

[swift-post-quantum](https://github.com/mattt/swift-post-quantum)
is an agent skill that checks Swift code for cryptography
a quantum computer could break.
For each use of cryptography it identifies as vulnerable,
it describes what you'd have to preserve in a migration.
Anything susceptible to harvest now, decrypt later goes to the top of the list.

If you're a Claude Code-r, you can install the skill with `git clone`.

```terminal
$ git clone https://github.com/mattt/swift-post-quantum \
    ~/.claude/skills/swift-post-quantum
```

Ask your agent to "check this app for quantum-vulnerable cryptography".
If all you want is a list of places to look, you can run the scanner directly.

```terminal
$ ~/.claude/skills/swift-post-quantum/scripts/scan.sh path/to/project
```

The repository also doubles as the sample code for this article.
That's where you'll find `CompositeMLDSA65P256.swift`
if you'd like to copy it into your project.
There's no package dependency to add.

I've only tested the skill on macOS 27.0.1.
For anything more involved than swapping algorithms,
the skill reports "needs expert review".
