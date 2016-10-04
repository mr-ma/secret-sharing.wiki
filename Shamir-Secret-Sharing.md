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