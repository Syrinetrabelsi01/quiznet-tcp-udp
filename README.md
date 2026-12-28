# QuizNet

A multiplayer quiz game over the network, built twice: once on **TCP** sockets and once on **UDP** sockets, in Python. The goal is to compare how the two protocols behave with the same game. Made for a CS411 lab at MedTech.

Players connect to a server, answer the same 10 questions with 15 seconds for each, and get a final leaderboard when everyone has finished.

## What's inside

| Part | File |
| --- | --- |
| TCP server, one thread per client | `tcp_quiz/server_tcp.py` |
| TCP terminal client | `tcp_quiz/client_tcp.py` |
| UDP server, tracks clients by address | `udp_quiz/server_udp.py` |
| UDP terminal client | `udp_quiz/client_udp.py` |
| Web client for the TCP server (Streamlit) | `app.py` |
| Questions | `questions.txt` |

The servers use only the Python standard library.

## Run it

Start one server from the project folder. Both use port 8888, so run one at a time.

```bash
python tcp_quiz/server_tcp.py    # or: python udp_quiz/server_udp.py
```

Then start a client for each player in another terminal:

```bash
python tcp_quiz/client_tcp.py    # or: python udp_quiz/client_udp.py
```

To play from another computer on the same network, enter the server's IP address when the client asks for the host.

For the web client:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## How it works

Messages are short text lines:

| Direction | Message | Meaning |
| --- | --- | --- |
| client to server | `join:<name>` | enter the game |
| client to server | `answer:<a, b, c or d>` | answer the current question |
| client to server | `ping` (UDP) | check that the server is there |
| server to client | `welcome:<name>` | accepted |
| server to client | `correct:10 points` | right answer |

**TCP: finding where a message ends.** TCP is a stream of bytes, so two messages can arrive glued together, or one can arrive in pieces. Every message ends with a newline, and each side keeps a buffer and only handles complete lines.

**UDP: no connection.** The server never "accepts" a client. It remembers each player by IP address and port, and removes players it hasn't heard from for 60 seconds.

**Shared state.** Several threads read and change the player list, so it is protected by a lock.

## Limits

- UDP messages are not resent. If a packet is lost, the player misses that message.
- The server has to be restarted to play a new game.
