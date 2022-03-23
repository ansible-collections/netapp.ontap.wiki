
## Connection refused

```
NetApp API failed. Reason - Unable to connect:(ConnectionRefusedError(111, ‘Connection refused’),)
```

By default ZAPI is using http.  But recent versions of ONTAP disable http by default.

The recommended solution is to use `https: true`.  You need a valid certificate, or you can disable certificate validation with `validate_certs: false`.
You can also enable http in ONTAP.  But we need https for REST.

**Caution:** disabling certificate validation is a security risk.