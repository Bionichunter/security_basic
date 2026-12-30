
```
# OpenSSL
openssl enc -aes-256-cbc -in file.txt -out file.enc -k password
openssl enc -d -aes-256-cbc -in file.enc -out file.txt -k password
openssl dgst -sha256 file.txt
openssl x509 -in cert.pem -text -noout     # inspect certificate

# Hash identification
hash-identifier
hashid <hash>

# Base64 / encoding
echo "string" | base64
echo "c3RyaW5n" | base64 -d

# Steganography
steghide extract -sf image.jpg
steghide embed -cf image.jpg -ef secret.txt
binwalk image.jpg                          # look for embedded files
binwalk -e image.jpg                       # extract embedded files
exiftool image.jpg                         # check metadata
```