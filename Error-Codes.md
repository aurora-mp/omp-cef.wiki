# Error Codes

## Initialization result

```pawn
enum E_CEF_INIT_REASON
{
    CEF_INIT_OK = 0,
    CEF_INIT_TIMEOUT,
    CEF_INIT_VERSION_MISMATCH,
    CEF_INIT_IP_MISMATCH,
    CEF_INIT_HANDSHAKE_FAILED,
    CEF_INIT_UNKNOWN
};
```

| Code | Meaning | Typical cause |
|---|---|---|
| `CEF_INIT_OK` | Initialization succeeded. | CEF client is connected and ready. |
| `CEF_INIT_TIMEOUT` | Handshake timeout. | Client plugin missing, blocked, or CEF UDP unreachable. |
| `CEF_INIT_VERSION_MISMATCH` | Client/server mismatch. | Client files or server plugin outdated. |
| `CEF_INIT_IP_MISMATCH` | Endpoint mismatch. | Network mismatch/spoofed packet/proxy issue. |
| `CEF_INIT_HANDSHAKE_FAILED` | Secure handshake failed. | Invalid cookie/key exchange/state. |
| `CEF_INIT_UNKNOWN` | Unclassified failure. | Check logs. |

## Browser creation status

```pawn
enum E_CEF_CREATE_STATUS
{
    SUCCESS,
    ERROR_GENERIC,
    ERROR_ID_ALREADY_IN_USE
};
```

| Code | Meaning | Fix |
|---|---|---|
| `SUCCESS` | Browser created. | None. |
| `ERROR_GENERIC` | Creation failed. | Check client logs, URL, CEF state. |
| `ERROR_ID_ALREADY_IN_USE` | Browser ID already exists. | Use a different ID or destroy previous browser first. |
