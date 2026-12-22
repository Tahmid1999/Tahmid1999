I build whole systems: the API, the admin panel, the mobile app and the servers they run on. I've been shipping production software since 2019. Most recently I led a team building live streaming apps end to end, with NestJS back ends, Next.js admin panels, Flutter apps and LiveKit for video. The largest, Mickey Live, peaked at 10,000 users online at once.

That work runs in production under contract, so the code isn't here. The repos below are public systems I built around the same kind of problems, and the first three run live.

## Live

**[ticket-onsale](https://github.com/Tahmid1999/ticket-onsale)**: [tickets.tahmidalavi.com](https://tickets.tahmidalavi.com)
A concert ticket sale for the moment thousands of fans arrive at once: a fair queue, a live seat map, short seat holds, and Stripe checkout that authorizes first and captures after the ticket exists. The home page races 2,000 bots against a naive store built the usual way. On the live server the naive store sold 704 tickets for 500 seats. This one sells exactly 500.
NestJS, PostgreSQL, Redis, BullMQ, Stripe (test mode), Next.js, Terraform

**[live-room](https://github.com/Tahmid1999/live-room)**: [live.tahmidalavi.com](https://live.tahmidalavi.com)
Video and audio rooms on a self-hosted LiveKit server, with chat and gifts paid from a coin wallet. The hard part was bandwidth: the API tracks what LiveKit actually sends against a monthly budget and pauses video at 80% of it. Measured on the live server, video costs 302 kbps per viewer.
NestJS, MongoDB, Redis, LiveKit, Next.js

**[factory-floor](https://github.com/Tahmid1999/factory-floor)**: [factory.tahmidalavi.com](https://factory.tahmidalavi.com)
Bundle tracking for a garment factory, from cutting to shipping. Most stations scan offline and sync in batches. Quality checks make a blocking call instead, so a bundle sent back for rework can't be sewn on by the next station. Month-end profit and loss is built from the postings, and closed months are locked.
NestJS, PostgreSQL, RabbitMQ, Next.js

## Smaller ones

- [hookrelay](https://github.com/Tahmid1999/hookrelay): webhook delivery with retries, dead-lettering and replay. NestJS, BullMQ, Next.js.
- [haulfill](https://github.com/Tahmid1999/haulfill): fuel stop planner for US truck drivers, [haulfill.vercel.app](https://haulfill.vercel.app). Django, Next.js.
- [punchcard](https://github.com/Tahmid1999/punchcard): office check-in from an Android phone, judged on GPS, a fingerprint-locked key and a face match. NestJS, Python, Flutter, Kotlin.
- [ratelimit-lab](https://github.com/Tahmid1999/ratelimit-lab): five rate limiters on the same traffic, so you can watch where each one lets a burst through.

## Day to day

TypeScript, Python, Dart. NestJS, Django, Next.js, Flutter. PostgreSQL, MongoDB, Redis, Prisma. Docker, GitHub Actions, Jenkins, nginx, Terraform.

## Contact

[tahmidalavi.com](https://tahmidalavi.com), [LinkedIn](https://www.linkedin.com/in/tahmid-alavi-ishmam-05466b342), tahmidalavi1999@gmail.com
