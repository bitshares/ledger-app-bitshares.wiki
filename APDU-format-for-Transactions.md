Transactions are serialized for transmission over APDU to the Ledger in a way slightly different from how they are serialized for producing signatures. The same binary data is used, _however_, transaction-level fields are TLV-encoded for transmission to the Ledger. This allows the Ledger to keep an account of what part of the transaction is being processed, even though the Ledger may not know in all instances how to decode some parts of the data.  (In particular, serialized operation payloads are variable length.  Thus without knowledge of every operation type, the Ledger would not know how many bytes to read to digest an operation, absent the TLV tagging.)

After the leading APDU bytes, (e.g. CLA, INS, params), we follow with the TLV'd Tx as follow:

|     Field     | Tag | Length | Data |
|--------------:|:---:|:------:|:----:|
| **chain_id** |`0x04`| `0x20` |  32 bytes |
| **ref_block_num** |`0x04`| `0x02` |  2 bytes |
| **ref_block_prefix** |`0x04`| `0x04` |  4 bytes |
| **expiration** |`0x04`| `0x04` | 4 bytes |
| **num_operations** |`0x04`| _varint_ | _varint_ |
| _**operation_id**_ |`0x04`| _varint_ | _varint_ |
| _**operation_data**_<br>_(repeat id, data as needed)_ |`0x04`| _varint_ | serialized operation data<br>_(Do not TLV individual fields of operations)_ |
| **num_extensions** |`0x04`| _varint_ | _varint_ |
| _**extensions**_<br>_(if any, repeat as needed)_ |`0x04`| _varint_ | serialized extension data |
