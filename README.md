# The Legend of X10

This project was a collaboration between myself, [David Hennigan](https://github.com/DeveloperDave17) and [Eli](https://github.com/clxxiii).  It is a multi-user dungeon using the Raft consensus protocol with encrypted messaging
between clients.

## Consensus
The Legend of X10 utilizes raft with log replication requiring the majority of raft servers to
confirm a log entry before it is committed. Once a log entry is committed the Replicated State
Machine ensures every committed log entry is executed in order. In terms of fault tolerance the
leader has the ability to time out followers (roughly every 200ms). Followers can detect if the
leader is down and have randomized election timeouts in the range (150ms-300ms). A Follower
is elected only if they receive a majority of the votes.

## Security/Encryption
When a user starts up, their instance generates its own public and private RSA keys on the fly.
If they are the host/game starter for the whole session, they will generate an AES secret key.
When a new player connects, they pass on their public key to the server they’re connecting to.
The server encrypts the secret key with the received public key and passes it back to the user
connecting. The user’s program then decrypts the secret key using their private key and from
then on uses the secret key for communication. These keys are not generated using
certificates.

## Usage
Start the game with `main` in `App.java`.

### Arguments
- `local_port`: Set the local port for the game.  Optional.  Default is `26910`.
- `username`: Username for the client to be displayed and referenced by other users/clients.
- `action`: Takes value `host` if hosting.  If not specified, client will attempt to join an already hosted instance.
- `ip`: IP address of the current host to join the current Raft group with.  Required if `action=host` is not specified.
