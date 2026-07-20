# f01 — The Terminal

Companion repository for the **[f01 — The Terminal](https://thecodingidiot.com/chapters/f01-the-terminal)** chapter on [thecodingidiot.com](https://thecodingidiot.com).

---

## Run the tester

```bash
git clone https://github.com/thecodingidiot-com/f01-the-terminal.git
cd f01-the-terminal
bash test.sh
```

The tester is stateful — it presents one challenge at a time, verifies your work, and advances on a pass. On a fail it stops and prints the reason — fix the issue and run it again.

```text
./test.sh                run (verify current challenge and advance on pass)
./test.sh --solution N   print the solution for challenge N (1–11)
./test.sh --reset        wipe all progress and start from challenge 1
./test.sh --help         full usage and notes
```

`--solution N` can be piped to bash to apply the solution automatically. See `--help` for caveats on challenges 8 and 10.

---

## What the tester checks

1. Navigate to a directory and create a file there.
2. Copy a file, rename the copy, and delete the original.
3. Write an executable shell script that outputs a word.
4. Extract matching lines from a log file using `grep`.
5. Find all files with a given extension and save the sorted list.
6. Build a pipeline to filter, sort, and deduplicate log output.
7. Append a line to a file without overwriting its contents.
8. Terminate a background process by PID.
9. Export an environment variable from `~/.bashrc` and source it.
10. Replace a word in a file using `vim` or `sed`.
11. Install NetHack.

The `~/.bashrc` challenge opens a subshell to verify the export. The background-process challenge verifies the PID is gone; the interactive `jobs`/`fg` flow is self-certified. The script cleans up its scratch directory on a completed run. No third-party test frameworks — pure Bash.

---

## License

[GPLv2](LICENSE) — the tester code is free to read, modify, and redistribute under the same terms.
