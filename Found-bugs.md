Some of the bugs that were found or for which convenient reproducers were created with tlsfuzzer.

# Security issues
* Small subgroup attacks on NSS: [CVE-2016-8635](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2016-8635)
* Segmentation fault in GnuTLS caused by parsing `status_request` extension with non-empty responder-id's [CVE-2017-7507](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2017-7507)
* Double free in GnuTLS caused by invalid message flow: [CVE-2019-3836](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2019-3836), [GnuTLS bug #704](https://gitlab.com/gnutls/gnutls/issues/704)
* NSS won't set a downgrade sentinel for connections that negotiate TLS 1.0 or TLS 1.1 [Mozilla Bug #1513586](https://bugzilla.mozilla.org/show_bug.cgi?id=1513586)

# Session resumption issues
* GnuTLS ignores advertised ciphers in ClientHello that resumes a session [GnuTLS bug #657](https://gitlab.com/gnutls/gnutls/issues/657)
* NSS does not properly abort when the ClientHello resumes a mismatched session [NSS bug #1515385](https://bugzilla.mozilla.org/show_bug.cgi?id=1515385)

# Renegotiation issues
* OpenSSL uses first ClientHello to decide if to send `ec_point_formats` during renegotiation [OpenSSL bug #14875](https://github.com/openssl/openssl/issues/14875)

# Interoperability issues
* Selecting x25519 by default for ECDHE in case client does not include supported_groups extension: [OpenSSL Bug #2219](https://github.com/openssl/openssl/issues/2219), [NSS Bug #1330612](https://bugzilla.mozilla.org/show_bug.cgi?id=1330612)
* GnuTLS does not allow maximum padding with large data payload [GnuTLS Bug #811](https://gitlab.com/gnutls/gnutls/issues/811)
* NSS does not allow maximum padding with large data payload with *_CBC_SHA384 ciphers [MZBZ#1580286](https://bugzilla.mozilla.org/show_bug.cgi?id=1580286)

# State machine issues
* handling multiplexed Application Data and Handshake messages during renegotiation: [OpenSSL Bug #3712](https://rt.openssl.org/Ticket/Display.html?id=3712&user=guest&pass=guest), [GnuTLS Bug #39](https://gitlab.com/gnutls/gnutls/issues/39), [Mozilla Bug #1208474](https://bugzilla.mozilla.org/show_bug.cgi?id=1208474)

# Message parser issues
* handling big Client Hello messages [OpenSSL Bug #4063](https://rt.openssl.org/Ticket/Display.html?id=4063&user=guest&pass=guest), [OpenSSL Bug#8293](https://github.com/openssl/openssl/issues/8293), [Mozilla Bug #1530753](https://bugzilla.mozilla.org/show_bug.cgi?id=1530753)
* handling malformed Client Hello (extensions.length, message length) [OpenSSL Bug #4069](https://rt.openssl.org/Ticket/Display.html?id=4069&user=guest&pass=guest), [GnuTLS Bug #40](https://gitlab.com/gnutls/gnutls/issues/40)
* handling malformed Client Hello (client_version) [GnuTLS Bug #42](https://gitlab.com/gnutls/gnutls/issues/42)
* handling malformed Client Hello (session_id) [Mozilla Bug #1212915](https://bugzilla.mozilla.org/show_bug.cgi?id=1212915), [OpenSSL Bug #4080](https://rt.openssl.org/Ticket/Display.html?id=4080&user=guest&pass=guest)
* handling malformed Client Hello (compression) [OpenSSL Bug 7940](https://github.com/openssl/openssl/issues/7940), [GnuTLS bug #659](https://gitlab.com/gnutls/gnutls/issues/659)
* handling malformed Client Key Exchange (Handshake.length) [Mozilla Bug #1210782](https://bugzilla.mozilla.org/show_bug.cgi?id=1210782)
* handling malformed Client Key Exchange (invalid encrypted premaster secret) [OpenSSL Bug #4623](http://rt.openssl.org/Ticket/Display.html?id=4623&user=guest&pass=guest)
* handling malformed Client Key Exchange (DHE key exchange) [OpenSSL Bug #4511](https://rt.openssl.org/Ticket/Display.html?id=4511&user=guest&pass=guest), [GnuTLS Bug #84](https://gitlab.com/gnutls/gnutls/issues/84), [Mozilla Bug #1264963](https://bugzilla.mozilla.org/show_bug.cgi?id=1264963)
* handling malformed Client Key Exchange (ECDHE key exchange) [OpenSSL Bug #4610](https://rt.openssl.org/Ticket/Display.html?id=4610&user=guest&pass=guest)
* GnuTLS doesn't parse full list of extensions in Client Hello [GnuTLS Bug #84](https://gitlab.com/gnutls/gnutls/issues/84)
* OpenSSL doesn't verify legacy_version in Client Hello [OpenSSL#6600](https://github.com/openssl/openssl/issues/6600)
* NSS doesn't correctly handle empty Alert messages [NSS #1471656](https://bugzilla.mozilla.org/show_bug.cgi?id=1471656)
* OpenSSL doesn't send expected alerts for too small ciphertext records in some situations [OpenSSL#10093](https://github.com/openssl/openssl/pull/10093) (not a security issue as the rejection is based completely on their length)
* GnuTLS doesn't handle incorrect signatures and invalid values in CertificateVerify with ECDSA certificates [GnuTLS bug #848](https://gitlab.com/gnutls/gnutls/issues/848)

# Extension handling issues
* OpenSSL does not correctly parse or verify server_name extension [OpenSSL Bug #1771](https://github.com/openssl/openssl/issues/1771)
* NSS does not comply with RFC 7919 MUST requirement with regards to mismatch between supported FFDHE groups [NSS Bug #1330618](https://bugzilla.mozilla.org/show_bug.cgi?id=1330618)
* NSS does not handle malformed ALPN extensions correctly [NSS Bug #1330615](https://bugzilla.mozilla.org/show_bug.cgi?id=1330615)
* GnuTLS does not handle only unrecognised groups in supported_groups extension [GnuTLS bug #537](https://gitlab.com/gnutls/gnutls/issues/537)
* NSS does not handle long lists in signature_algorithms correctly [NSS bug#1481873](https://bugzilla.mozilla.org/show_bug.cgi?id=1481873)
* GnuTLS does not handle long lists in signature_algorithms correctly [GnuTLS bug #555](https://gitlab.com/gnutls/gnutls/issues/555)
* OpenSSL incorrectly handles unassigned (custom) extensions [OpenSSL Bug #7747](https://github.com/openssl/openssl/issues/7747)
* NSS and GnuTLS handle record_size_limit extension incorrectly [Mozilla Bug 1520459](https://bugzilla.mozilla.org/show_bug.cgi?id=1520459) and [GnuTLS#676](https://gitlab.com/gnutls/gnutls/issues/676)
* OpenSSL handles extended_master_secret extension with renegotiation incorrectly [OpenSSL Bug #9754](https://github.com/openssl/openssl/issues/9754)
* OpenSSL does not allow changing negotiated ALPN protocol in renegotiation [OpenSSL bug #2767](https://github.com/openssl/openssl/issues/2767)
* OpenSSL does not send an alert when there is a mismatch between protocols supported by client and server [OpenSSL bug #2708](https://github.com/openssl/openssl/issues/2708)
* OpenSSL sends wrong alert on resuming a session while dropping the Extended Master Secret extension. [OpenSSL bug#9791](https://github.com/openssl/openssl/issues/9791)
* GnuTLS accepts both renegotiation_info and SCSV at once [GnuTLS bug#828](https://gitlab.com/gnutls/gnutls/issues/828)
* NSS is inconsistent in how it handles non-empty renegotiation_info [MZBZ#1600659](https://bugzilla.mozilla.org/show_bug.cgi?id=1600659)

# TLS 1.3 issues
* CCS sending in HRR handshake sent at wrong time [GnuTLS Bug #469](https://gitlab.com/gnutls/gnutls/issues/469)
* server sends Alerts encrypted with handshake keys after it sent Finished message [GnuTLS Bug #481](https://gitlab.com/gnutls/gnutls/issues/481)
* incorrect handling of malformed Finished messages [NSS Bug #1472747](https://bugzilla.mozilla.org/show_bug.cgi?id=1472747), [OpenSSL Bug #6631](https://github.com/openssl/openssl/issues/6631)
* 0-RTT Client Hello intolerance [OpenSSL Bug #6647](https://github.com/openssl/openssl/issues/6647), [NSS Bug #1471967](https://bugzilla.mozilla.org/show_bug.cgi?id=1471967), [GnuTLS Bug #512](https://gitlab.com/gnutls/gnutls/issues/512)
* accepting early data after 2nd Client Hello in 0-RTT [OpenSSL bug #6734](https://github.com/openssl/openssl/issues/6734)
* NSS does not abort connection when the signature_algorithms extension has rsa-pss schemes missing [NSS bug #1482386](https://bugzilla.mozilla.org/show_bug.cgi?id=1482386)
* NSS does not correctly handle `legacy_version` field in ClientHello messages [NSS bug #1490006](https://bugzilla.mozilla.org/show_bug.cgi?id=1490006)
* GnuTLS servers respond with an incorrect error value when a client tries to send a CertificateVerify message signed with RSA PKCS1 signatures (which must be refused by spec) [GnuTLS issue #682](https://gitlab.com/gnutls/gnutls/issues/682)
* Incorrect handling of fragmented handshake protocol messages post-handshake [OpenSSL Bug #8189](https://github.com/openssl/openssl/issues/8189), [GnuTLS issue #699](https://gitlab.com/gnutls/gnutls/issues/699), [NSS Bug #1526354](https://bugzilla.mozilla.org/show_bug.cgi?id=1526354)
* Incorrect alerts sent by NSS for signature algorithms forbidden in TLS 1.3 [NSS bug #1535630](https://bugzilla.mozilla.org/show_bug.cgi?id=1535630)
* NSS does not reject malformed FFDHE key shares in TLS 1.3 [NSS bug #1554760](https://bugzilla.mozilla.org/show_bug.cgi?id=1554760), similar issue in GnuTLS: [gnutls/gnutls#907](https://gitlab.com/gnutls/gnutls/issues/907), and similar one in OpenSSL: [openssl/openssl#10843](https://github.com/openssl/openssl/issues/10843)
* OpenSSL does handles client that sends CertificateVerify signed with disabled signature algorithm incorrectly [OpenSSL bug #8443](https://github.com/openssl/openssl/issues/8443)
* OpenSSL supports groups that have been deprecated for use in TLS 1.3 [OpenSSL bug #8369](https://github.com/openssl/openssl/issues/8369)
* OpenSSL sends malformed status_request extension in CertificateRequest [OpenSSL bug #9767](https://github.com/openssl/openssl/issues/9767)
* OpenSSL server will send the cookie extension in CertificateRequest [OpenSSL bug #10413](https://github.com/openssl/openssl/issues/10413)
* bad interaction between PHA and KeyUpdate in NSS (with connection being dropped) [NSS bug #1601402](https://bugzilla.mozilla.org/show_bug.cgi?id=1601402)
* GnuTLS does not detect duplicated key share entries in Client Hello [gnutls/gnutls#907](https://gitlab.com/gnutls/gnutls/issues/907), [gnutls/gnutls#908](https://gitlab.com/gnutls/gnutls/issues/908), same for OpenSSL: [openssl/openssl#10844](https://github.com/openssl/openssl/issues/10844)
* NSS and GnuTLS do not correctly handle encrypted TLS 1.3 records that are all padding (the payload is all zero, including content_type byte_: [NSS bug #1662515](https://bugzilla.mozilla.org/show_bug.cgi?id=1662515), [GnuTLS bug #1082](https://gitlab.com/gnutls/gnutls/-/issues/1082)
* NSS and GnuTLS don't reject CCS messages after handshake in RFC described way [NSS bug #1507179](https://bugzilla.mozilla.org/show_bug.cgi?id=1507179), [GnuTLS bug #618](https://gitlab.com/gnutls/gnutls/-/issues/618)
* OpenSSL zlib-compressed certificates aren't interoperable [openssl/openssl#19520](https://github.com/openssl/openssl/issues/19520)
* OpenSSL misinterprets compress_certificate values as single-octet-wide [openssl/openssl#19600](https://github.com/openssl/openssl/pull/19600)
* GnuTLS accepts unsolicited CompressedCertificate when compression and/or specific algorithm aren't enabled [GnuTLS bug #1440](https://gitlab.com/gnutls/gnutls/-/issues/1440)
* GnuTLS discards malformed CCS in TLS 1.3 without an alert [GnuTLS bug #1788](https://gitlab.com/gnutls/gnutls/-/issues/1788)

# Protocol handling issues
* OpenSSL can't handle record-layer split GET requests [OpenSSL bug #8188](https://github.com/openssl/openssl/issues/8188)

# Compressed Certificate issues
* Openssl bad_certificate instead of illegal_parameter alert in compressed certificate [OpenSSL bug #25469](https://github.com/openssl/openssl/issues/25469)
* Openssl unexpected close of connection with compressed certificate [OpenSSL bug #25470](https://github.com/openssl/openssl/issues/25470)
* Openssl bad_certificate instead of decode_error alert in compressed certificate [OpenSSL bug #25471](https://github.com/openssl/openssl/issues/25471)
* Openssl unexpected close of connection with compressed certificate in s390x [OpenSSL bug #25473](https://github.com/openssl/openssl/issues/25473)
* GnuTLS bad_certificate instead of decode_error alert in compressed certificate [GnuTLS bug #1584](https://gitlab.com/gnutls/gnutls/-/issues/1584)
* bad_certificate instead of illegal_parameter alert in compressed certificate [GnuTLS bug #1585](https://gitlab.com/gnutls/gnutls/-/issues/1585)
* GnuTLS padded compressed certificate extension doesn't throw an error [GnuTLS bug #1586](https://gitlab.com/gnutls/gnutls/-/issues/1586)

# Could not categorize, please do
* GnuTLS processes two KeyUpdates in one record [GnuTLS bug #1789](https://gitlab.com/gnutls/gnutls/-/issues/1789)

# Generic searches
Search upstream bug trackers for mentions of tlsfuzzer:
* [gnutls](https://gitlab.com/gnutls/gnutls/issues?scope=all&utf8=%E2%9C%93&state=all&search=tlsfuzzer)
* [openssl](https://github.com/openssl/openssl/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3A%28open%7Cclosed%29+tlsfuzzer)
* [nss](https://bugzilla.mozilla.org/buglist.cgi?o1=substring&v1=tlsfuzzer&f1=longdesc&resolution=---&resolution=FIXED&resolution=INVALID&resolution=WONTFIX&resolution=INACTIVE&resolution=DUPLICATE&resolution=WORKSFORME&resolution=INCOMPLETE&resolution=SUPPORT&resolution=EXPIRED&resolution=MOVED&query_format=advanced&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&bug_status=RESOLVED&bug_status=VERIFIED&bug_status=CLOSED&component=Libraries&product=NSS)