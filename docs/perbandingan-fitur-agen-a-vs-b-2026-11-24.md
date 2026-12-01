# Perbandingan detail: (a) research-to-portfolio vs (b) agent-managed rebalancing

> **KOREKSI 1 Des 2026:** deadline resmi per base.org adalah **12 Des 2026 23:59 UTC (= 13 Des 07:59 WITA)**, bukan 5 Des. Angka 5 Des di bawah adalah yang diyakini saat dokumen ini ditulis — dibiarkan sebagai riwayat.
Ditulis chief, 24 Nov 2026 ~01:xx WITA. Diminta Septian 23 Nov 22:38
("Iya perbandingan detail a vs b dlu"). Semua klaim faktual dicek ke
sumber saat menulis: `DESIGN.md`, `README.md`, `config.py`,
`pipeline.py`, `docs/keputusan-fitur-agen-onchain-2026-11-23.md`,
`docs/BASE-STOCKS-MAXXING-RENCANA-KETAT-2026-11-22.md`.
Bila ada angka/link di dokumen ini yang tidak ada sumbernya di bawah,
itu tebakan — laporkan ke chief.

## 0. Ringkasan eksekutif

**Rekomendasi chief: (a) research-to-portfolio, dipasangkan dengan
elemen onchain (i) hash registry — yang dalam praktiknya sama dengan
(ii) aksi agen tercatat, karena output agen (a) adalah brief +
proposal yang di-hash.**

Alasan satu kalimat: (a) adalah penyambungan dari mesin yang sudah
ada dan sudah diaudit; (b) adalah mesin baru dari nol yang
bertentangan dengan batas tertulis prototipe sendiri, dan tidak muat
di jendela 28–30 Nov — apalagi Scope 1 (data Base) sampai dokumen ini
ditulis belum mulai, padahal slotnya 24–27 Nov.

Yang TIDAK diputuskan oleh pilihan (a) vs (b): soal traction. Keduanya
sama-sama simulasi paper selama quote masih simulasi `eth_call`.
Pembeda yang benar-benar menyentuh rubrik traction (dilaporkan 50%,
belum terverifikasi di halaman resmi) adalah elemen onchain, bukan
nama fiturnya.

## 1. Titik awal bersama — apa yang sudah ada

Prototipe v0.3.3, terverifikasi (audit Instinct 9,5/10, ACC tahap
read-only, nol must-fix; live run 23 Nov 00:12: NVDAc + AAPLc keduanya
WATCH, gate 19/19 PASS):

```
ingest (adapter.py)
  -> build_snapshot (pipeline.py)
  -> assess_snapshot: tiga lapis (DESIGN §6) -> reason codes + coverage
  -> decide: ABSTAIN / WATCH / PAPER_PROPOSAL
  -> explain: rangkum alasan + sumber
  -> emit_alert: payload lokal, ID deterministik, dedup
  -> paper record: usulan + snapshot yang mendasarinya
```

Parameter policy (`config.py`, `DESIGN.md` §4 — semuanya eksperimen,
belum tervalidasi): `SIMULATION_NOTIONAL_USD` $10.000,
`MAX_WEIGHT_PER_ASSET` 0,50, `HORIZON_DAYS` / `EXPIRY_DAYS` 7 / 7,
`DEV_WATCH_PCT` 2%, `DEV_ABSTAIN_PCT` 5%, `MIN_INDEPENDENT_POOLS` 2,
`NAV_STALE_HOURS` 24 jam.

Sell-quote adapter v0.3.3 (Aero Metaquoter V3) sudah jalan — TAPI
quote-nya simulasi `eth_call`, BUKAN firm/komitmen eksekusi. Deteksi
partial-fill tiga lapis sudah ada (double-quote probe, sanity
implied-price ±10%, guard batas sqrt TickMath).

Coverage: hanya NVDAc + AAPLc. Venue efektif 1 pool dominan per token
(Aerodrome Slipstream). Pool Uniswap V4 TIDAK ter-cover (~11 pool
NVDAc termasuk ~$130rb likuiditas — batasan yang didokumentasikan,
DESIGN §10).

Exit Score Base adalah redesign, bukan port Solana (DESIGN §6):
reason codes + coverage, bukan angka komposit 0–100; komponen
redemption 20 poin Solana DIHILANGKAN (tidak ada sumber data).

### 1.1 Dua penahan yang sama untuk (a) DAN (b)

`PAPER_PROPOSAL` hari ini tidak terjangkau karena DUA alasan yang
independen — bukan satu. Ini kunci seluruh perbandingan, dan sudah
tertulis di kode (`pipeline.py:1472-1493`, docstring `decide()`):

1. **Gate mati:** `PAPER_PROPOSALS_ENABLED = False`
   (`config.py:269`). Aturan 3 `decide()`: gate mati → WATCH.
2. **Bukti exit simulasi, bukan firm:** aturan 4 `decide()`: layer B
   `simulated_exit_quote_verified` → WATCH
   (`exit_evidence_simulated_not_firm`). Aturan 5: PAPER_PROPOSAL
   HANYA bila quote FIRM verified + semua bersih + gate nyala.
   Invariant tertulis: PAPER_PROPOSAL SELALU mensyaratkan layer B
   verified (firm), bukan simulasi.

Konsekuensinya, sudah tertulis di `README.md:196`: keputusan tetap
**WATCH (`exit_evidence_simulated_not_firm`) meski gate ON.**
Menyalakan gate saja TIDAK menghasilkan satu pun proposal. Siapa pun
yang bilang "(a) tinggal nyalain gate" atau "(b) tinggal tambah
rebalance" sedang mengabaikan penahan kedua.

### 1.2 Yang belum ada sama sekali (untuk keduanya)

- **Scope 1** — coverage Base di poller + universe + web, kalibrasi
  ulang Exit Score Base. Slot rencana: 24–27 Nov. Status saat dokumen
  ini ditulis (24 Nov ~01:xx): BELUM MULAI. Ini berarti jendela
  28–30 Nov sekarang juga menanggung risiko slip Scope 1.
- Fitur agen (a) atau (b). Elemen onchain (baru ada DESAIN, DESIGN §8).
- Video demo, post X, nama proyek final, cek halaman 2 form.
- Materi submit-prep SUDAH ada dan diparkir (`submit-prep/`:
  `draft-form.md`, `draft-post-x.md` 2 varian, `script-demo-video.md`
  6 scene, `form-fields-2026-11-23.md`). Halaman 1 form dicek live
  23 Nov (17 field); halaman 2 belum kelihatan.

## 2. (a) Research-to-portfolio agent

**Definisi:** agen membaca radar setiap hari, menulis brief harian,
dan mengeluarkan usulan portofolio (paper) — bobot per aset, bobot
cash, nominal simulasi, expiry — lengkap dengan alasan yang merujuk
ke snapshot yang mendasarinya.

### 2.1 Yang sudah ada untuk (a)

Hampir seluruh mesinnya:

- `decide()` sudah mengeluarkan struktur PAPER_PROPOSAL
  (`weights`, `cash_weight`, `simulation_notional`, `expiry`) —
  kodenya ada, hanya tidak terjangkau karena dua penahan di §1.1.
- `explain()` sudah merangkum alasan + sumber tanpa menciptakan
  harga/alasan baru — itu isi brief.
- `paper record` sudah menyimpan usulan + snapshot yang
  mendasarinya — itu arsip brief yang bisa diverifikasi.
- `emit_alert` sudah punya payload deterministik + dedup — itu
  ritme harian.
- Parameter portofolio sudah ada sebagai policy: notional $10.000,
  bobot maks 0,50, horizon/expiry 7 hari.

Jadi (a) BUKAN fitur baru dari nol. (a) adalah: ambil output
`decide()` + `explain()` yang sudah ada, bungkus jadi brief harian,
jadwalkan, tampilkan.

### 2.2 Yang harus dibangun untuk (a)

1. **Penyajian brief harian** — format brief (apa yang berubah sejak
   kemarin, keputusan hari ini, alasan + sumber) + penjadwalan
   (cron harian) + tampilan web. Perkiraan: 1 hari kerja.
2. **Keputusan sub-kebijakan (a1) vs (a2)** — lihat §2.3. Ini
   keputusan, bukan kode.
3. **Elemen onchain (i)** — hash brief + proposal ke registry
   (DESIGN §8 sudah ada spesifikasinya). Perkiraan: 0,5–1 hari
   (kontrak registry sederhana + skrip publish + verifikasi).
4. **Demo** — skrip video sudah ada 6 scene; scene brief → proposal
   tinggal diisi dengan output nyata. Perkiraan: 0,5 hari (di luar
   waktu rekam Septian).

Total: ~2–3 hari kerja — muat di jendela 28–30 Nov, dengan catatan
Scope 1 tidak slip jauh.

### 2.3 Sub-keputusan yang tidak bisa dihindari: (a1) vs (a2)

Karena penahan kedua (§1.1) tidak hilang dengan menyalakan gate,
(a) punya dua varian — dan varian ini harus dipilih eksplisit,
bukan dibiarkan implisit:

- **(a1) Brief + proposal di atas bukti simulasi, dilabeli paper
  secara eksplisit.** Proposal dikeluarkan meski quote simulasi,
  dengan label jujur di setiap tampilan: "paper proposal, bukti exit
  simulasi, bukan komitmen eksekusi". Ini butuh perubahan policy
  yang disengaja (relaksasi invariant `decide()` aturan 4–5 untuk
  jalur paper, dengan pencatatan alasan) + ACC eksplisit Septian.
  Demo-able: brief → proposal dengan bobot dan expiry nyata.
- **(a2) Brief saja; proposal tetap terkunci sampai ada quote firm.**
  Tidak ada perubahan policy. Demo menunjukkan brief + keputusan
  WATCH + "belum ada proposal karena bukti exit belum firm".
  Paling konservatif — tapi demo-nya lemah: agen yang tidak pernah
  mengusulkan apa-apa sulit dibedakan dari monitor yang sudah ada.

Rekomendasi chief: **(a1), dengan label paper yang tidak bisa
dilepas.** Alasannya kejujuran, bukan kemudahan: (a1) jujur karena
labelnya melekat di output; (a2) jujur tapi tidak mendemonstrasikan
apa pun yang baru. Yang TIDAK boleh: (a1) tanpa label — itu
mengubah simulasi jadi klaim eksekusi, dan itu overclaim yang sama
kelasnya dengan skor "86/100" yang sudah kita hapus dari Build CMC.

### 2.4 Risiko (a)

- **Risiko utama: label paper dianggap lemah oleh juri.** Mitigasi:
  yang dijual bukan return, melainkan disiplin: setiap proposal
  bisa dilacak ke snapshot + hash onchain (§6). Itu keunggulan yang
  bisa diverifikasi, bukan janji.
- **Risiko jadwal: Scope 1 slip.** (a) butuh data Base yang benar
  dulu; tanpa Scope 1, brief-nya hanya NVDAc + AAPLc (2 aset).
  Mitigasi: brief 2-aset tetap demo-able; kalibrasi ulang bisa
  menyusul sebagai catatan.
- **Risiko kebijakan: relaksasi invariant (a1) harus dicatat
  sebagai keputusan sadar** — bukan diam-diam. Bila Instinct
  keberatan, jatuh ke (a2) dan terima demo yang lebih tipis.

### 2.5 Klaim yang boleh dan tidak boleh dibuat (a)

- BOLEH: "agen membaca radar, menulis brief harian, mengusulkan
  paper portfolio, dan setiap brief + proposal di-hash onchain
  sebelum dievaluasi."
- TIDAK BOLEH: "agen mengelola portofolio", "return", "eksekusi",
  "quote firm" — selama quote masih simulasi.

## 3. (b) Agent-managed rebalancing

**Definisi:** agen mengelola sebuah portofolio (paper atau nyata):
menghitung bobot target dari Exit Score, memicu rebalance saat sinyal
berubah, mengeksekusi/mensimulasikan trade, dan mencatat aksi +
hasilnya dari waktu ke waktu.

### 3.1 Yang sudah ada untuk (b)

**Tidak ada — dan ada satu kalimat yang melarangnya.**

`README.md:252` menulis batas prototipe dengan eksplisit:
"tidak ada autonomous rebalancing." Memilih (b) berarti menulis
ulang batas itu dan DESIGN §3 (policy) — bukan sekadar menambah
fitur, melainkan mengubah apa yang prototipe ini nyatakan tentang
dirinya sendiri.

Yang bisa dipakai ulang dari yang ada: `decide()` (keputusan per
aset), parameter policy (notional, bobot maks), dan sell-quote
adapter (simulasi). Itu komponen, bukan mesin rebalance.

### 3.2 Yang harus dibangun untuk (b) — semuanya baru

1. **Mesin rebalance:** bobot target dari Exit Score → daftar trade
   (jual/beli, ukuran) → eksekusi/simulasi → state portofolio baru.
   Tidak ada satu pun dari ini di repo.
2. **Pemicu + kontrol risiko:** kapan rebalance (ambang deviasi?
   jadwal? perubahan reason code?), cooldown antar rebalance,
   batas drawdown, penegakan bobot maks lintas waktu. Threshold
   2%/5% yang ada adalah threshold *keputusan per aset*, bukan
   pemicu rebalance — pemicu rebalance butuh desain sendiri +
   kalibrasi yang tidak ada datanya.
3. **State lintas waktu:** portofolio yang berevolusi dari hari ke
   hari (holdings, cash, histori aksi). Prototipe hari ini stateless
   per snapshot; `paper record` menyimpan usulan, bukan posisi
   yang berjalan.
4. **Penahan firm-quote, lebih berat:** rebalance adalah *tindakan*
   atas quote. Di atas quote simulasi, setiap "aksi rebalance"
   adalah trade simulasi — dua lapis paper (proposal paper +
   eksekusi paper). Menyebutnya "agent-managed" tanpa eksekusi
   adalah overclaim yang sama yang kita hindari di (a1).
5. **Demo:** butuh bukti deret waktu — portofolio sebelum/sesudah,
   logika pemicu, histori aksi. Dalam video 2–3 menit, (b) jauh
   lebih sulit dibuat terbaca daripada (a), dan deret waktunya
   belum ada: jendela 28–30 Nov hanya memberi 3 hari observasi,
   itu pun kalau mesinnya sudah jalan di hari pertama.

Perkiraan jujur: **4–6 hari kerja** untuk versi minimal yang tidak
malu-maluin — lebih dari jendela 28–30 Nov. Dan itu sebelum Scope 1
+ elemen onchain + QA + submit.

### 3.3 Risiko (b)

- **Risiko jadwal: paling besar.** (b) tidak muat di jendela.
  Konsekuensi realistis: kill-switch 30 Nov terpicu ("integrasi
  Base belum jalan → BERHENTI"), atau submit dengan mesin setengah
  jadi yang tidak lolos QA chief (verifikasi dulu baru lapor).
- **Risiko overclaim: paling besar.** "Agent-managed" tanpa
  eksekusi dan tanpa firm quote adalah klaim yang tidak bisa
  dipertahankan di depan juri yang membaca repo — dan repo ini
  publik.
- **Risiko scope creep:** sekali ada "portofolio yang berjalan",
  pertanyaan berikutnya adalah drawdown, biaya, slippage, pajak,
  dan rebalancing di pasar tutup — semuanya di luar scope dan
  tidak ada datanya.
- **Risiko biaya peluang:** 4–6 hari untuk (b) adalah 4–6 hari yang
  tidak dipakai untuk Scope 1, onchain, QA, dan submit — dan
  Ticko/Draft M menunggu di belakang kill-switch.

### 3.4 Klaim yang boleh dan tidak boleh dibuat (b)

- BOLEH (bila jadi): "agen mensimulasikan rebalance paper dari
  Exit Score, dengan log aksi lengkap."
- TIDAK BOLEH: "agen mengelola portofolio", "rebalancing live",
  "eksekusi di Base" — selama tidak ada eksekusi nyata dan quote
  firm.

## 4. Head-to-head

| Sumbu | (a) research-to-portfolio | (b) agent-managed rebalancing |
|---|---|---|
| Kesesuaian dgn yang sudah ada | Tinggi: `decide()` + `explain()` + `paper record` sudah mengeluarkan proposal | Rendah: tidak ada mesinnya; bertentangan dgn batas tertulis "tidak ada autonomous rebalancing" (`README.md:252`) |
| Pekerjaan yang dibutuhkan | ~2–3 hari: penyajian brief + penjadwalan + onchain hash | ~4–6 hari: mesin rebalance + pemicu + kontrol risiko + state lintas waktu + onchain |
| Muat di jendela 28–30 Nov? | Ya, bila Scope 1 tidak slip jauh | Tidak — dan Scope 1 belum mulai |
| Pasangan elemen onchain | (i) hash registry: brief + proposal di-hash (DESIGN §8 sudah ada spesifikasinya). Ini SEKALIGUS (ii): aksi agen = proposalnya | (ii) aksi rebalance di-hash — tapi aksinya simulasi di atas simulasi; registry membuktikan catatan ada, bukan bahwa sesuatu terjadi |
| Kemudahan demo (video 2–3 mnt) | Mudah: brief → proposal → alasan → hash. Skrip 6 scene sudah ada | Sulit: butuh deret waktu + log aksi yang belum ada |
| Risiko kill-switch 30 Nov | Rendah | Tinggi — kemungkinan besar terpicu |
| Kejujuran klaim | Bisa jujur penuh dgn label paper (a1) | Rawan overclaim ("managed" tanpa eksekusi) |
| Efek ke traction (dilaporkan 50%) | Tidak langsung; traction datang dari elemen onchain, bukan dari nama fitur | Tidak langsung juga — "rebalance" tanpa eksekusi nyata bukan traction |
| Yang dibutuhkan dari Septian | ACC (a1) + wallet/gas untuk registry + video/post/form | Sama + keputusan yang lebih besar soal eksekusi (paper vs nyata) |
| Jalan mundur bila gagal | Jatuh ke (a2): brief saja, tetap demo-able | Tidak ada jalan mundur yang murah — mesin setengah jadi |

## 5. Elemen onchain: (i) vs (ii) — dan kenapa ini keputusan yang lebih penting

Kandidat dari brief keputusan 23 Nov:

- **(i) Prediksi / Exit Score dipublikasi onchain (hash registry).**
  Spesifikasi SUDAH ADA (DESIGN §8): Base Sepolia hash registry
  untuk komitmen snapshot + keputusan paper portfolio + versi
  metodologi. Serialisasi JSON kanonis, SHA-256 seperti
  `snapshot_id`, hash mengikat versi metodologi, expiry 7 hari.
  Tujuan tertulis: membuktikan catatan sudah ada sebelum evaluasi
  hasil — BUKAN membuktikan data benar, return, compliance, atau
  traction. Deploy, transaksi, wallet menunggu gerbang + ACC
  eksplisit.
- **(ii) Aksi agen tercatat di Base.** Ini bukan alternatif dari
  (i) — ini (i) yang diterapkan ke output agen. Untuk (a): setiap
  brief + proposal harian di-hash. Untuk (b): setiap aksi rebalance
  di-hash.

**Jadi pasangan yang koheren adalah (a) + (i)/(ii):** agen
mengeluarkan brief + proposal setiap hari, dan setiap keluaran
dicatat hash-nya onchain. Satu alur, satu cerita untuk juri:
"agen yang bisa diaudit".

### 5.1 Sepolia vs mainnet — jujur soal nilainya

- **Base Sepolia (sesuai DESIGN §8):** gratis, aman, bisa didemo.
  Kelemahan jujur: testnet. Bila rubrik traction menghitung
  aktivitas onchain nyata, hash di Sepolia hampir tidak berbobot.
- **Base mainnet:** registry hanya menyimpan hash — tidak ada dana
  yang bergerak, biayanya hanya gas. Jadi mainnet layak secara
  biaya DAN memberi sinyal traction yang nyata. Yang dibutuhkan:
  wallet Septian (chief tidak pernah pegang seed/private key) +
  gas kecil + ACC eksplisit. Keputusan ini milik Septian, bukan
  chief.
- **Yang tidak boleh diklaim di kedua jaringan:** hash bukan bukti
  data benar, bukan bukti return, bukan bukti traction. Hash
  membuktikan *kapan* catatan itu ada — itu saja, dan itu sudah
  cukup sebagai cerita audit.

## 6. Rencana kerja 28–30 Nov bila (a) dipilih

| Kapan | Apa |
|---|---|
| 28 Nov | Scope 1 selesai (poller + universe + web + kalibrasi Exit Score Base) — ini prasyarat, bukan opsional |
| 28–29 Nov | Penyajian brief harian + penjadwalan; kontrak registry + skrip publish (Sepolia dulu; mainnet bila Septian ACC) |
| 29–30 Nov | Demo video direkam (skrip 6 scene sudah ada); QA chief (verifikasi dulu baru lapor) |
| **30 Nov** | **Kill-switch: Scope 1 + (a) + registry JALAN, atau BERHENTI** |
| 1–3 Des | Uji akhir + QA |
| 4–5 Des | Submit (form + post X + video) |

Bila (a2) yang dipilih (bukan a1), ganti baris 28–29 Nov dengan:
brief saja, proposal tetap terkunci — dan terima demo yang lebih
tipis.

## 7. Keputusan yang dibutuhkan dari Septian

1. **Pilih (a)** — rekomendasi chief. (b) ditolak dengan alasan di
   §3–§4, bukan karena "tidak keren".
2. **Pilih (a1) atau (a2)** — rekomendasi chief: (a1) dengan label
   paper yang melekat. (a1) butuh ACC eksplisit untuk relaksasi
   invariant `decide()` aturan 4–5 khusus jalur paper, dicatat
   sebagai keputusan sadar.
3. **Pilih pasangan onchain: (i) hash registry** — rekomendasi
   chief: ya, dan itu sekaligus (ii).
4. **Sepolia atau mainnet untuk registry** — rekomendasi chief:
   Sepolia dulu untuk membuktikan alur; mainnet bila Septian
   bersedia pakai wallet + gas (biaya hanya gas, tidak ada dana
   bergerak).
5. **Nama proyek final** — draf: "Radar — Exit Radar for Base
   Tokenized Stocks"; rekomendasi Claude: "Exit Radar" saja; nama
   live di radar.omdanny.site: "Exit Radar".

Keputusan 1–2 inilah yang menahan jadwal maju dari 28 Nov
(brief keputusan 23 Nov). Begitu diputuskan, jendela 28–30 Nov
bisa jalan.

## 8. Keputusan Septian — 24 Nov 2026 ~01:51–01:55 WITA (ACC)

- **Fitur agen: (a) research-to-portfolio — ACC.**
- **Sub-kebijakan: (a1) — ACC. KOREKSI:** pesan 01:51 tertulis
  "a2", diklarifikasi pesan 01:55 menjadi "A, A1" — yang berlaku
  adalah (a1): proposal paper boleh keluar di atas bukti exit
  simulasi dengan label paper yang melekat.
- **Elemen onchain: hash registry, jaringan Sepolia — ACC.**
  Mainnet menyusul hanya bila Septian ACC wallet + gas di 1–3 Des;
  mainnet BUKAN prasyarat kill-switch 30 Nov.
- **Nama: SUDAH ACC** (pesan 01:55: "Bukan soal nama, karna sy
  sdh ACC") — **"Exit Radar"**, display submission
  "Exit Radar for Base". Jawaban chief atas pertanyaan nama
  (dicatat di sini): entry CMC bernama **RWA Radar**, bukan
  Exit Radar — nama itu TIDAK dipakai dua kali sebagai nama
  entry. "Exit Radar" muncul di materi CMC hanya sebagai rujukan
  prior work yang jujur ("method know-how carries over from our
  separate Exit Radar prototype", SUBMISSION.md). Entry Base
  bernama "Exit Radar" adalah nama produknya sendiri
  (radar.omdanny.site) + fitur baru yang dibangun selama quest —
  itu justru framing yang sesuai eligibilitas Base (produk live
  boleh, asal fitur baru terkait saham dibangun 13 Nov–5 Des).
  Yang harus dijaga: teks form Base harus membingkainya sebagai
  produk existing + fitur baru (bukan mengklaim seluruh Radar
  sebagai baru), dan kedua entry harus tetap terpisah (repo, kode,
  dan hackathon berbeda — CMC repo baru dgn kode baru; Base repo
  existing dgn fitur baru).

### 8.1 Second opinion DeepSeek atas paket (a)+(a1)+Sepolia — 24 Nov ~01:5x WITA

Verdict lengkap:
`~/workspace/bug-bounty/deepseek-base-paket-a-a1-sepolia-verdict-2026-11-24.md`.
Ringkasannya:

- **(1) (a) benar, tapi kemenangannya semu.** (b) memang tidak
  mungkin dalam 3 hari — dan jangan dibuka lagi. Tapi nilai (a)
  sepenuhnya bergantung pada **Scope 1**. Kalau coverage Base
  belum jalan, (a) jatuh jadi wrapper LLM generik di atas NVDAc /
  AAPLc dan track "Base Stocks" tidak terpenuhi. Keputusan (a)
  memindahkan seluruh risiko ke slot 24–27 Nov, bukan 28–30 Nov.
- **(2) (a1) sebagaimana dirumuskan = overclaim.** Melemahkan
  invariant `decide()` supaya PAPER_PROPOSAL keluar di atas bukti
  simulasi adalah pola klasik "safety property dilonggarkan di
  jendela terakhir karena deadline" — label UI tidak
  menyelamatkan, karena label adalah presentasi sedangkan
  invariant adalah semantik. Audit v0.3.3 sudah mempublikasikan
  "gate proposal MATI". **Rekomendasi DeepSeek: jangan sentuh
  `decide()`.** Keluarkan proposal paper sebagai artefak terpisah
  — tipe sendiri (`RESEARCH_DRAFT` / `ILLUSTRATIVE`), di luar
  state machine `decide()`, tidak pernah menyentuh jalur
  eksekusi, tidak bisa dipromosikan tanpa quote firm. Bila
  refactor itu tidak muat, ambil (a2). Syarat minimum bila tetap
  jalan (a1) versi relaksasi: label machine-readable di data
  (`evidence_class: SIMULATED`, `commitment: false`,
  `gate: OFF`), ikut ter-render di API/export, hash Sepolia
  meng-commit evidence_class itu, plus ADR bertanggal.
- **(3) Sepolia benar, jangan mainnet.** Registry tidak butuh
  mainnet (tidak ada dana bergerak, tidak ada invariant keamanan
  yang diuji). Mainnet hanya menambah beban operasional tanpa
  nilai evaluatif. Satu yang perlu dicek: apakah rubrik juri
  memberi bobot pada deployment mainnet — kalau ya, catat
  sebagai trade-off sadar. Catatan teknis: commit hash di AKHIR,
  setelah metodologi dan prompt freeze; pin seluruh rantai input
  (prompt + versi model + input snapshot), bukan hanya output —
  tanpa itu registry jadi dekoratif karena brief LLM
  non-deterministik.
- **(4) Risiko terbesar yang belum terlihat:** critical path
  adalah 24–27 Nov (Scope 1), bukan 28–30 Nov — framing
  "jendela 3 hari" menyesatkan; kalibrasi Exit Score di atas
  sampel tipis (risiko overfit — jawab jujur "kalibrasi awal,
  N kecil, belum tervalidasi"); kill-switch belum falsifiable —
  tetapkan kriteria lulus operasional SEKARANG; kata "portfolio"
  harus sesuai isinya (bila isinya ranked list, beri nama
  sesuai itu).

### 8.2 Posisi chief sesudah verdict DeepSeek

Chief **SETUJU** dengan reframe DeepSeek. (a1) versi chief
(relaksasi invariant + label) lebih lemah — DeepSeek benar:
label presentasi tidak menyelamatkan semantik, dan diff "gate
dilonggarkan di jendela terakhir" sulit dibela di depan audit
yang sudah mempublikasikan gate MATI. **Usulan chief: (a1')
sebagai pengganti (a1)** — artefak terpisah
RESEARCH_DRAFT/ILLUSTRATIVE di luar state machine `decide()`,
gate tetap OFF, hash Sepolia meng-commit evidence_class.
Poin (1), (3), (4) chief terima penuh — termasuk definisi
operasional kill-switch dan pinning rantai input untuk registry.

### 8.3 Keputusan yang MASIH dibutuhkan dari Septian

1. **(a1') reframe vs (a2) jatuh.** (a1') = proposal paper
   sebagai artefak terpisah di luar `decide()`; (a2) = brief
   saja, proposal tetap terkunci. Ini keputusan yang paling
   menentukan, bersama definisi kill-switch (DeepSeek).
2. **Definisi operasional "Base jalan" untuk kill-switch 30 Nov**
   — kriteria lulus yang bisa diuji (contoh: poller
   mengembalikan ≥N token Base, web menampilkannya, `decide()`
   jalan end-to-end pada fixture Base).
3. **Instinct** — brief chat sudah disiapkan
   (`base-paket-a-a1-sepolia-brief-chat-untuk-instinct-2026-11-24.txt`,
   di `~/workspace/bug-bounty/`); menunggu Septian meneruskan
   karena Instinct hanya terjangkau lewat dia.

### 8.4 Verdict Instinct — 24 Nov 2026 ~02:01 WITA (diteruskan Septian)

Instinct **menerima reframe DeepSeek (a1') dengan satu syarat
fallback ke (a2)**. Alasan reframe: proposal keluar dari dalam
`decide()` atas bukti simulasi itu overclaim; PAPER_PROPOSAL tetap
hanya untuk quote FIRM. Proposal jadi artefak terpisah di luar
state machine, berlabel RESEARCH_DRAFT/ILLUSTRATIVE — tanpa kolom
exit atau PnL yang terbaca seperti hasil nyata. Tetap jadi bahan
portofolio, tanpa merusak integritas gate.

**Syarat fallback:** kalau Scope 1 belum lolos kriteria di bawah
pada checkpoint 30 Nov, kunci ke (a2): brief harian saja, artefak
proposal ditunda. Sepolia: setuju — hash komitmen brief dan
proposal cukup, jangan mainnet.

**Definisi "Base jalan" untuk kill-switch 30 Nov — SEMUA harus
terpenuhi:**

1. Data Base asli masuk otomatis tanpa input manual, minimal
   5 hari berturut-turut. Tiap record punya timestamp dan sumber.
2. Minimal 1 jalur quote berstatus FIRM, dicek silang ke sumber
   independen (selisih dalam toleransi, misal 1% atau kurang),
   minimal 10 sampel.
3. Brief harian ter-generate otomatis minimal 3 hari tanpa
   bantuan manusia, dan bisa direproduksi dari data yang sama.
4. Hash di Sepolia terbukti: ada tx, dan hash bisa diverifikasi
   ulang dari brief.
5. Gate tetap OFF, `decide()` tidak diubah, dan tes membuktikan
   simulasi tidak pernah menghasilkan PAPER_PROPOSAL.

**Aturan kill-switch:** poin 1 atau 2 gagal → Base belum jalan
→ kill-switch jalan. Poin 3–5 tidak menyelamatkan kalau data
aslinya belum ada. **Early exit:** kalau Scope 1 belum jalan di
hari ke-3, putuskan (a2) lebih awal daripada memaksa.

**Checklist satu halaman:** Instinct menyusun
`base-killswitch-checklist-muse-b63737dd.md` (diterima via
upload Septian, `~/workspace/user/files/`; salinan kerja di
`docs/killswitch-checklist-2026-11-24.md` repo ini). Chief
verifikasi: isi checklist cocok poin-per-poin dengan pendapat
Instinct yang diteruskan Septian. **Catatan chief atas dua hal
ketat yang tersirat:**
- Kriteria 1 (5 hari berturut-turut) + checkpoint 30 Nov =
  Scope 1 WAJIB sudah jalan paling lambat **26 Nov** (26–30 Nov
  = tepat 5 hari). Checklist menulis early exit "hari ke-3
  (27 Nov)" — bila dihitung dari mulai kerja 24 Nov, hari ke-3
  adalah **26 Nov**; ambil 26 Nov sebagai tanggal aman.
- Kriteria 2 butuh **jalur quote FIRM yang dibangun** — bukan
  sekadar coverage. Adapter saat ini simulasi `eth_call` saja;
  jalur FIRM adalah item kerja besar di jendela yang sama.

### 8.5 Kesimpulan chief dari kedua pendapat (DeepSeek + Instinct) — 24 Nov ~02:0x WITA

Kedua pendapat **tidak bertentangan — Instinct mengoperasionalkan
reframe DeepSeek.** DeepSeek mendiagnosis (a1 versi relaksasi =
overclaim; risiko pindah ke Scope 1; Sepolia benar; registry butuh
pinning rantai input; hash di-commit terakhir setelah freeze; kata
"portfolio" harus sesuai isi), Instinct meresepkan bentuk
operasionalnya (checklist 5 kriteria + fallback (a2) + early exit
hari ke-3). Chief menerima paket lengkapnya: **(a) + (a1') +
Sepolia + fallback (a2) + kill-switch 5 kriteria.**

Kesimpulan chief: keputusan bukan lagi soal fitur agen — **soal
jadwal.** Scope 1 + jalur quote FIRM adalah critical path, dan
tanggal yang mengikat adalah **26 Nov** (bukan 30 Nov): kriteria 1
(5 hari data) membuat Scope 1 harus hidup 26 Nov, dan kriteria 2
membutuhkan jalur FIRM yang dibangun di jendela yang sama. 30 Nov
hanya checkpoint penilaiannya.

**Klarifikasi tanggal (pertanyaan Septian 02:06): 30 Nov BUKAN
deadline submit.** 30 Nov adalah kill-switch operasional — bila
integrasi Base belum jalan, BERHENTI. Deadline submit resmi
adalah **5 Des 2026 23:59 UTC = 6 Des 07:59 WITA** (form juga
menulis "Ends December 5, 2026, 11:59pm EST" = 6 Des 12:59 WITA;
deadline kerja yang dipakai adalah yang lebih awal, 5 Des 23:59
UTC). Rencana: 28–30 Nov jendela kerja terakhir, 1–3 Des uji
akhir + QA, 4–5 Des submit.
