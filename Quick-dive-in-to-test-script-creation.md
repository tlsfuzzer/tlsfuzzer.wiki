1. **TLS structure**
   For fuzzing it is important to know the structure of TLS messages
   1. TLS presentation language:
      https://tools.ietf.org/html/rfc5246#section-4
      * network order - big endian
      * both [type-length-value](https://en.wikipedia.org/wiki/Type-length-value) and length-value elements
      * binary (algorithms represented by IDs, not names, ALPN being an exception), definitions:
        * https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml
        * https://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml
        * https://www.iana.org/assignments/comp-meth-ids/comp-meth-ids.xhtml#comp-meth-ids-2
      * strict length checking
   2. TLS layers
      * record layer https://tools.ietf.org/html/rfc5246#section-6.2
        * encrypted in TLS 1.3 https://tools.ietf.org/html/draft-ietf-tls-tls13-28#page-83
      * handshake protocol https://tools.ietf.org/html/rfc5246#section-7.4
      * alert protocol https://tools.ietf.org/html/rfc5246#section-7.2
      * change cipher spec protocol https://tools.ietf.org/html/rfc5246#section-7.1
      * application data (only one allowed 0-length records) https://tools.ietf.org/html/rfc5246#section-10
      * fragmentation https://tools.ietf.org/html/rfc5246#section-6.2.1
   3. Messages
      * ClientHello
        https://tools.ietf.org/html/rfc5246#page-41
      * ServerHello
        https://tools.ietf.org/html/rfc5246#page-42
      * Alert
        https://tools.ietf.org/html/rfc5246#page-29
2. Handshake
   1. Regular TLS 1.2 handshake
      * https://tools.ietf.org/html/rfc5246#page-36
   2. Regular TLS 1.3 handshake
      * https://tools.ietf.org/html/draft-ietf-tls-tls13-28#page-19
3. Annotated TLS 1.3 specification
   1. [TLS 1.3 draft 28](https://github.com/tomato42/tls13-spec/blob/notes/draft-ietf-tls-tls13.md)