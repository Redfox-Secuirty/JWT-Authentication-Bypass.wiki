# **What are JWTs?**
 
JSON web tokens (JWTs) are a standardized format for sending cryptographically signed JSON data between systems. Theoretically, they can contain any kind of data, but are often used to send information about users as part of authentication, session handling, and access control mechanisms. Unlike the classic session tokens, all of the data that a server requires is stored within the client-side JSON Web Tokens (JWT). This makes JWTs a popular choice for highly distributed websites where the users can interact seamlessly with multiple back-end servers
 
A format that is language and platform neutral for exchanging data is JavaScript Object Notation (JSON). This is widely used, and there are numerous JSON parsers and libraries available for various languages. Even though there isn’t much information available about JSON hijacking, many people don’t understand how this attack works.
 
JSON Hijacking, as the name implies, is a type of attack akin to Cross-Site Request Forgery that allows an attacker to acquire sensitive JSON data. This spans domains from apps and returns sensitive data as array literals in response to GET requests.
 
A typical JWT token has the following components:
 
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c`
 
## **Header**
 
The header typically consists of the two parts:
 
The hashing algorithm being used (e.g., HMAC SHA256 or RSA) and the type of the token (JWT).
 
`{`
  `"alg": "HS256", `
  `"typ": "JWT" `
`}`
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/563aafeb-085c-4f09-901f-eeccf3839f07)
 
## **Payload**
 
The payload contains statements about the entity (e.g., name, user) and additional entity attributes, which are called claims. In the following example, our entity is a user.
 
`{`
   `"sub": "1234567890", `
   `"name": "John Doe",`
   `"iat": 1516239022 `
`}`
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/e52d23ea-40cc-4396-bbb4-05715801db7c)
 
## **Signature**
 
The JWT’s signature is used to confirm that the sender is the one who claims to be and ensure that the message hasn’t been changed during transit.
 
The Base64-encoded header and payload, combined with a secret, are used to construct a signature using the algorithm provided in the header.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/4e66f17e-1a27-48b1-bbdc-89da688b0946)
 
### **Types of JWT signature**
 
**1) Asymmetric Algorithms**
 
Asymmetric algorithms encrypt and decrypt communications using two different keys. While one key (private) is used to digitally sign the message, the other key (public) can only be used to confirm the legitimacy of signatures. In general, John can create both public and private keys, but he can only provide the public key to Mary for message verification. For example, RSA.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/8dd01c72-a7bc-4658-a225-219d451c73c0)
 
**2) Symmetric Algorithm**
 
A single key is used to encrypt the data in a symmetric algorithm. However, the information can be decrypted with the same key that was used to encrypt it. For example, Alice encrypts a message using the key “my-secret-key” and sends it to John, he will be able to decrypt the message correctly only if he uses the same key.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/f7a43ac7-2e20-4907-8895-83e7733bb76f)
 
For demonstration purposes, we are going to use the [JWT authentication bypass via algorithm confusion with no exposed key](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key) lab. An algorithm confusion attack (also called a key confusion attack) occurs when an adversary tricks a server into verifying a JSON web token (JWT) with an incompatible algorithm. The improper handling of this scenario might allow attackers to create legitimate JWTs with arbitrary values without knowing the server’s secret signing key.
 
### **Description**
 
The lab uses a JWT-based mechanism for handling sessions. It uses a robust RSA key pair to sign and verify tokens. However, due to implementation flaws, this mechanism is vulnerable to algorithm confusion attacks.
 
### **TL;DR**
 
First obtain the server's public key. Use this key to sign a modified session token that gives you access to the admin panel at /admin, then delete the user carlos.
 
1) Open Burp Suite and add the JWT Editor extension from the BApp store. JWT Editor is a Burp Suite extension for editing, signing, verifying, encrypting and decrypting JSON Web Tokens (JWTs).
 
2) To log into your own account in the lab, send the post-login GET /my-account request to Burp Repeater.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/0f5351f6-4091-40af-8675-edd946bb04db)
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/bf44e858-7cea-4be6-8bf1-aeecd352a2f6)
 
3) Send the request after changing the path in Burp Repeater to /admin. Keep in mind that nobody else can access the admin panel unless they are logged in as the administrator account.
 
4) JWT session cookie should be copied so that we can save it for later use.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/535517d5-b1c6-4a2f-85ad-607b6f933cd7)
 
5) Copy and save the most recent JWT session cookie in order to log out and back in. The server has now generated two authentic JWTs.
 
6) Now we have to brute-force the server public key. For that we are going to use [sig2n](https://hub.docker.com/r/portswigger/sig2n) tool.
 
7) Run the following command in a terminal while providing the two JWTs as arguments.
 
`docker run --rm -it portswigger/sig2n <token1> <token2>`
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/1a7dfa26-26d6-4e6f-a727-6a4169dbceff)
 
8) The image may take a while to download from Docker Hub the first time you run this, so be aware of that.
 
9) Notice that the output contains one or more calculated values of n. Each one of them is mathematically possible, but only one of them matches the value used by the server. In each case, the output additionally provides the following:
 
a) A Base64-encoded public key in both X.509 and PKCS1 format.
 
b) A tampered JWT signed with each of these keys.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/1ae9f017-de74-44b0-9695-f2adee830eea)
 
10) The initial X.509 entry’s altered JWT should be copied (we may only have one).
 
11) Reopen your Burp Repeater request and revert the path to /my-account.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/43e57481-0db1-4587-8694-82dac9c37834)
 
12) Replace the session cookie with this new JWT and then send the request.
 
a) If you receive a 200 response and successfully access your account page, then this is the correct X.509 key.
 
b) If you receive a 302 response that redirects you to /login and strips your session cookie, then this was the wrong X.509 key. In this case, repeat this step using the tampered JWT for each X.509 key that was output by the script.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/31d5bb8e-d748-4028-8582-7abf9b32b7cd)
 
13) Now we have to generate a malicious signing key by using the correct X.509 key.
 
14) From your terminal window, copy the Base64-encoded X.509 key that you identified as being correct in the previous section. Note that you need to select the key, not the tampered JWT that we have used before.
 
`docker run --rm -it portswigger/sig2n <token1> <token2>`
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/42b545e5-8109-47ee-87ef-866191cb90ab)
 
15) In Burp Suite, go to the JWT Editor Keys tab and click New Symmetric Key.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/f8a1e04e-3629-41ab-b0e1-6f50e72a1c83)
 
16) In the dialog, click Generate to generate a new key in JWK format. Replace the generated value for the k property with a Base64-encoded key that you just copied. Note that this should be the actual key, not the tampered JWT that you used in the previous section.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/364cba18-8a98-4978-ba0e-4ba8bf49bd3e)
 
17) Click OK to save the key.
 
18) Now we need to Modify and sign the token to get the admin access.
 
19) Go back to your request in Burp Repeater and change the path to /admin.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/fceb93ac-ac8a-4c63-bea8-0f12d86ff341)
 
20) Go to the tab for the JSON Web Tokens generated by the extension.
 
21) In the header of the JWT, make sure that the “alg” parameter is set to HS256.
 
22) In the JWT payload, change the value of the sub claim to administrator.
 
23) At the bottom of the tab, click Sign, then select the symmetric key that you generated in the previous section.
 
24) Make sure that the “Don’t Modify Header” option is selected, then click OK. The modified token is now signed using the server’s public key as the secret key.
 
![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/93da0cc9-d4b3-4d19-96a9-0b7fc974a1e2)
 
25) Send the request and observe that you have successfully accessed the admin panel.

![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/f7de8f98-26c8-4bb2-b4ec-5c227aae1839)

26) In the response, find the URL for deleting Carlos (/admin/delete?username=carlos). Send the request to this endpoint to solve the lab. 

![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/d7edc616-0b15-4097-8a88-1d0ca7e5ef40)

![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/ef4ad637-cea8-4e72-91ed-79995b9cbcc9)

![image](https://github.com/Redfox-Secuirty/JWT-Authentication-Bypass/assets/173128884/a6374b4c-6c3c-4fd4-99b3-32e4703b1898)

As we can see we exploited this scenario and were able to delete the Carlos user, using JWT authentication bypass.

### **How to prevent JWT attacks?** 

To prevent the JWT attacks, we need to take some high-level measures as follows: 

> * Use an up-to-date library for managing JWTs. 

> * Developers should fully understand JWTS works along with any security implications. Modern libraries make it more difficult for you to inadvertently implement them insecurely.

> * Backend should perform robust signature verification on JWTs that they receive, and account for edge-cases such as JWTs signed using unexpected algorithms.

> * Enforce a strict whitelist of permitted hosts for the “jku”(JWK Set URL) header.

> * Make sure that website is not vulnerable to path traversal or SQL injection via the kid (Key ID) header parameter. 

In the upcoming blogs we will discuss more on exploiting Rest API endpoints in our API penetration testing series. Also, refer to our [Hacking GraphQL](https://redfoxsec.com/blog/hacking-graphql-part-1/) series.

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

### **TLDR; [Walkthrough](https://youtu.be/rmz2OpjLitA)**

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. With a combination of data-driven, research-based, and manual testing methodologies, we proudly deliver robust security solutions.

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/), if you want to excel in the field of cybersecurity.”
