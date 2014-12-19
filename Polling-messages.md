    {
      "method": "update",
      "id": 913628074,
      "jsonrpc": "2.0",
      "params": {
        "room": "my room",
        "latest": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      }
    }
Updates get new messages using long polling (and therefore TCP). latest is the hash(in the hash chain) of the newest message the client has received.