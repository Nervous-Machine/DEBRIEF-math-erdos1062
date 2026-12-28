# The claimed solution of the second part of Erdős Problem #1062 (the density of fork-free sets is irrational)

Call a set of positive integers fork-free if no member divides two other members. Erdős asked how large such a set inside 1 to n can be, and whether its largest size divided by n tends to a limit that is irrational. In December 2026 Mira Leung registered a Lean development claiming the limit exists and is irrational, by way of an exact formula for the largest size. The first part of the problem, how large the set can be, is not formalised. No person has put their name to a reading. Everything here is open.

_Rendered from the briefing record. Items marked internal in the ledger (how the framework works, the state of the record) stay in `ledger.json` and are not shown here._

Record quality: full ledger. Opened at tier zero: the claim and its artifacts are pinned, the gaps are drawn, nothing has been run or read by Nervous Machine.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. An open gap is an input or question nobody has settled; it is not a finding and has no standing.

## Findings

| id | kind | standing | basis | cycles |
|---|---|---|---|---|

## Cycles, in order

| cycle | dated | by | kind | written first | verdict |
|---|---|---|---|---|---|
| 0 | 2026-12-11 to 2026-12-28 |  | replay | no | admitted |
| external-2026-12-28 | 2026-12-28 | None | replay | no | admitted |
| palomar-2026-12-09-000021 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000057 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000058 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000059 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000060 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000061 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000062 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000063 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000064 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-09-000065 | 2026-12-09 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000001 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000002 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000003 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000004 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000005 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000006 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000007 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-10-000008 | 2026-12-10 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-11-000004 | 2026-12-11 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-12-000011 | 2026-12-12 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-12-000012 | 2026-12-12 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-12-000013 | 2026-12-12 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-12-000014 | 2026-12-12 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-12-000016 | 2026-12-12 | Palomar registry | rerun | no | confirmed |
| palomar-2026-12-20-000060 | 2026-12-20 | Palomar registry | rerun | no | confirmed |

## Gaps, in the order that would settle things fastest

| priority | gap | status | closes with | who could act | signal expected | resolution by |
|---|---|---|---|---|---|---|
| 1 | The Lean development has not been built or kernel-checked by anyone outside the claimant | resolved learned | a pre-registered rerun: fetch at the pinned commit, build, confirm no sorry or admit, print the axioms | anyone with a machine and a few hours | a rerun cycle reporting build exit status, the sorry/admit scan and the axiom list for the main theorem | none registered |
| 2 | Do the formal statements say what the problem asks? | proposed | a machine comparison of the claimant's main theorem with the third-party formal statement Erdos1062.erdos_1062.parts.ii in google-deepmind/formal-conjectures, then a human read of any difference; two independent mathematicians read the formal statement against the problem as posed and sign, or refuse | anyone who can read Lean; the two statements are public; a mathematician in the problem's area, about an hour with a reading guide | a trace cycle and two signed read cycles, or a refusal naming the difference | none registered |
| 3 | No independent mathematician has reported reading the proof, and there is no referee report | proposed | a read cycle by a mathematician in the area who is not an author, signing or refusing each main step; a referee report or journal acceptance, recorded by date | a mathematician in the problem's area; a journal; the record notes the date when it happens | a signed or refused read cycle; a dated referee report | none registered |
| 4 | Only the second of the problem's two questions is formalised and claimed | proposed | a named reader states whether the claimed exact formula answers the problem's first question as posed, and whether the second part is the whole of what Erdős asked there | a mathematician in combinatorial number theory | a signed or refused read cycle on the scope of the claim | none registered |

_Generated by DEBRIEF tools/render.py from ledger.json; protocol 0.1.0._
