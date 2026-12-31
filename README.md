# Vouch Protocol Swift SDK (VouchCore)

Vouch Protocol: verifiable identity and signed permissions for AI agents, MCP tools and robots. See which agent did what, and who allowed it. An open standard with one core and SDKs for Python, TypeScript, Go, Rust, C++, .NET, Java and Swift.

This is the Swift SDK for iPhone and Mac apps. It runs on the same Rust core as every other SDK, so a credential signed here is read the same way everywhere. Apache-2.0.

## Install

In your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/vouch-protocol/vouch-swift.git", from: "5.0.0"),
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "VouchCore", package: "vouch-swift"),
    ]),
]
```

Or in Xcode: File > Add Package Dependencies, then paste
`https://github.com/vouch-protocol/vouch-swift.git`.

You do not need the Rust tools. The core comes ready-built for iPhone, the iPhone simulator and Mac.

## Start here

This signs an action, checks it, gives a helper a permission, and guards a call.

```swift
import Foundation
import VouchCore

// Sign one action.
let boss = try AgentIdentity.create()
let credential = try boss.sign(action: "read_customer", target: "crm", resource: "customers/7")

// Verify it.
print(try boss.verify(credential))  // true

// Delegate: the helper may read customers for you.
let helper = try AgentIdentity.create()
let grant = try boss.delegate(to: helper.did, action: "read_customer", target: "crm", resource: "customers")
let asked = try helper.sign(
    action: "read_customer", target: "crm", resource: "customers/7",
    options: SignOptions(parentCredential: grant))

// Guard: the closure runs only when the call is allowed. Both sign with two
// proofs, Ed25519 and ML-DSA. A did:key names only the Ed25519 key, so the
// rules pin each ML-DSA key with trustKey.
let gate = try Guard(
    Rules(target: "crm", trustedRoot: boss.did)
        .trustKey(boss).trustKey(helper)
        .allow("read_customer", resource: "customers/**"))
let row = try gate.run(asked, Call("read_customer", "customers/7")) { "customer 7" }
print(row)  // customer 7
```

A refusal throws a `RefusedError`. Its `help` says what the caller can do next.

## Learn more

- [Everything the Swift SDK does](https://github.com/vouch-protocol/vouch/tree/main/sdks/swift), with examples
- [Swift reference](https://vouch-protocol.org/reference/sdks/)
- [Vouch Protocol](https://vouch-protocol.org)

## Where the code lives

This repository is a copy of `sdks/swift` in the [main Vouch Protocol repository](https://github.com/vouch-protocol/vouch), because Swift Package Manager needs `Package.swift` at the top of a repository. Please open issues and pull requests there. All the tests run there before each release.
