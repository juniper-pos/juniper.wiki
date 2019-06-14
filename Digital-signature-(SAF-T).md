[https://www.skatteetaten.no/globalassets/bedrift-og-organisasjon/starte-og-drive/rutiner-regnskap-og-kassasystem/saf-t-regnskap/requirements-and-guidelines-for-implementing-digital-signatures-in-cash-register-systems.pdf](https://www.skatteetaten.no/globalassets/bedrift-og-organisasjon/starte-og-drive/rutiner-regnskap-og-kassasystem/saf-t-regnskap/requirements-and-guidelines-for-implementing-digital-signatures-in-cash-register-systems.pdf)

1. Install OpenSSL
2. CMD: set RANDFILE=C:\Users\Kristian\OneDrive - Einr AS\POS9\SAFT\.rnd
3. CMD: set OPENSSL_CONF=C:\OpenSSL-Win64\bin\openssl.cfg
4. CMD: "C:\OpenSSL-Win64\bin\openssl.exe" 
5. OPENSLL: genrsa -out juniper_private_key.pem 1024
6. OPENSLL: rsa -in juniper_private_key.pem -pubout -out juniper_public_key.txt