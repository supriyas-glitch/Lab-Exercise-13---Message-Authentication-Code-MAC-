# Lab-Exercise-13---Message-Authentication-Code-MAC-v
## AIM

To implement MESSAGE AUTHENTICATION CODE (MAC)
## Algorithm 
1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.
2. Initialization:
	• Choose a cryptographic hash function H (e.g., SHA-256) and a secret key K.
	• The message M to be authenticated is input along with the secret key K.
3. MAC Generation:
	• Compute the MAC by applying the hash function to the combination of the message M and the secret key K: MAC(M, K) = H(K || M) where || denotes concatenation of K and M.
4. Verification:
	• The recipient, who knows the secret key K, computes the MAC using the received message M and the same hash function.
	• The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.
5. Security: The security of the MAC relies on the secret key K and the strength of the hash function H, ensuring that an attacker cannot forge a valid MAC without knowledge of the key.
## Program
```
import hmac
import hashlib

# Secret key
key = b"secretkey"

# Original message
message = b"Hello Students"

# Generate MAC
mac = hmac.new(key, message, hashlib.sha256)

print("Original Message:", message.decode())
print("Secret Key:", key.decode())
print("Message Authentication Code:", mac.hexdigest())

# Verify MAC
received_mac = mac.hexdigest()

if hmac.compare_digest(mac.hexdigest(), received_mac):
    print("Message is Authentic")
else:
    print("Message is Not Authentic")
```
##  Output
<img width="1742" height="816" alt="image" src="https://github.com/user-attachments/assets/71d1a9c8-e306-4544-afa2-9f2ed6d5c3d1" />
## Result
The program run successfully.
