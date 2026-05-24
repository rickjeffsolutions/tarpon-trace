# TarponTrace
> Nobody cheats the scale on my watch

TarponTrace is the first end-to-end tournament fishing integrity platform that makes fraud structurally impossible, not just against the rules. It combines GPS-tagged catch events, cryptographic weigh-in video verification, and satellite-linked chain-of-custody so that stuffing a fish with lead shot and walking away with $80,000 is no longer a viable career path. The live leaderboard, entry fee processing, and statistical outlier engine run in one system, built by one person, and it works.

## Features
- GPS-tagged catch events with tamper-evident timestamping from hook-set to weigh-in
- Weigh-in video SHA-256 hash verification locked to catch event records before the fish hits the scale
- Statistical outlier detection that flags suspicious weight distributions across 14 configurable variables — even when the video looks clean
- Live leaderboard with sub-200ms update latency under full tournament load
- Entry fee collection, payout processing, and escrow management in a single workflow
- Satellite-linked chain-of-custody that does not require cell coverage. Dead zones are not an alibi.

## Supported Integrations
Stripe, Twilio, AWS Rekognition, FishBrain API, TourneyX, Garmin inReach SDK, iAngler, ScaleSync Pro, WeighMaster Cloud, NOAA Tide & Weather API, HaulLedger, BoatUS Marina Network

## Architecture
TarponTrace runs as a suite of decoupled microservices on containerized infrastructure — the catch ingestion pipeline, the fraud detection engine, and the leaderboard renderer each scale independently under load. Catch event records are written to MongoDB for its flexible document model and horizontal shaleability across tournament regions; Redis handles long-term credential and chain-of-custody storage where durability and auditability matter most. The video hash verification layer is a standalone service that signs and seals footage metadata before any human sees the weigh-in result. Every component communicates over an internal event bus, which means no single failure takes down a live tournament.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.