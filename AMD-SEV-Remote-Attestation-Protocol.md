Status: **proposed**

## Summary

A tenant may choose to deploy their workload into an AMD SEV-based Enarx Keep.
This document describes a client-server protocol to allow a tenant to perform
attestation with a remote AMD SEV Enarx Keep.

## Goal

This protocol allows a tenant to:

1. Verify the platform certificate chain belonging to the remote host where
the Enarx Keep is constructed
1. Establish a secure channel with the AMD Secure Processor (AMD SP) on the
remote host
1. Compare its own measurement of the guest's initial state with the AMD SP's
measurement from the untrusted host
1. Safely deliver its workload to the AMD SP

## Theory of Operation

This protocol maps the regular SEV launch procedure onto a simple client-server
model (client sends request to server; server sends its response to client).
In fact, the message formats are comprised of data structures defined in the
AMD SEV specification.

It is a short, serialized exchange. More importantly, however, it is meant to
be an “atomic” transaction. What this means is that the client and the backend
complete attestation successfully in this exchange or they don’t. There are no
“in-between” end conditions. Therefore, neither party should have any
expectation of “retrying” a previous step. It is always forward progress or
none at all. As the orchestrator, it is the Keep Manager’s responsibility to
know if the keep becomes defunct during attestation, launch, or normal
operation. It is expected that the Keep Manager will inform the client of an
appropriate error condition and tear down the defunct Keep if necessary.

A complete demonstration of this protocol in action is described in a Message
Sequence Diagram later on.

## Message Formats

The data structures defined in the SEV specification form the substrate for this
protocol. As a result, message payloads are binary structures. However, each
message will contain a header that identifies the message type and the payload
length. This will allow entities on both ends of this protocol to unambiguously
deserialize the payload contents into the correct structure.

The MIME-types for messages in this protocol will adhere to the MIME-type
convention, and will be arranged like so:

```
application/vnd.enarx.att.sev; msg=$MESSAGE
```

where `$MESSAGE` is the message type described in the corresponding message
formats below.

General structure of a packet for a message:

```
       1 byte         `MIME-type length` bytes        4 bytes       `payload length` bytes  
 ------------------ --------------------------- ------------------ ------------------------
| MIME-type length |          MIME-type        |  payload length  |     message payload    |
 ------------------ --------------------------- ------------------ ------------------------
 {                   HEADER                   }
```

### Certificate Chain

**MIME type**: certificate-chain

| bytes    | content         |
| -------- | --------------- |
| 2        | ask size        |
| ask size | ask certificate |
| 2        | ark size        |
| ark size | ark certificate |
| 2        | pdh size        |
| pdh size | pdh certificate |
| 2        | pek size        |
| pek size | pek certificate |
| 2        | oca size        |
| oca size | oca certificate |
| 2        | cek size        |
| cek size | cek certificate |

### Launch Start

**MIME type**: launch-start

| bytes    | content         |
| -------- | --------------- |
| 2        | policy flags    |
| 1        | version major   |
| 1        | version minor   |
| 2        | pdh size        |
| pdh size | pdh certificate |
| 16       | nonce           |
| 32       | wrap_tk         |
| 16       | wrap_iv         |
| 32       | wrap_mac        |
| 32       | policy_mac      |

### Measurement

**MIME type**: measurement

| bytes | content       |
| ----- | ------------- |
| 1     | version major |
| 1     | version minor |
| 1     | build         |
| 32    | measurement   |
| 16    | nonce         |

### Secret

**MIME type**: secret

| bytes | content                           |
| ----------------- | --------------------- |
| 4                 | header flags          |
| 16                | initialization vector |
| 32                | mac                   |
| 8                 | ciphertext length     |
| ciphertext length | ciphertext            |

## Message Sequence Diagram

![message sequence diagram](./images/amd-sev-remote-attestation.svg)

## Changelog

v3:
* Update header to _not_ depend on a nul-terminated c-string-alike
* Reduce payload length field in header to 4 bytes

v2:

* Only allow for 1 secret packet to be sent (changed from accommodating
potentially many secrets)
* Add a message header to describe a packet's MIME type & the payload
length
* Disambiguate term "peer" -- it represented both the Keep Manager and
the tenant (by proxy)
