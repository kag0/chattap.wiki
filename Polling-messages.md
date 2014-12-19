    {
      "method": "update",
      "id": 913628074,
      "jsonrpc": "2.0",
      "params": {
        "room": "my room",
        "latest": "da39a3ee5e6b4b0d3255bfef95601890afd80709"
      }
    }
Updates get new messages using long polling (and therefore TCP). latest is the hash(in the hash chain) of the newest message the client has received.