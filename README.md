# Smallest Sweetheart, Under 16 KB

Tiny offline Python 3.13 companion for the make.fun bounty
`u-janzen-madsen-2-smallest-sweetheart-under-16-kb-9b5f6fb0`.

`main.py` reads one case from `/input/<id>.in` and writes one JSON line to
`/output/<id>.out`: it greets the user by name, answers with a word of their
mood, recalls the names of every earlier user line the new message brings up,
never repeats the companion's previous reply, and remembers the names the
message gives. Pure standard library, no network, deterministic.
