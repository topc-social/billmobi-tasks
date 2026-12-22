# Billmobi tasks

Billmobi's public project repo: tasks and the Neki ledger for Billmobi, digital receipts for shops. Kamal built it before TOPC; its code is private on GitLab (`receiptbox/billmobi`). It started as an [idea on Ideato](https://www.ideato.social/idea/41e7c0d9-50d8-44f0-ad6d-67e4838388cd); project page: [ideato.social/projects/billmobi](https://www.ideato.social/projects/billmobi).

- [Issues](https://github.com/topc-social/billmobi-tasks/issues): open tasks. Each issue is one task, and its `neki:N` label is the Neki it earns (1 Neki = 1 rupee of work at market price).
- [`LEDGER.md`](LEDGER.md): who has earned what. Your share of Billmobi = your Neki / all Neki there.

## Where things stand

Every open issue carries exactly one status label. Change it in the same turn the work changes, with a one-line comment saying why; GitHub keeps the dates.

| Label | Meaning |
|---|---|
| `status:new` | Filed, nobody has looked yet |
| `status:ready` | Clear enough to start |
| `status:building` | Someone is on it; the comment says who |
| `status:needs-kamal` | Stopped until Kamal decides, tests or says yes |
| `status:waiting-papa` | Stopped until Papa answers or does something |
| `status:shipped` | Live on Papa's phone, watching that it holds |
| `status:handed-in` | Done, waiting for Kamal to accept and close |

`blocker` means it stopped Papa from finishing an entry. `papa-ask` means it came from Papa. Search before opening an issue, and link related ones. This repo is public: no names, phone numbers, prices or shop data.

- [Waiting on Kamal](https://github.com/topc-social/billmobi-tasks/issues?q=is%3Aopen+label%3Astatus%3Aneeds-kamal)
- [Blocking Papa](https://github.com/topc-social/billmobi-tasks/issues?q=is%3Aopen+label%3Ablocker)
- [Being built](https://github.com/topc-social/billmobi-tasks/issues?q=is%3Aopen+label%3Astatus%3Abuilding)
- [Milestones](https://github.com/topc-social/billmobi-tasks/milestones)

## How it works

1. Pick any open issue. Anyone can hand in, and the best hand-in wins.
2. Do the work however you like, including with your own AI.
3. Hand in by commenting on the issue with a link others can open (usually a pull request on the code repo) and a line or two on what you did.
4. Kamal accepts the best hand-in, labels the issue `accepted`, and closes it. A workflow then adds the two Neki rows (1% idea, 99% work) to [`LEDGER.md`](LEDGER.md) itself.

## Rules

- Proof must be something others can open, and anyone you quote or record has to agree to it.
- Made-up people, answers or numbers earn nothing.
- Neki is a record of your work and becomes your share in what gets built. Rules: TOPC's NEKI.md.
