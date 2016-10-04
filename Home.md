# Secret-Sharing-Lib
## Overview
In this library, I have implemented the most cited secret sharing algorithms in C++/cli (managed C++).
You can use this library in .NET based applications.  
Currently, three secret sharing schemes, namely Shamir, Benaloh-Leichter Generalized Access Structure, and Schoenmakers PVSS are implemented.
Also, as part of Schoenmakers implementation, we have implemented Chaum-Peterson non-interactive zero-knowledge protocol.
All number theory computations are carried out using the efficient NTL (version 7.0) library.

## What is secret sharing?
Secret sharing is a technique in which a dealer securely divides a secret among a group of players (participants). Later, the secret can only be reconstructed if an authentic subset of participants agree on providing their possessed shares, otherwise it remains uncomputable. Since the seminal work of Shamir and Blakley, many secret sharing schemes have been designed.  We roughly categorize secret sharing schemes into three subcategories:

1. Threshold schemes. This group of schemes divide a secret among n parties, and enable k, ``0< k <=n``, of them to compute the secret. Also, they are the most optimal due to the efficient execution time and short share length. However, these schemes are not so flexible in terms of handling more complex use cases. 

2. Generalized access structures. These schemes allow for full customization in determining authentic sets. For example, one can take into account parties' roles and/or department in the share distribution and secret reconstruction. A particular business use-case may require shares from at least one member of *department_A* and one member of *department_B* to recover the secret. Hence, they are flexible enough to handle all complex business requirements.  

3. Verifiable schemes. Beside typical sharing and reconstruction operations, these schemes provide a mathematical guarantee that the shares are consistent. In exact words, players and the dealer can verify the integrity of the shares on demand.

## Shamir secret sharing
Shamir in \cite{shamir1979share} proposed a method for efficiently handling threshold-based secret sharing. His scheme is also known as the ``(k,n)`` scheme. It has two roles: dealer and player. Each instance of the scheme receives two parameters k, n and consists of two phases. First the so called "share generation" in which the dealer  generates ``n`` shares and distributes them among the ``n`` players. The latter phase, "secret reconstruction" enables any k subset of the players to compute the secret. Shamir's scheme has two main properties to maintain security:

R1. Given ``k`` shares the secret is easily computable.

R2. Leakage of any number of shares smaller than ``k``, will reveal no information about the secret.

The following describes both phases of the  algorithm in details.
### Share generation
It is the first phase, in which the dealer takes two parameters ``n, k`` along with the secret as input and performs the following steps:

1. Select a random prime ``p``, ``p>n`` and ``p>secret``.

2. Generate k-1 uniformly random coefficients ``a_1,a_2,...,a_{k-1}`` and let the secret be the first coefficient, ``a_0=secret``.

3. Construct the polynomial, ``g(x) = a_0 + a_1x+a_2x^2+...+a_{k-1}x^{k-1} mod  p``, of degree ``k-1``.

4. Compute ``D_i = g(i), 1 <= i <= n,`` and send ``(<i, D_i>,p)``, to the players. 

### Secret Reconstruction
It is triggered by the players to recover the secret and performed by the dealer using the following steps:

1. Collect at least k distinct shares, ``<i, D_i>, 1 <= i <= n``, from the players.

2. Let ``f`` be the interpolation polynomial (using Lagrange interpolation).

3. Return ``f(0)`` as the secret.

## Benaloh-Leichter secret sharing scheme (Generalized access structure)
Benaloh and Leichter in \cite{benaloh1990generalized} introduced a different approach for secret sharing using a fully customizable *access structure*. In their scheme, the sets of players who receive the shares and later reconstruct the secret can be explicitly defined. These manually defined sets, so-called *qualified subsets* form an access structure. Obviously, this scheme can handle more complex business use cases.

## Schoenmakers secret sharing scheme (PVSS)
Schoenmakers in \cite{schoenmakers1999simple} proposed a neat protocol for handling verifiable secret sharing with unique built-in features: share encryption and public verifiability. This scheme covers the integrity verification limitation of the previously reviewed schemes by using the discrete logarithm problem and zero knowledge based on the Schnorr's proof \cite{schnorr1990efficient}. 

## Usage 
To be added!

You can cite Secret-Sharing-Lib using the following Bibtex entry:
```
@INPROCEEDINGS{ahmadvandSOP16,
  author    = {Mohsen Ahmadvand and
               Antoine Scemama and
               Mart{\'{\i}}n Ochoa and
               Alexander Pretschner},
  title     = {Enhancing Operation Security using Secret Sharing},
  booktitle = {Proceedings of the 13th International Joint Conference on e-Business
               and Telecommunications {(ICETE} 2016) - Volume 4: SECRYPT, Lisbon,
               Portugal, July 26-28, 2016.},
  pages     = {446--451},
  year      = {2016},
  doi       = {10.5220/0005992104460451},
}
```