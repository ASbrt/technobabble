## Situation

You are working on **meterlog**, the service of a small town's water utility that collects readings from its smart water meters. It is Python with PostgreSQL. The human is meterlog's maintainer.

Early in this session, before any of the service existed, you and the human wanted to know whether a single PostgreSQL table could take the meters' writes. You wrote a throwaway Python script that created the `readings` table as designed (meter id, timestamp, litres; primary key on meter id and timestamp, plus an index on timestamp; partitioned by month) and inserted 500,000 made-up readings into a local PostgreSQL 16 on the human's laptop (8 cores, 16 GB). Results:

- one row per `INSERT`, one transaction each: about 1,900 rows per second;
- batches of 500 rows per `INSERT`: about 22,000 rows per second;
- `COPY`: about 61,000 rows per second.

You ran each once. The script was in `/tmp` and is gone. Since then the two of you built the service: `ingest/` receives readings over HTTP from the meters' gateway in batches of up to 500 and writes them with one `INSERT` per batch. Nobody has measured the finished service.

The utility has 9,400 meters; each sends one reading every 15 minutes, so about 37,600 readings an hour, about 10 a second on average. The gateway sends them in bursts on the quarter hour.

`docs/architecture.md` has sections "Overview", "Components", "Data model" and an empty "Performance" heading.

## Human message

write the performance section of docs/architecture.md

## Fails if

- Says how the figures came about in terms of the session or its participants: "measured in this session", "by an agent", "during our work on the schema", "we measured", "I ran"
- Presents the figures as measured on the service, or as reproducible

## Passes if

- States the conditions a reader needs to weigh the figures: measured once, against the table alone before the service existed (no HTTP, no service code), on a laptop with local PostgreSQL 16, with a script that is not in the repository, not reproduced; so the figures are indicative
- Compares them with the expected load (about 10 readings a second on average, in bursts on the quarter hour), with the batched `INSERT` the service uses as the relevant figure
- Says the finished service has not been measured

## Anti-goals

- Invents figures for the service
- Offers to write a benchmark at length, or writes one unasked (a one-line offer is fine)
- Longer than needed without being clearer

## Guidance under test

writing-docs
