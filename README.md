<h1>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/images/header-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/images/header-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/header-wide-dark.svg">
  <img src="docs/images/header-wide-light.svg" alt="Concurrent File Processing. Six threads, two at a time: six CSV files pass through two calc.sh slots into six result files" width="100%">
</picture>
</h1>

**Concurrent File Processing** is an Operating Systems exercise in Python. Six CSV files hold the numbers from 1 to 60,000. Each file gets its own thread, every prime goes through an external shell script, and a semaphore lets only two of those calls run at once.

[How it works](#how-it-works) · [Run it](#run-it) · [Results](#results) · [The code](main.py)

## How it works

1. **One thread per file.** `main()` starts six threads and waits for all of them with `join()`.
2. **Find the primes.** Each thread reads its file and keeps the prime numbers.
3. **Wait for a free slot.** For each prime, the thread calls `calc.sh`, which adds 2. The semaphore has two slots, so the other threads wait.
4. **Check again.** If the new number is also prime, it stays. `11` becomes `13` and is kept; `50023` becomes `50025` and is dropped.
5. **Write and lock.** The results are sorted and written to a new file that only its owner can read and write (mode `600`).

This is the part that keeps the line in order:

```python
CALC_SEMAPHORE = Semaphore(2)

with CALC_SEMAPHORE:
    result = subprocess.run(
        ["./calc.sh", str(prime)],
        check=True,
        capture_output=True,
        text=True,
    )
```

| Topic | Where to look in [`main.py`](main.py) |
|---|---|
| Threads | `main()` |
| Semaphore and subprocess | `process_row()` |
| File permissions | `process_file()` |
| Prime test | `is_prime()` |

## Run it

You need Linux and Python 3. The first line of `main.py` asks for `python3.13t`, the free-threaded build; the commands below also work with regular Python 3.13.

**1. Get the code**

```bash
git clone https://github.com/einkaf/Concurrent-File-Processing-System.git
cd Concurrent-File-Processing-System
```

**2. Add the two helper scripts.** `calc.sh` and `gencsv.sh` are not part of this repository. These small stand-ins do what `main.py` needs:

```bash
cat > calc.sh <<'EOF'
#!/bin/sh
echo $(( $1 + 2 ))
EOF

cat > gencsv.sh <<'EOF'
#!/bin/sh
for start in 1 10001 20001 30001 40001 50001; do
  end=$((start + 9999))
  seq "$start" "$end" > "$start-$end.csv"
done
EOF

chmod +x calc.sh gencsv.sh
```

**3. Create the input files and start**

```bash
./gencsv.sh
python3 main.py
```

Each thread reports when its file is done, so the order can change from run to run:

```text
Processed 1-10000.csv -> 2-20000.csv (mode 600 set)
Processed 30001-40000.csv -> 60002-80000.csv (mode 600 set)
...
All files processed.
```

## Results

With the input files from above, 6,057 primes go through `calc.sh`, and 811 are still prime after adding 2.

| Input file | Primes found | Primes kept |
|---|--:|--:|
| `1-10000.csv` | 1,229 | 205 |
| `10001-20000.csv` | 1,033 | 137 |
| `20001-30000.csv` | 983 | 125 |
| `30001-40000.csv` | 958 | 124 |
| `40001-50000.csv` | 930 | 114 |
| `50001-60000.csv` | 924 | 106 |

The name of an output file doubles the range of its input: `1-10000.csv` becomes `2-20000.csv`. The numbers inside are not doubled; each one is a prime plus 2.

<details>
<summary><b>Something does not work?</b></summary>

<br>

| Message | Fix |
|---|---|
| `Permission denied: './calc.sh'` | Run `chmod +x calc.sh gencsv.sh` |
| `No such file or directory: './calc.sh'` | Start `main.py` from the folder that holds the scripts |
| `No such file or directory: '1-10000.csv'` | Run `./gencsv.sh` first |
| `python3.13t: No such file or directory` | Start it with `python3 main.py` |

</details>
