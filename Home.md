# Electorrent

Welcome to the Electorrent wiki

## Common problems

### Using TLS with Let's Encrypt
Node.js has it's own baked in list of certificate authorities and does not include some of the more popular public CAs. The solution is to use the contents of `fullchain.pem` rather than just `cert.pem`. This will provide Electorrent with the full certificate chain.