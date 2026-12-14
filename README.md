# Foundations

This is my cs notebook. I'm starting with mathematical reasoning and smaller programs, then moving toward systems and reverse engineering later.

[First exercise](#first-exercise) · [Study map](#study-map) · [Progress](#progress) · [How I keep notes](#how-i-keep-notes)

## First exercise

**If a backup succeeds, the script writes a log entry. I found a log entry. Did the backup succeed?**

Let $P$ mean “the backup succeeded” and $Q$ mean “the script wrote a log entry.” The rule gives me $P \\Rightarrow Q$. Can I conclude $Q \\Rightarrow P$?

<details>
<summary>Show the counterexample</summary>

No. Imagine a script that logs every attempt. When the disk fills up, the backup fails and the script records the error. Now $Q$ is true and $P$ is false. The original rule still holds, but its converse fails.

For a real backup check, I'd look at the recorded outcome. To find out whether the backup is usable, I'd try restoring it.

</details>

**Next exercise** — Write the contrapositive of the original rule. What changes if the logging service itself can fail?

## Study map

| Directory | Topics | Practical goal |
| --- | --- | --- |
| `mathematics/logic-and-proofs/` | Implication, contradiction, induction | Prove a claim and find a counterexample to its converse |
| `programming/` | Bash, Python, C | Parse a log file and test how the parser handles malformed lines |
| `computer-science/` | Algorithms, architecture, operating systems | Trace a function call from C source to stack frames |
| `networking/` | DNS, TCP, packet analysis | Explain a DNS lookup using a capture from my lab |
| `cybersecurity/` | Binary analysis, digital forensics | Reconstruct the behavior of a small program I wrote |

## Progress

### December 2026

- [x] Set up directory-specific Git identities and verify the active author.
- [ ] Write a direct proof and a proof by contradiction for the same claim.
- [ ] Prove the sum of the first $n$ positive integers by induction.
- [ ] Test a Bash backup script with a missing source directory.
- [ ] Record one mistake and how I corrected it in `progress/2026/12-december.md`.

## How I keep notes

Each note starts with a question. I write down my prediction, work through an example, then explain where my reasoning held up or broke down. For code, I include the command, expected result and observed output so I can repeat the experiment later.
