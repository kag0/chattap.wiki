    {
      "method": "poll",
      "id": 913628074,
      "jsonrpc": "2.0",
      "params": {
        "room": "my room",
        "head": "da39a3ee5e6b4b0d3255bfef95601890afd80709"
      }
    }
Updates get new messages using long polling (and therefore TCP). head is the hash(in the hash chain) of the newest message the client has received.

responds with

     {
       "id": 913628074,
       "jsonrpc": "2.0",
       "result":[
         <message object>,
         <message object>,
       ]
     }