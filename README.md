# signed-session

A tiny, zero-dependency signed-session module. A token is `<payload>.<hmac>`,
where the payload is `<user>|<scope>|<expiresAtEpochMs>`. `verifySession` is the
security boundary: it rejects tampering, expiry, wrong scope, and malformed input.

## Run

```
node --test        # runs the session boundary tests
```

Node 18+, nothing to install.
