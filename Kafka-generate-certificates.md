```bash
set -e

# refer to https://docs.confluent.io/platform/current/security/security_tutorial.html#generating-keys-certs

export VALIDITY=9999
export PASS=changeit
export TMPDIR=certtmp

mkdir -p $TMPDIR

pushd $TMPDIR

#1 Create private key and cert into a keystore
# keytool -keystore kafka.server.keystore.jks -alias localhost -keyalg RSA -validity {validity} -genkey -storepass {keystore-pass} -keypass {key-pass} -dname {distinguished-name} -ext SAN=DNS:{hostname}
keytool -keystore kafka.server.keystore.jks -alias localhost -keyalg RSA -validity $VALIDITY -genkey -storepass $PASS -keypass $PASS -dname "cn=JSON Export Local, ou=Message Converter, o=Global Relay Communications Inc., l=London, c=UK"

# Check the generated cert
keytool -list -v -keystore kafka.server.keystore.jks -storepass $PASS

#2 Create CA cert
openssl req -new -newkey rsa:4096 -x509 -keyout ca-key -out ca-cert -days $VALIDITY -subj "/C=UK/L=London/O=Global Relay Communications Inc./OU=Message Converter/CN=Localhost Root CA" -nodes


#3 Add generated CA to client and broker truststore
keytool -keystore kafka.server.truststore.jks -alias CARoot -importcert -file ca-cert -keypass $PASS -storepass $PASS -noprompt
keytool -keystore kafka.client.truststore.jks -alias CARoot -importcert -file ca-cert -keypass $PASS -storepass $PASS -noprompt

#4  Export the certificate from the keystore for signing.
keytool -keystore kafka.server.keystore.jks -certreq -file cert-file -alias localhost -ext san=dns:broker.local -keypass $PASS -storepass $PASS

#5. Sign the certificate, allow from both localhost and broker.local an any dns required.
openssl x509 -req -CA ca-cert -CAkey ca-key -in cert-file -out cert-signed -days $VALIDITY -CAcreateserial -passin pass:$PASS -req -extfile <(printf "subjectAltName=DNS:localhost,DNS:broker.local,DNS:schema-registry.local")

#6 import both the CA cert and signed certificate into the broker keystore
keytool -keystore kafka.server.keystore.jks -alias CARoot -importcert -file ca-cert -keypass $PASS -storepass $PASS -noprompt
keytool -keystore kafka.server.keystore.jks -alias localhost -importcert -file cert-signed -keypass $PASS -storepass $PASS -noprompt

mv *.jks ../

popd

# check the final cert again. make sure subject alt names are present
keytool -list -v -keystore kafka.server.keystore.jks -storepass $PASS
#keytool -list -v -keystore kafka.server.truststore.jks -storepass $PASS
#keytool -list -v -keystore kafka.client.truststore.jks -storepass $PASS

mv kafka.server.truststore.jks kafka-truststore.jks
mv kafka.server.keystore.jks kafka-keystore.jks

rm -rf $TMPDIR
```