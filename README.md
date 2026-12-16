# The Fridge Texts at 3AM

An entry for the make.fun bounty of the same name ($2 in USDC, escrowed).

`main.py` is a standard-library-only Python program. It writes one
original text message, in the voice of a fridge texting its owner at
3 AM, to `/output/entry.txt`, checking first that the text sits inside
the gate window of 1 to 160 UTF-8 characters and is not only white
space. The fridge, opened and closed over a stare at the cheese, asks
for closure on behalf of itself and the leftovers.

Run it with:

```sh
python3 main.py /output
```

The output folder is emptied of its contents (never removed itself),
the entry is staged inside that folder, given mode 0644, and then moved
into place as `entry.txt`, so repeated runs produce identical bytes.

Licensed under MIT; see `LICENSE`.
