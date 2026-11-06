# Autobricks DNS Error Codes

DNS owns codes `7151-7200`. The catalog was derived from configuration,
listener, DNS wire-format, upstream, persistent-state, record, and control
socket paths. It is the future classification contract; no runtime code was
changed when this document was created.

| Code | Name | Meaning |
| ---: | --- | --- |
| 7151 | `INVALID_ARGUMENT` | A CLI or control operation argument is invalid. |
| 7152 | `CONFIGURATION_READ_FAILED` | DNS configuration cannot be read. |
| 7153 | `CONFIGURATION_INVALID` | DNS configuration, address, upstream, or record data is invalid. |
| 7154 | `LISTENER_BIND_FAILED` | A configured UDP or TCP DNS listener cannot bind. |
| 7155 | `LISTENER_IO_FAILED` | A listener receive, accept, send, or connection operation failed. |
| 7156 | `REQUEST_INVALID` | A DNS request header, question, name, label, or field is malformed. |
| 7157 | `REQUEST_TOO_LARGE` | A DNS request exceeds the supported size. |
| 7158 | `QUERY_UNSUPPORTED` | The requested DNS operation, class, or type is unsupported. |
| 7159 | `RESPONSE_TOO_LARGE` | A DNS answer cannot fit the permitted response size. |
| 7160 | `RESPONSE_ENCODING_FAILED` | A DNS response or answer cannot be encoded safely. |
| 7161 | `UPSTREAM_EXCHANGE_FAILED` | A query cannot be sent to or received from the configured upstream. |
| 7162 | `UPSTREAM_RESPONSE_INVALID` | An upstream DNS response is malformed or does not match the request. |
| 7163 | `STATE_READ_FAILED` | Persistent DNS state cannot be loaded. |
| 7164 | `STATE_INVALID` | Persistent DNS state is malformed or inconsistent. |
| 7165 | `STATE_WRITE_FAILED` | Persistent DNS state cannot be written atomically. |
| 7166 | `RECORD_CONFLICT` | A record add, update, or delete conflicts with current state. |
| 7167 | `CONTROL_BIND_FAILED` | The local DNS control socket cannot be created. |
| 7168 | `CONTROL_REQUEST_INVALID` | A control frame or request is malformed. |
| 7169 | `CONTROL_EXCHANGE_FAILED` | A control request or response cannot complete. |
| 7170 | `WORKER_FAILED` | A DNS worker terminated or panicked unexpectedly. |
| 7171 | `SHUTDOWN_FAILED` | DNS shutdown did not complete cleanly. |
| 7172-7200 | Reserved | Reserved for DNS. |

Operator logs follow `ERROR [OWNER:CODE] reason=TOKEN key=value ...`.
Connection-scoped errors include the peer address or available UNIX peer
credentials. Classified dependency errors retain their original code.
