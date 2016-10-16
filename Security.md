In the p2p data synchronization, we have two main security concerns: authenticating peers and establishing a secure communication channel for message exchange. Since our synchronization framework is designed to works under circumstance where access to internet might not be available, we cannot rely on a central authentication server. Therefore, it is not possible to use common protocols such as digital certificate as it needs access to an online repository to verify the certificate. As a result, we designed a security approach to prove peer's identity and role and establishing a secure channel for the message exchange. In the rest of this sub-section we explain details of our security approach. 
In the designed approach, while having access to the server is not needed during the peers’ communication, peers have to login at least once to the server. When a user login, the following steps will happen on the server:
*  1. Server used the received authentication details to verify the user authentication.
*  2. If user successfully verified, server will generate a public/private key pair for the user.
*  3. Server will generate a token for the user. The token is consisting of the user ID, user role, and user public key and encrypted by server unique private key.
*  4. Server sends its own public key, generated token, and user’s private key back to the user using a secure channel (HTTPS).

Now by considering all the peers at least login once to the server and have the server public key, a token signed by server private key, and a unique private key we can explain our proposed algorithm that address the aforementioned security concerns. For ease of understanding, consider peer A wants to start the communication with peer B. The proposed security algorithm is as follows:
* 1. Peer A sends its token to the peer B.
* 2. Peer B decrypt the received token using the server public key and retrieves peer A user Id, user role, and public key. Since the server private key kept as a closely guarded secret in the server, peer B can believe that the message was created by the server and was not altered in transit.
* 3. Peer B use peer A public key to encrypts its own token and send it to Peer A.
* 4. Peer A first uses its own private key to decrypt the message received form peer B and retrieved the token. Since the token is encrypted with device A public key, no one except device A can decrypt the message. Then it uses server public key and decrypt the token in order to access peer B information (role and public key). 
* 5. Peer A generate a symmetric key, encrypt it with peer B public key, and send it to B.
* 6. Peer B uses its private key to decrypt the symmetric key. This key will be used to establish a secure communication channel.

The proposed security approach is depicted in the following figure.
![](https://github.com/ahas36/MonashP2PDataSync/blob/master/p2p_security.png)
