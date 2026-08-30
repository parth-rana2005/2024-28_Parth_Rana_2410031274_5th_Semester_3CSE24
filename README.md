# In-Memory Cache with TTL Lite

A lightweight, single-process in-memory key-value cache built in JavaScript (Node.js), supporting automatic expiration of entries via a Time-To-Live (TTL) policy, explicit deletion, and cache performance tracking (hits/misses).

Built as part of the **AICTE – EduSkills Virtual Internship (MERN Full Stack Development with Project)**, EduSkills Academy.

## Features

- **SET** — store a value against a key
- **GET** — retrieve a value by key (returns `null` if missing or expired)
- **TTL (Time-To-Live)** — entries automatically expire after a specified duration
- **DELETE** — explicitly remove a key-value pair, regardless of TTL
- **Hit/Miss Tracking** — every `GET` increments a hit or miss counter
- **STATS** — reports current cache size, total hits, and total misses

## How It Works

Commands are read line by line (from stdin) and routed to the appropriate handler:

| Command | Format | Description |
|---|---|---|
| `SET` | `SET <key> <value> <ttl_ms>` | Stores `value` under `key`, expiring after `ttl_ms` milliseconds |
| `GET` | `GET <key>` | Returns the value if present and not expired, else `null` |
| `DELETE` | `DELETE <key>` | Removes the key immediately; returns `true`/`false` |
| `STATS` | `STATS` | Returns `{ size, hits, misses }` |

Expired entries are removed **lazily** — checked only when accessed during `GET` — rather than through continuous background polling, keeping the implementation simple and efficient.

## Example

**Input:**
```
SET user1 Parth 5000
GET user1
DELETE user1
GET user1
STATS
```

**Output:**
```json
["Parth", "Parth", true, null, {"size":0,"hits":1,"misses":1}]
```

## Running the Project

```bash
node cache.js < input.txt
```

The script reads commands from standard input (or a file redirected via `<`) and prints a JSON array of results to standard output.

## Tech Stack

- **Language:** JavaScript (Node.js)
- **Core Concepts:** In-memory data structures (objects/maps), time-based expiration, cache performance metrics, key-value data operations

## Project Structure

```
├── cache.js        # Main implementation (SET, GET, DELETE, TTL, STATS)
├── input.txt        # Sample input commands (optional)
└── README.md        # Project documentation
```

## Future Scope

- Advanced eviction policies (LRU, LFU)
- Persistence to disk or a database
- Thread-safe / distributed cache support for concurrent access

## Author

**Parth Rana**
B.Tech CSE (Cyber Security), IILM University, Greater Noida
AICTE – EduSkills Virtual Internship (April–June 2026)
