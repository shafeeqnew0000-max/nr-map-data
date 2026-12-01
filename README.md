# nr-map-data

Encrypted map data packs for a driving game. Derived from OpenStreetMap data (c) OpenStreetMap contributors, ODbL.

- All packs are AES-256 encrypted (PBKDF2-HMAC-SHA256 key derivation, HMAC-SHA256 authenticated).
- Packs are decrypted inside the app after entering the map data PIN. Nothing readable is stored here.
- packs.nrm is the encrypted pack index; f01.nrm ... f14.nrm are the data packs.
