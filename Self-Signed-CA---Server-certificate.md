```bash
export KEYSTORE_PASSWORD=changeit
export CERT_EXPIRY_DAYS=9999
export CERT_CN=localhost
export TRUSTSTORE_FILE=kafka-truststore.jks
export KEYSTORE_FILE=kafka-keystore.jks
export CERT_ALIAS=kafka
```

* Generate own private Certificate Authority (CA)

```bash
openssl req -new -newkey rsa:4096 -days $CERT_EXPIRY_DAYS -x509 \
    -subj "/C=UK/L=London/O=My Company/OU=My Team/CN=Localhost Root CA" \
    -keyout ca-key \
    -out ca-cert \
    -nodes
```

* Generate kafka broker certificate and store it in the keystore

```bash
keytool -genkey \
    -storepass $KEYSTORE_PASSWORD \
    -keystore $KEYSTORE_FILE \
    -alias $CERT_ALIAS \
    -validity $CERT_EXPIRY_DAYS \
    -dname "cn=$CERT_CN, ou=My Team, o=My Company, c=UK"
```

* Create Certificate signed request (CSR) for the kafka broker cert

```bash
keytool -keystore $KEYSTORE_FILE \
    -alias $CERT_ALIAS \
    -certreq \
    -file cert-file \
    -storepass $KEYSTORE_PASSWORD
```

* Get CSR Signed with the CA

```bash
openssl x509 -req \
    -CA ca-cert \
    -CAkey ca-key \
    -in cert-file \
    -out cert-file-signed \
    -days $CERT_EXPIRY_DAYS \
    -CAcreateserial \
    -passin pass:$KEYSTORE_PASSWORD   
```

* Import CA certificate into the kafka broker keystore

```bash
keytool -keystore $KEYSTORE_FILE \
    -alias CARoot \
    -import \
    -file ca-cert \
    -storepass $KEYSTORE_PASSWORD \
    -noprompt
```

* Import Signed CSR into the kafka broker keystore

```bash
keytool -keystore $KEYSTORE_FILE \
    -alias $CERT_ALIAS \
    -import -file cert-file-signed \
    -storepass $KEYSTORE_PASSWORD \
    -noprompt
```

* Import CA certificate In TrustStore

```bash
keytool -keystore $TRUSTSTORE_FILE \
    -alias CARoot \
    -import \
    -file ca-cert \
    -storepass $KEYSTORE_PASSWORD \
    -noprompt
```

* Verify keystore, truststore

```bash
keytool -list -v -keystore $TRUSTSTORE_FILE -storepass $KEYSTORE_PASSWORD
keytool -list -v -keystore $KEYSTORE_FILE -storepass $KEYSTORE_PASSWORD
```

## Summary

Now I have `$TRUSTSTORE_FILE`, `$KEYSTORE_FILE` that I can. Also CA's `ca-key` `ca-cert` that I can re-used if needed to sign more stuff.

## Reference

Thanks goes to:
* https://medium.com/jinternals/kafka-ssl-setup-with-self-signed-certificate-part-1-c2679a57e16c