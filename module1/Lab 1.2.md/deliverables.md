
# Lab 1.2 – Nginx HTTPS Configuration

## Objective

To enable HTTPS on an Nginx web server using a self-signed TLS certificate and test the connection.

## Work Performed

- Connected to the Ubuntu VM using SSH.
- Installed and configured Nginx.
- Created a custom HTML page.
- Opened ports 22, 80 and 443 in the firewall.
- Generated a self-signed certificate using OpenSSL.
- Configured Nginx to support HTTPS.
- Tested the server using curl and OpenSSL.

## TLS Certificate Details

- **Type:** Self-Signed X.509
- **Subject:** Shwetha , Instasafe Lab
- **Issuer:** Same as subject ( self signed )
- **Validity:** 7 December 2026 – 7 December 2027
- **Public Key:** RSA 2048-bit
- **Signature Algorithm:** SHA256 with RSA

## Testing and Observations

- HTTP request returned `200 OK`.
- HTTPS request also returned `200 OK` when tested using curl -k.
- OpenSSL confirmed a successful TLS 1.3 handshake.
- The cipher suite negotiated was `TLS_AES_256_GCM_SHA384`.
- Certificate verification returned error 18 because the certificate was self-signed.

## Certificate Explanation

A self-signed certificate is generated and signed by the server itself rather than a trusted Certificate Authority (CA). Because of this, clients cannot automatically verify the server's identity.

The `-k` option in curl skips certificate verification and allows the HTTPS connection to continue.

To avoid this warning, the server would need a valid certificate issued by a trusted CA, configured for its domain name.

## Conclusion

Successfully enabled HTTPS on the Nginx server and verified its functionality using curl and OpenSSL. This exercise demonstrated how TLS certificates help establish encrypted connections and authenticate servers.



