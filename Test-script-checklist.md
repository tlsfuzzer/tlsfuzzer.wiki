Tests in TLS are quite complex as there can be multiple interactions between different features enabled or disabled.

This is a list of things that is good to keep in mind when creating a script.

<!-- for ease of reference of the items, please retain the ordering and add items only at the end of the list -->

1. **sanity check** - simple configuration to check if connection with server is working and that server continues to work after all tests are finished
2. **specific alert** - when testing for error conditions, the `ExpectAlert` expects one and specific value for the alert (with one exception, instead of `handshake_failure` it sometimes is OK to send `insufficient_security`); test will fail if the server did not send an alert (with the exception of `close_notify` alert)
3. **renegotiation** - check how feature interacts with renegotiation, does it too need to be advertised in the renegotiated session, can it use different settings in it, can it be omitted? (only for TLS 1.2 and earlier)
4. **resumption** - check how feature interacts with session resumption, does it need to be advertised in the resumed client hello, does the server need to advertise it in resumed session, can it use different settings in resumed session? Can be dropped in resumed session?
   * does the test include SessionID based resumption, ticket based resumption (TLS 1.2) and PSK based resumption (TLS 1.3)?
5. **client certificates** - is the feature related to handling certificates, does the client need to send it too when the server asked for the extension in CertificateRequest (TLS 1.3)?
6. **virtual hosts** - can the behaviour be different for different virtual hosts, either defined by different SNI/server_name or by ALPN? If not explicitly allowed, is the behaviour the same?
7. **undefined codepoints** - can it be used with undefined code points (see for example at signature_algorithms extension), are they ignored by server, what happens if the connection has only undefined (essentially unknown to server) points; use the undefined code points _first_ then place well known – after all if new types are added, they should be more secure than the old types...
8. **disabled codepoints** - are the disabled codepoints not causing issues when they are advertised together with the good codepoints (e.g. MD5 hashes in signature_algorithms, Koblitz curves in supported_groups in TLS 1.3)
9. **duplicated codepoints** - are duplicated entries (items with the same values) allowed for the field, if not, are they rejected? What happens if we send a lot of duplicated, known, but unsupported (or disabled) entries before sending something that the server likes? (check if server does not abort parsing after filling a short list of known values)
   * Note: unless a definition for a particular list does not prohibit duplicated values (like for key_shares or extensions as a whole), duplicated values are _allowed_
10. **invalid combinations** - check if a different codepoint can't be used in place of a correct one, like a RSA signature with a RSA certificate but advertised as an ECDSA signature, or a `ecdsa_secp521r1_sha512` signature with a secp256r1 certificate in TLSv1.3 (to verify that the peer checks the whole value and does not short-circuit some checks)
11. **large lists** - check if the server will process a list that is of maximum size but is otherwise well-formed (check if server does not have inherent limits for processing)
    * specifically when the only defined (expected to be supported) values are the very last ones in the list
12. **empty values** - a lot of arrays in TLS have minimal length greater than zero, check if such empty values are rejected
13. **PRF interaction** - for features that depend on master secret calculation, do they work as expected with ciphers that use "protocol default PRF" (TLS 1.1 ciphers in TLS 1.2), SHA-256 or SHA-384 as PRF?
14. **padded/truncated lengths** - check if values like extension payloads or array elements are not accepted when they have less data than expected or more data than they should (i.e. mismatch between different length fields)
15. **padded/truncated data** - for fields like signatures or finished values, the data needs to be of very specific size, check if it is padded or truncated (either left or right, both for padding and truncation, and completely omitted, length included), it is rejected
16. **impossible lengths** - for lists of same sized items, some sizes are impossible, like odd lengths for CH cipher list or `signature_algorithms` list of schemes, check if this kind of values are rejected (including one-byte payload)
17. **HRR interation** - if the extension is sent in ClientHello and affects TLS 1.3 sessions, verify that a modified version of it in 2nd ClientHello is detected (and likely rejected) and the same checks are being performed on it
    * also check if adding it in 2nd CH or dropping it in 2nd CH is detected
18. **TLS 1.3 padding** - if the extension is related to handling records, how does it interact with TLS 1.3 record layer padding? do the limits apply to padding or not?
19. **0-RTT** - does it impact handling of early_data messages?
20. **version confusion** - do values or messages valid in one version are rejected in another? (e.g. `rsa_pkcs1_sha224` signatures rejected in TLS 1.3 or KeyUpdate message rejected in TLS 1.2)
21. **documentation** - does the script describe (in _printed_ messages) what is the general purpose of the script?
22. **version** - does the script report the version of the performed tests? (this should be a monotonic value increased with every change to the test scenarios)
23. **protocol version/protocol type** - is the scenario applicable to other versions of TLS? is it applicable to DTLS? (no support for DTLS though: [#55](https://github.com/tomato42/tlsfuzzer/issues/55))
24. **interaction with other extensions** - is the scenario also application dependant or interacts with other extensions?
    1. `extended_master_secret` - is the scenario interacting with derived secrets of keys?
    2. `encrypt_then_mac` (EtM) - is the scenario interacting with record layer? record sizes? ciphers?
25. **renegotiation and resumption** - how does the extension behave when the renegotiation and resumption is combined, especially when the resumed session had the status of extension different than the session in which the renegotiation happens. See also 3. and 4. (no support for such test cases, see [#591](https://github.com/tomato42/tlsfuzzer/issues/591))
26. **invalid extension for message** - RFC 8446 Section 4.2 states that recognised extensions in unexpected messages (like `cookie` in CertificateRequest) must be rejected with `illegal_parameter`. Verify that this is the case.
27. **uncommon/different formats** - are values in different formats actually rejected or handled correctly? For example, in ECDSA and ECDH the public key can be represented in multiple different formats (uncompressed, compressed, raw, hybrid): are they handled correctly? In ECDSA the signature has alternative formats too.