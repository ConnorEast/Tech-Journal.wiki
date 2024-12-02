<!DOCTYPE html>
<html>
<head></head>
<body style="display:flex; align-items:center;">
<h2><b><i>Terminology</i><b></h2>
<ul>
<li><b>Cryptography:</b> "lock and key", protects data by disguising it as something else</li>
<li><b>Cipher:</b> Method to disguise text</li>
<li><b>PlainText:</b> the original text</li>
<li><b>CipherText:</b> the disguised text</li>
<li><b>Encrypt:</b> the process of disguising</li>
<li><b>Decrypt:</b> removes the disguise</li>
<li><b>Algorithm:</b> Step-by-step procedure for calculations</li>
<li><b>Key:</b> A piece of information which determines the functional output of a cryptographic algorithm or cipher</li>
<li><b>Hash function:</b> an algorithm that takes an arbitrary block of data and returns a fixed-size bit string</li>
<li><b>Message Digest:</b> Result of a hash function</li>
</ul>
<hr>
<h2><b><i>Cryptography and computing</i><b></h2>
<ul><li><b>Confidentiality:</b> Using Cryptography to keep data private</li>
<li><b>Integrity: </b>Crypto to ensure that data has not been altered</li>
<li><b>Authentication:</b> Verify that user is who they claim to be</li>
<li><b>Non-Repudiation:</b> Ensure that user performed a specific activity</li></ul>
<hr>
<h2><b><i>Confidentiality and Crypto</i><b></h2>
<p>There are two common applications of encryption: <i>encryption in transit</i> & <i>Encryption at rest</i>. The major methods used would be either Symmetric or Asymmetric encryption. Symmetric being where the data is encrypted using the other devices public keys. Asymmetric encryption would be where the data is encrypted based on the opposite devices private keys.</p>
<p><i>In some cases both symmetric and asymmetric keys are used in tandem.</i></p>
<table>
<tr><th>Asymetric Encryption</th><th>Symmetric Encryption</th></tr>
<tr>
<td><ul>
<li>Uses "key pairs": Public Key + Private Key</li>
<li>Devices encrypted using the public key can only be decrypted by the matching private key</li>
<li>Any message encrypted using the private key can only be decrypted by the matching private key</li>
<hr>
<li><b><i>Pros:</i></b> Easy key exchange!</li>
<li><b><i>Cons:</i></b> Slower, more complex</li>
</ul></td>
<td><ul>
<li>A secret key (alphanumeric string) is applied to a message to change the content</li>
<li>The same key is used to encrypt/decrypt messages</li>
<hr>
<li><b><i>Pros:</i></b> Simple/Fast/Effective.</li>
<li><b><i>Cons:</i></b> Exchanging the private key is challenging.</li>
</ul></td>
</tr></table>
<hr>
<h2><b><i>TLS (Transport Layer Security)</i><b></h2>
<ul><li>Designed to secure network traffic</li>
<li>Layer 6 Protocol [Some people say its layer 5]</li>
<p><i>Relies on both Symmetric and asymmetric encryption</i></p>
<li><i>Uses asymmetric encryption to exchange a symmetric key</i></li>
<li><i>Uses symmetric encryption to encrypt the rest of the communication</i></li>
</ul>
</hr>
<h3><b><i>How TLS Works</i></b></h3>
<p> >Step 1: Completion of 3-way handshake [Syn/Syn-ACK/ACK]</p>
<p> >Step 2: Client Hello is sent containing TLS supported version. A session ID is set, and a random number for encryption is sent</p>
<p> >Step 3: Server Hello is sent containing the TLS version to use to connect. A second random number is generated for symmetric encryption</p>
<p> >Step 4: Server sends a digital certificate containing its public key</p>
<p> >Step 5: Server sends a Server Hello Done message</p>
<p> >Step 6: Client sends a pre-master secret to the server. The server than generates the master key which is used for symmetric encryption.</p>
<p> >Step 7: Client sends a handshake finished message. The server sends a handshake finished message. Encryption is now functional</p>
</hr>
<h2><b><i>TLS Non-Protected Information</i><b></h2>
<ul> 
<li>IP Addresses of Client and Server</li>
<li>Ports of Client and Server</li>
<li>Relative size of files/sites</li>
<li>DNS requests made to connect to the server</li>
</ul>


 </body>
</html>