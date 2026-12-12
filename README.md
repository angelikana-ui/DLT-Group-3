# DLT-Group-3

2.8 Questions to discuss with your team

What is the difference between git commit and git push?
git commit saves changes locally and git push uploads committed changes to the remote repository (GitHub)

What is the difference between git pull and git fetch?
git fetch downloads updates without changing your current branch while git pull downloads updates and merges them into your current branch

Why do we use branches and pull requests instead of everyone pushing to main?
it avoids conflicts and reviews each other's code and keeps the main branch organised and stable

A blockchain is often described as a distributed, append-only ledger. Git is also a distributed system of linked commits, where each commit references the hash of its parent. In what ways are Git and a blockchain similar? In what important ways are they different? (Think about who is allowed to write, how agreement is reached, and whether history can be rewritten.)
Both use hashes to link records together and detect changes but the difference is that git allows users to rewrite history and uses collaboration and code reviews to manage changes. Blockchains use consensus mechanisms to agree on records, and rewriting history can require significant computing power.

Part A: Set up a Python environment

Why is .venv/ in .gitignore?
it contains local dependencies and files that other team members can create themselves

Why does the starter call .encode("utf-8") before hashing?
SHA-256 works with bytes, so the string must first be converted into bytes

Part B: Build a verifier

How many hashes does your verifier compute to check one nonce?
just one

Try ATU|group-00|21986 (with a trailing space). What happens to the digest? What property of hash functions does this show?
it changes completely because of the avalanche effect where a small change to the input causes a significant change to the output

Part C: Build a solver

Did you find the only solution, or just one solution? How could you find another?
found just one solution but if we kept going we might find another

Is there a faster way to find a valid nonce than trying values? Why or why not?
there is none because SHA-256 produces unpredictable hashes

The solver and verifier differ hugely in the work they do. Why is that difference the whole point of proof of work?
the solver requires many attempts to find a valid nonce while the verifier only needs one hash to check it so it is difficult to produce but easy to verify

Part D: Adjustable difficulty and timing

Each hex character has 16 possible values. On average, how many attempts should difficulty d take? Do your results match?
number of attempts and the time needed increase so expected number is 16^d, where d is the difficulty. SHA-256 results are unpredictable, so some solutions are found faster than others

How long would difficulty 8 take on your machine? Difficulty 12?
difficulty 8 would be like 2.1 hours and 12 almost 14.5 years

Bitcoin adjusts its difficulty about every two weeks to keep blocks roughly 10 minutes apart. Why does it need to do this?
Is "number of leading hex zeros" a fine-grained way to set difficulty? How could you make it finer?
bitcoin adjusts its dificulty to keep the average time between blocks close to 10 minutes and each extra leading zero makes finding a valid hash about 16 times harder
