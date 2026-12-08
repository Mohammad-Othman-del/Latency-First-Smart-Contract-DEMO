# Fill the Block

**▶ Play it here: https://mohammad-othman-del.github.io/Latency-First-Smart-Contract-DEMO/**

An interactive classroom demo built by **Mohammad & Munir** to close our presentation of the paper
**[*Latency-First Smart Contract: Overclock the Blockchain for a While*](https://eprint.iacr.org/2023/951.pdf)**
(Qi, Xu, Cheng – Shandong University; Lyu – Beihang University; IACR ePrint 2023/951).

The audience joins from their phones with a QR code and plays two rounds: one on a regular blockchain and one with
the paper's latency-first approach, so they can *feel* the difference in waiting time instead of just hearing about it.

---

## The paper in brief

### The problem: congestion comes in bursts
A blockchain packs transactions into blocks, and every block has a fixed capacity (gas limit). When many people
send transactions at once, miners pick the highest fees first and everyone else waits for later blocks.
The paper's measurements on Ethereum show that this load is **bursty**: only about **22% of blocks are full**, while
**78% have spare room**. In a busy moment a transaction can wait around **10 blocks**, compared with **1–2** normally.
So the chain is not too small on average. It is overloaded at peaks and under-used the rest of the time.

### The idea: split each transaction in two
Instead of making miners run the whole contract the moment it is sent, a latency-first transaction is split into:

1. **Commit (now, cheap).** The users run the contract themselves and post a small commitment: a hash of the input,
   a hash of the resulting state, their deposits and signatures. Miners only check the signatures and deposits.
   They do **not** execute the contract, so a commitment takes very little block space.
2. **Prove (later, when blocks are quiet).** Someone reveals the original input. Miners re-run the contract and
   check that the result matches the committed hash. If it matches, the temporary state becomes official.

While a deal is waiting to be proved, its result exists as a **temporary state** that later deals can build on.
Each deal moves through the statuses *Processing → Committed → Proved*. If a commitment turns out to be wrong it is
*Revoked*, and deals that depended on it can be resolved with *FailureProve*. Deposits (which always sum to zero
across the parties) and a timer make cheating or stalling costly.

### Security
Commitments use hashes, so faking a valid one would require breaking the hash function's second-preimage resistance
(the paper's Theorem III.1). The paper also analyses the **dependency attack**, where someone builds on a deal they
know will fail, and shows how revocation and deposits handle it.

### Results
The authors built a compiler that turns a normal contract into its latency-first version (about 50 lines become about 180),
and tested it on a private proof-of-authority network with 1-second blocks. Producing a commitment takes about
**1.5 ms**. Under bursty load, regular transactions got into the next block only **5–75%** of the time, depending on
the load, while commitments got in more than **90%** of the time.

### Our discussion and proposed improvement
Latency-first borrows block space from the quiet periods. Under *sustained* overload there are no quiet blocks, so the
proofs pile up; it shifts the waiting rather than removing it. Our suggestion, **Deadline-Aware Proving**, has the
system prove automatically when blocks are quiet, prioritise proofs whose deadlines are close, and slow down new
commitments (back-pressure) when the proof backlog grows too large.

---

## How the game maps to the paper

| In the game | In the paper |
|---|---|
| Block of 20 gas | A block's gas limit |
| Your transaction size (1–12 gas) | The cost of executing your contract call |
| Your fee (1–10) | The fee miners use to choose transactions |
| Round 1 · Regular | Ordinary transactions during a burst: the whole transaction must fit, highest fees first |
| Round 2 · Latency-first | Each player sends only a 1-gas **commit**; the full-size **proofs** go into later "quiet" blocks |
| Waiting time | Latency, the thing the paper is trying to cut |

## How to play

1. Open the link on the projector computer and press **Host a game**.
2. Students scan the QR code (or open the link and type the room code) and enter their name.
3. *(Optional)* Press **+ Add 10 fake players** as many times as you like. Bots get random transaction sizes and fees.
4. Press **Start game**.
5. **Round 1 – Regular:** every player gets a random transaction size and picks a fee. Miners fill 20-gas blocks with
   the highest fees first. The more players, the longer the chain.
6. **Round 2 – Latency-first:** the same transactions, but each one first sends a 1-gas commitment; proofs run later.
7. The final screen compares the average wait in each round and shows a leaderboard.

Score per round = 10 − fee − 2 × (extra blocks waited). Paying a high fee gets you in sooner, but it costs points.

## Hosting

Everything is in `index.html`. The site deploys to GitHub Pages with the workflow in `.github/workflows/pages.yml`
on every push to `main`. The version number on the start page shows which version a device has loaded.

Phones talk to the host's browser through a free public MQTT relay over secure WebSockets
([MQTT.js](https://github.com/mqttjs/MQTT.js); EMQX first, with HiveMQ and Mosquitto as fallbacks), and the QR code is
drawn with [qrcodejs](https://github.com/davidshimjs/qrcodejs). Both libraries load from public CDNs, so every device
needs internet access. The relays use ports 8084/8884/8081; if a strict campus network blocks them, the page says so,
and mobile data will work. Keep the host tab open for the whole game.

## Reference

Qi, Xu, Cheng, and Lyu. *Latency-First Smart Contract: Overclock the Blockchain for a While.*
Cryptology ePrint Archive, Paper 2023/951. https://eprint.iacr.org/2023/951
