# LEDGER — rubiks-cube-solver-01-run-20261129

## Build (builder 7c480eac, 29 Nov 2026)
- Solver two-phase Kociemba ditulis sendiri dari nol (Node 22, tanpa dependensi): model cubie, koordinat twist/flip/slice/permutasi, move table + pruning table BFS dibangun saat startup (~1,5 dtk), pencarian IDA* two-phase dengan cutoff node budget 300 jt node total, tanpa baca jam/env. Pencarian 3 orientasi (sumbu U/D, R/L, F/B) lewat rotasi facelet 3D.
- File: main.ts (25.733 B), LICENSE MIT, .makefun/owner.json (wallet akun). Ukuran repo 26.864 B, jauh di bawah cap 1 MiB.
- LICENSE ditambahkan parent (salinan teks MIT standar entri lain, Copyright 2026 Lukman Nurhakim) — builder tidak menyertakannya.

## Grading (lokal, grade-local --driver process)
- Skor practice: 706.888 (baseline house 564.967; +141.921 / +25,1%). passed=1, 10/10 instance terjawab. Rata-rata 18,7 langkah: i001 16, i002 19, i003 16, i004 20, i005 17, i006 20, i007 20, i008 19, i009 20, i010 20.
- Determinisme: dua eksekusi "reproduced byte for byte". Wall time per run ~14 dtk (jauh di bawah wall 60 dtk).
- Kurva budget: 100M node → 653.831; 300M → 706.888; 1B → 711.750 (sudah di floor). Dipilih 300M demi margin waktu.
- Bug diperbaiki saat uji: typo facelet FL [21,40]→[21,41]; urutan array order di subsetGet untuk fromEnd.
- Deadline: 2 Des 2026 19:00 WIB. Hadiah $175 untuk 50 tempat. Kuota: 0 terpakai untuk lomba ini; 1 slot dicadangkan untuk versi final — entri ini satu-satunya submit yang direncanakan.

## Submission

- Submission: 01a22762-a7c0-7367-86e5-4b1cd3d91ead
- Commit: f3f387ff6d766019ce8542b988a248c5323ddbb9
- Repo: https://github.com/lukmannurh/rubiks-cube-solver-01-run-20261129
- Claim code: AF-NMH8J-N8D7T-M0C8G-DK4T9
- Submitted: 2026-11-29T12:58:44.315Z (parent pipeline)
