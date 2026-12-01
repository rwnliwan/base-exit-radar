# Cross-check audit Instinct atas Exit Radar Brief — 1 Des 2026

**Sumber audit yang diuji:** `~/workspace/user/files/exit-radar-brief-audit-penuh.md-151aefd6.txt`
(Instinct, 1 Des 2026 08:02–08:08 WITA, skor 6,3/10, read-only).
**Cross-check oleh:** chief (subagent), 1 Des 2026 ~09:24–10:00 WITA.
**Metode:** VERIFIKASI SAJA. Setiap klaim keras diuji terhadap sumber primer yang dibaca/dijalankan
saat ini (repo lokal `~/workspace/base-exit-radar`, GitHub API, situs live via curl, base.org raw HTML,
`gate.py`, `verify_daily_runs.py`, artefak probe). Tidak ada file repo/situs yang diubah, tidak ada
deploy/push. Uji kontrol hanya di salinan `/tmp`.

**Ringkasan verdict:** dari 10 klaim, **6 TERKONFIRMASI** (1, 2, 5, 7, dan 6-substansi + 3-substansi),
**3 SEBAGIAN** (3, 4, 8, 9 — lihat tabel), **0 TERBANTAH penuh**. Dua kesalahan faktual kecil
ditemukan di audit Instinct: pool track Agentic ditulis $20.000 (resmi $21.000), dan angka gate tanpa-proxy yang ia laporkan sebagai 28/29 bersifat environment-dependent
(lihat Catatan chief di bawah). Keduanya tidak mengubah arah verdict.

## Catatan chief — verifikasi tambahan (1 Des ~10:00 WITA, chief sendiri)

Chief mengulang sendiri klaim-klaim paling berdampak sebelum laporan ini dikirim — hasilnya:

- **Gate (koreksi atas baris klaim 3):** `python3 gate.py` di checkout asli = **29/29**,
  baik dengan env normal maupun sesudah proxy vars di-strip (`env -u http_proxy https_proxy
  HTTP_PROXY HTTPS_PROXY all_proxy ALL_PROXY`) — karena `NODE_USE_ENV_PROXY` di VM ini
  membuat `getproxies()` tetap non-empty sehingga `build_opener` tetap memasang
  `ProxyHandler`. Dengan env sepenuhnya kosong (`env -i`) opener TIDAK punya ProxyHandler
  → subcek `opener_keeps_proxy_handler` gagal. Jadi 28/29 Instinct HANYA ter-reproduksi di
  mesin yang sepenuhnya tanpa variabel `*_proxy`. Defect-nya nyata tapi sempit: tes
  bergantung pada perilaku implisit `build_opener`, bukan `ProxyHandler` eksplisit.
  Arah perbaikan (belum dikerjakan): pasang `ProxyHandler` eksplisit di `adapter.py:149`.
- **Uji kontrol verifier (chief re-run):** salinan `/tmp/ctrl` dengan SEMUA 415 keputusan
  manifest 27 Nov diganti `PAPER_PROPOSAL` + alasan palsu → verifier tetap **24/24 PASS**.
  Run yang sama, jendela 26–30 Nov, FAIL untuk 28/29/30 (`no_daily_manifest`) bila hanya
  memakai manifest publik — mengonfirmasi klaim 1 dari mulut verifier sendiri.
- **Hitung ulang chief:** 26 Nov 405/10, 27 Nov 405/10, 28 Nov 406/9, 29 Nov 406/9,
  30 Nov 405/10; alasan ABSTAIN 398 coverage+reference, 3 coverage saja, 4 reference saja;
  WATCH = 8 `proxy_missing` + 2 `paper_proposals_disabled` (AAPLc, NVDAc).
- **Pool + deadline (chief, raw HTML base.org):** track Agentic Stock Finance
  **$21.000 in prizes**; "complete the submission form by 11:59 PM UTC on December 12, 2026"
  = 13 Des 07:59 WITA.
- **Repo tetap beku:** semua run verifikasi yang menulis `out/gate_results.json` di-restore
  (`git checkout`); `git status` akhir: tidak ada file ter-track yang berubah.

---

## Tabel verdict per klaim

| # | Klaim Instinct | Verdict | Bukti (ringkas; detail di bawah) |
|---|---|---|---|
| 1 | Daily gap: situs tampil data 27 Nov (~80 jam sebelum audit); repo hanya manifest 25–27 Nov; verifier default 26–30 Nov gagal; UI hijau synced tanpa stale marker | **TERKONFIRMASI** | Situs live (fetch 1 Des ~09:24 WITA, HTTP 200, 167.476 byte), baris 123: "● Synced from the public repo — data as of 27 Nov 2026 (daily run)."; kata "stale"/"delayed" = 0 kemunculan. Lokal `out/` punya manifest 24 (3 attempt), 25, 26, 27, 28, 29, 30 — tapi 24/28/29/30 berstatus untracked (`??` di `git status`). GitHub API `contents/out` (103 file): hanya manifest 25, 26, 27 + `gate_results.json`. Verifier default: salinan public-only FAIL 28/29/30 `no_daily_manifest`, window FAIL; `out/` lokal 24/24 PASS, window 2026-11-26..2026-11-30 OK. Penyebab = belum push, bukan run gagal (manifest 28/29/30 trigger `cron`, selesai 23:51 / 23:48 / 00:25 WITA). |
| 2 | Reproducibility: 415 snapshot/hari untuk 26+27 tidak ada di repo; README mengaku snapshot lokal tidak dikomit; verifier 24/24 cek struktur, bukan hitung ulang | **TERKONFIRMASI** | Uji kontrol di `/tmp/ctrl`: SEMUA 415 keputusan manifest 27 Nov diganti jadi `PAPER_PROPOSAL` + alasan `alasan_palsu_kontrol` → verifier tetap **24/24 PASS** untuk 27 Nov. `verify_daily_runs.py` (449 baris): 24 cek bernama semuanya struktural (lihat daftar di bawah); satu-satunya sentuhan keputusan adalah baris 85 `if not rec.get("decision")` — sekadar ada/tidak. Manifest tidak memuat field harga/median/quote; `source` = URL/alamat, `coverage` = hitungan + `missing_fields`. README.md:100–105: "Per-token snapshots/decisions/paper records are **not** committed"; `.gitignore:6`: "per-run artifacts (local only, never committed)". Lokal ada 3.756 snapshot + 3.756 decision file; yang ter-track di `out/` hanya 115 file (62 di antaranya snapshot_/decision_ sampel v0.3.x). |
| 3 | Gate 29/29 bergantung lingkungan: tanpa proxy 28/29, satu subcek menuntut ProxyHandler terpasang; dummy proxy → 29/29; file `gate_results.json` dukung 29/29 historis 28 Nov | **SEBAGIAN** (substansi benar; angka run ini 27/29, bukan 28/29) | Run segar `python3 gate.py` di salinan `/tmp/gate-full` TANPA proxy env: **27/29 PASS**. Gagal: `git_commit_40_hex` (artefak salinan tanpa `.git` — bukan defect produk) + `opener_keeps_proxy_handler` (yang asli). Dengan proxy env, run sebelumnya: 28/29 (sisa hanya artefak git). Jadi pada checkout asli dengan `.git`, tanpa proxy = 28/29 — konsisten dengan Instinct. Mekanisme terverifikasi dari stdlib CPython 3.12.3: `build_opener` memasang `ProxyHandler()`, tapi `ProxyHandler.__init__` hanya membuat method `scheme_open` untuk key di `getproxies()`, dan `OpenerDirector.add_handler` hanya menyimpan handler yang punya minimal satu method `*_open` yang dikenali (protocol = sebelum underscore pertama) — tanpa proxy env nyata (http/https/ftp), ProxyHandler diam-diam terbuang dari opener. Subcek: `gate.py:3705` (`opener_keeps_proxy_handler`), tes `s1d_option_a_keepalive` (`gate.py:3618`). `out/gate_results.json` di repo: passed 29, failed 0, total 29, `run_at` 2026-11-28T07:42:14Z (= 15:42 WITA; commit "Post-freeze fixes…" 15:42:22 WITA). Catatan kecil: README.md:34 menulis gate "re-run 28 Nov 13:48 WITA" — tidak cocok dengan `run_at` 15:42 WITA di file (kemungkinan run 13:48 tertimpa run 15:42). |
| 4 | Base integration: RPC replay 22/22; live NVDAc $152.635 block 64465649 + AAPLc $354.17, keduanya WATCH (proposal gate disabled) | **SEBAGIAN** (konten byte-exact; skor 22/22 tidak stabil dari VM ini) | `verify_rpc_replay.py` (18 file `evidence/rpc` + 4 pencocokan amount_out = 22 cek), 3 run berturut-turut dari VM ini: **19 ok/3 bad, 17 ok/5 bad, 15 ok/7 bad** — SEMUA gagal = transport error (`Remote end closed connection without response`, `IncompleteRead`), **NOL `result_mismatch`**; file yang gagal berbeda tiap run. curl POST ulang request `AAPLc_block.json` (eth_getBlockByNumber, block pin 0x3a0c5cc) ke mainnet.base.org: cocok dengan saved 3/3. Penyebab: `verify_rpc_replay.py` memakai `urllib.request.urlopen` polos tanpa opener keep-alive (rentan IncompleteRead lewat egress proxy; curl stabil). Live quote (run saya 1 Des 09:32–09:34 WITA, `/tmp/gate-full`, tanpa key/wallet/tx): **NVDAc median $152.0245, block 64491279**, fetched 2026-12-01T01:32:33Z, decision WATCH (`paper_proposals_disabled`), quote `simulated_verified`; **AAPLc median $354.24, block 64491993**, fetched 01:34:20Z, decision sama. vs Instinct 08:05: NVDAc $152.635 block 64465649; AAPLc ~08:07 $354.17 — pergerakan harga wajar (NVDAc −0,4%, AAPLc +0,02%). Laju blok terukur: 305 blok/62 dtk ≈ 4,9 blok/dtk — konsisten dengan selisih 25.630 blok selama 87 menit. Catatan: panel evidence situs menampilkan nilai run 23 Nov (AAPLc median $349.565, block 60868044) dengan header eksplisit "Exit evidence — simulation run, 23 Nov 2026" — jujur soal tanggalnya, tapi angkanya bukan data 27 Nov. |
| 5 | Coverage recount: 26+27 ABSTAIN 405 / WATCH 10 / PAPER_PROPOSAL 0; alasan ABSTAIN 398 coverage+reference, 4 reference saja, 3 coverage saja; 8 WATCH proxy_missing + AAPLc/NVDAc gate-held | **TERKONFIRMASI persis** | Hitung ulang dari `tokens[].coverage` + `decision` manifest lokal (skrip Python, `json.load` per manifest): 26 Nov ABSTAIN 405 / WATCH 10 / PAPER_PROPOSAL 0; alasan ABSTAIN 398 coverage+reference, 3 coverage saja, 4 reference saja; WATCH = 8 `proxy_missing` + AAPLc/NVDAc `paper_proposals_disabled`. 27 Nov identik. Tambahan (bila ada lokal): 28 Nov ABSTAIN 406 / WATCH 9 (MSFTc pindah ke ABSTAIN); 29 Nov 406/9 (alasan `nav_stale_off_hours`, akhir pekan); 30 Nov kembali 405/10. Catatan narasi: kalimat README yang dipersoalkan Instinct ("The two WATCH tokens with simulated exit evidence (NVDAc, AAPLc) are held at WATCH…") tidak mengklaim 405 lainnya abstain karena dua token itu — bagian "Why 405 ABSTAIN" (398+4+3) dan tabel status (10 WATCH) menjelaskannya secara terpisah. Koreksi narasi yang diminta Instinct bersifat minor. |
| 6 | Track fit: agen research tanpa trading tercakup ("research, earn OR trade"); pool track Agentic $20.000 | **TERKONFIRMASI, dengan koreksi angka: pool $21.000, bukan $20.000** | `base.org/stocksmaxxing` raw HTML (curl, HTTP 200, 287.485 byte): track "Agentic Stock Finance" — "Build agents that research, earn or trade around tokenized stocks in novel ways"; hadiah **$21.000** (muncul 1×; $61.000 Meme, $23.000 Programmable Stock Markets, total $100.000+). Jadi angka Instinct $20.000 meleset $1.000. Deadline di halaman yang sama: "complete the submission form by 11:59 PM UTC on December 12, 2026" = 13 Des 07:59 WITA. Rules resmi (`/rules`, fetch HTTP 200, 211.023 byte): Quest Period "begins on November 5, 2026 and ends December 12, 2026"; tiga track tercantum; klausa pre-existing work ada (1 kemunculan "pre-existing"). |
| 7 | Firm quotes: 0 firm dari 5 vendor, 12 sampel no-key + 8 keyed; situs bedakan simulasi vs firm; gate simulation-never-proposal lolos | **TERKONFIRMASI persis** | `evidence/firm_quote_probes_2026-11-24.json`: 12 sampel, `samples_firm: 0`; vendor odos 4, kyber 4, uniswap 4 — semua `TIDAK_FIRM` (timeout, 429, 530, 401, RemoteDisconnected). `evidence/firm_quote_probes_keyed_2026-11-24.json`: 8 sampel, `firm_candidates: 0`; 0x 4 (semua 422 `SELL_TOKEN_NOT_AUTHORIZED_FOR_TRADE`), 1inch 4 (200/400 tapi `TIDAK_FIRM`). Total 5 vendor, 20 sampel, 0 firm. Situs (baris 142–143, 226–230): "The 24 Nov firm-quote probe across 5 DEX-aggregator vendors (KyberSwap, Odos, Uniswap, 0x, 1inch) produced **0 firm quotes**." + "Simulation, not firm quotes. Sell-quotes are on-chain eth_call simulations — no execution commitment, no firm price." + "Proposal gate: OFF." + "Firm quotes: 0 of 5 vendors tested". Gate: `g5_simulation_never_promoted_to_firm` (`gate.py:2068`) lolos dalam `gate_results.json` 29/29; run gate segar saya: `s1g_simulation_never_paper_proposal` 18/18. |
| 8 | Dokumen: README deadline 5 Des (resmi 12 Des 23:59 UTC = 13 Des 07:59 WITA); V4 "tidak dicakup karena format alamat" vs kode punya jalur canonical V4 + gate V4 lolos vs manifest 0 V4; LICENSE MIT "Irwan Liwan"; checkpoint 30 Nov belum direkonsiliasi vs README 28 Nov | **SEBAGIAN** (V4 + LICENSE + checkpoint stale terkonfirmasi; "deadline 5 Des" benar untuk dokumen lama, TIDAK ada di README saat ini) | **LICENSE — TERKONFIRMASI:** `LICENSE` baris 3: "Copyright (c) 2026 Irwan Liwan". **V4 — TERKONFIRMASI substansi:** README.md:138–140: "Uniswap V4 pools are not in coverage — a V4 pairAddress is a 32-byte poolId, not a contract address, so it is rejected as `invalid_address`. ~11 NVDAc pools in the evidence (including ~$130k liquidity) are V4." Kode PUNYA jalur canonical V4: `pipeline.py:53–83` (klasifikasi poolId 66 karakter → `{"protocol": "uniswap_v4"}`), `:875–898` (`verify_v4_pool` via StateView.getSlot0), `:1104–1120` (klasifikasi + verifikasi dalam coverage). Gate punya subcek V4 yang lolos: `classify_v4` (`gate.py:2786`), `nvdac_v4_usdc_two_pools_92k` (`:2831`), `v4_verify_*` (`:3819–3860`), `s1c_v4_canonical_identity` 46/46 PASS (run segar saya). Manifest 26–30 Nov: **counted v4 = 0 setiap hari** (v3 13–16, n/a 83–117); pool V4 terlihat tapi ditolak sebagai `v4_onchain_unverified` (verification_error http_400): 76–90/hari di 28–31 token; NVDAc 10–12/hari — jadi hitungan "~11 NVDAc" di README akurat, tapi alasan penolakan yang ditulis README (`invalid_address`) sudah STALE; alasan aktual di manifest adalah `v4_onchain_unverified`. **Deadline 5 Des — nuansa:** grep seluruh README untuk deadline/December TIDAK menemukan "5 Dec" — README hanya memuat periode Quest "5 Nov – 12 Dec 2026" (baris 60). Tapi "5 Des" MASIH ADA di dokumen lama lain: `submit-prep/draft-form.md:11`, `submit-prep/form-fields-2026-11-23.md:6,38` ("Ends December 5, 2026, 11:59pm EST" — teks kondisi di dalam form Google itu sendiri), `docs/killswitch-checklist-2026-11-24.md:34` ("Deadline tetap **5 Des**"), `docs/brief-instinct-muse.md:159`. Jadi klaim Instinct benar untuk "dokumen lama", keliru bila dibaca sebagai "README saat ini". Deadline resmi 12 Des 23:59 UTC = 13 Des 07:59 WITA terkonfirmasi dari base.org (klaim 6). **Checkpoint — TERKONFIRMASI stale:** README header "Current status (verified 28 Nov 2026)", tabel status hanya mencantumkan run 26 + 27 Nov, sementara baris 41 mengklaim "The counted streak is 26–30 Nov; the checkpoint is 30 Nov" — tidak ada hasil checkpoint 30 Nov yang tercatat di README maupun di `docs/killswitch-checklist-2026-11-24.md` (dokumen itu hanya berisi rencana/kriteria, tanpa bagian hasil). |
| 9 | Demo/UI: desktop + 390px baik; tanpa link X/YouTube di situs; X hidup (video 125,733 dtk, 21 views); YouTube hidup (177,081 dtk, 4 views); klaim "audit 9.8/10" tanpa atribusi/tautan | **SEBAGIAN** (yang bisa dicek dari mesin ini terkonfirmasi; X + YouTube TAK TERVERIFIKASI; layout 390px tidak di-render ulang) | Situs (167.476 byte): **0** kemunculan `x.com`/`twitter.com`/`youtube` sebagai href ✓. Klaim audit ADA tanpa atribusi: baris 194 `<p class="mut">Independent audit 9.8/10, 0 must-fix. RPC replay 22/22. Gate 29/29 (re-run 28 Nov 2026). Daily briefs automated 25–27 Nov (26–27 Nov: 415/415, ABSTAIN 405 / WATCH 10).</p>` — tidak ada nama reviewer/tautan di teks sekitarnya ✓ (catatan: paragraf yang sama JUJUR soal rentang "25–27 Nov"). Layout desktop/390px: **tidak di-render ulang dalam cross-check ini** (hanya fetch HTML via curl; tidak ada run Playwright) — klaim kerapian layout Instinct tidak dikonfirmasi/dibantah di sini. **YouTube** `uVDhSkgyIwQ`: yt-dlp GAGAL — bot-check ("Sign in to confirm you're not a bot") sesudah 3× retry proxy `RemoteDisconnected` → durasi 177,081 dtk / 4 views **TAK TERVERIFIKASI**, jangan dipaksa. **X:** diblokir dari mesin ini → seluruh klaim X (post hidup, tag @buildonbase, video 125,733 dtk, 21 views, reply berisi site/repo) **TAK TERVERIFIKASI**; hanya pemilik akun (Alex/Septian) yang bisa memverifikasi. |
| 10 | Compliance: form/identitas/track/deklarasi build-new tidak terverifikasi; diff vs radar.omdanny.site tidak dilakukan; tidak ada verdict eligibility | **TAK TERVERIFIKASI** (bukan verdict — dicatat sebagai batas pembuktian) | Form final, track terpilih, identitas entrant, deklarasi build-new: **Alex-only**, tidak dapat dicek dari mesin ini. Diff penuh vs `radar.omdanny.site` / repo `radar-tokenized-stocks`: **TIDAK dilakukan** dalam cross-check ini. Yang bisa dicatat dari sumber resmi: rules `/rules` mengizinkan pre-existing work bila form menjelaskan apa yang dibangun selama periode Quest; FAQ base.org: "Winners are subject to identity verification and applicable tax obligations", "projects that enable trading for US users are not eligible", peserta 18+. README.md:56–60 mengklaim "Everything in this repo … was built during the Base Stocks Maxxing Quest period (5 Nov – 12 Dec 2026)" dan repo di-split 23 Nov 2026 dari `rwnliwan/radar-tokenized-stocks` — klaim ini sendiri belum diuji terhadap diff. |

---

## Detail pendukung

### Verifier 24/24 — daftar lengkap cek (dari output run lokal, `verify_daily_runs.py`)
`manifest_schema_version, run_id_present, run_date_present, trigger_known, no_manual_input,
scheduler_config_present, scheduler_timezone_wita, git_commit_present, schema_version_matches_config,
config_hash_matches_config, universe_version_matches_config, input_hash_universe_manifest,
input_hash_evidence_files, run_times_present, run_started_before_finished,
run_attributed_to_start_date_wita, session_window, run_market_session_present, tokens_nonempty,
ok_records_have_fetched_at_and_source, error_records_carry_error, token_market_session_present,
minimum_usable_at_least_one_complete_token, summary_usable_consistent`.
Semuanya memeriksa keberadaan/konsistensi metadata. Tidak satu pun menghitung ulang keputusan,
median, atau harga. `_session_window_check` (`verify_daily_runs.py:140–191`) butuh `pipeline.py` +
`adapter.py` (import di dalam fungsi) — itulah mengapa salinan uji kontrol harus menyertakan keduanya.

### Manifest — waktu selesai (WITA) + status git
| Manifest | Selesai (WITA) | Trigger | Status git |
|---|---|---|---|
| 25 Nov | 25 Nov 00:59:44 | cron | tracked (commit 28 Nov 13:57) |
| 26 Nov | 26 Nov 23:52:56 | cron | tracked |
| 27 Nov | **28 Nov 00:01:25** | cron | tracked |
| 28 Nov | 28 Nov 23:51:29 | cron | **untracked (`??`)** |
| 29 Nov | 29 Nov 23:48:25 | cron | **untracked (`??`)** |
| 30 Nov | 1 Des 00:25:56 | cron | **untracked (`??`)** |

Jarak audit (1 Des 08:02 WITA) ke selesai manifest 27 (28 Nov 00:01:25) = **80 jam 00 menit** — angka "~80 jam" Instinct tepat.
`git log` manifest 27: commit 28 Nov 13:57 "docs: publish daily manifests 25-27 Nov + review update for Instinct".
`git log` gate_results.json: commit 28 Nov 15:42 "Post-freeze fixes from Instinct review (before submit)".

### Gate — run segar tanpa proxy env (`/tmp/gate-full`, salinan repo)
27/29 PASS. Yang lolos antara lain: `quoter_adapter` 26/26, `quoter_g1_g6` 44/44,
`s1g_simulation_never_paper_proposal` 18/18, `s1b_venue_filter_session` 43/43,
`s1c_v4_canonical_identity` 46/46, `s1d_session_retry_incompleteread` 28/28.
Gagal: `s1d_daily_manifest_verify` 24/25 (`git_commit_40_hex` — artefak salinan tanpa `.git`),
`s1d_option_a_keepalive` 6/7 (`opener_keeps_proxy_handler` — defect portabilitas yang dimaksud Instinct).

### V4 — hitung per manifest (dari `tokens[].coverage`)
| Hari | counted v4 | counted v3 | n/a | ditolak `v4_onchain_unverified` | token terdampak | NVDAc: counted | NVDAc: ditolak V4 |
|---|---|---|---|---|---|---|---|
| 26 Nov | 0 | 15 | 117 | 90 | 31 | v3 1, v4 0 | 11 |
| 27 Nov | 0 | 15 | 109 | 84 | 30 | v3 1, v4 0 | 12 |
| 28 Nov | 0 | 13 | 112 | 82 | 31 | v3 1, v4 0 | 11 |
| 29 Nov | 0 | 14 | 83 | 76 | 28 | v3 1, v4 0 | 10 |
| 30 Nov | 0 | 16 | 111 | 86 | 30 | v3 1, v4 0 | 10 |

### Live quote — perbandingan Instinct vs cross-check
| Token | Instinct (1 Des ~08:05 WITA) | Cross-check (1 Des 09:32–09:34 WITA) |
|---|---|---|
| NVDAc | median $152.635, block 64465649, WATCH | median **$152.0245**, block **64491279**, WATCH (`paper_proposals_disabled`), quote `simulated_verified` |
| AAPLc | median $354.17, WATCH | median **$354.24**, block **64491993**, WATCH (alasan sama) |

---

## 5 temuan terpenting

1. **Daily gap itu nyata dan penyebabnya sepele: manifest 28/29/30 ada di lokal tapi belum pernah di-push.**
   Ketiga run cron sukses 415/415 (selesai 23:51, 23:48, 00:25 WITA) dan masih berstatus untracked
   di `git status`. Publik (repo GitHub + situs yang fetch dari repo publik) berhenti di 27 Nov.
   Perbaikan Instinct sudah tepat arahnya: publish run yang memang ada, atau tandai stale dengan jujur —
   dan jangan membuat ulang histori seolah berjalan tepat waktu.
2. **"Reproducible" memang terlalu luas — uji kontrol membuktikannya secara definitif.**
   Verifier tetap 24/24 walau SEMUA 415 keputusan diganti PAPER_PROPOSAL + alasan palsu. Verifier
   adalah pemeriksa struktur/integritas metadata, bukan replay. Klaim harus disempitkan (atau
   bundle input immutable + replay policy diterbitkan). Ini temuan terkuat kedua setelah daily gap.
3. **Gate 29/29 punya defect portabilitas nyata (keepalive/ProxyHandler), tapi bukan defect produk.**
   Satu subcek gagal di mesin tanpa proxy env karena perilaku stdlib `urllib` — bukan karena
   salah harga. Perbaikan Instinct (assertion conditional / fixture proxy eksplisit) tepat.
   Angka historis 29/29 di `gate_results.json` didukung file repo.
4. **V4: README, kode, dan manifest bercerita tiga hal berbeda.**
   README bilang V4 ditolak `invalid_address`; kode punya jalur canonical V4 lengkap (klasifikasi
   poolId + verifikasi StateView + gate 46/46); manifest menunjukkan V4 ditolak sebagai
   `v4_onchain_unverified` (http_400) dan 0 V4 pernah masuk coverage dalam 5 hari. Hitungan "~11
   pool V4 NVDAc" di README akurat (10–12/hari). Yang perlu diperbaiki adalah narasi + alasan
   penolakan, bukan kodenya.
5. **Dokumen menyimpan dua tanggal yang saling bertentangan, dan LICENSE memakai nama berbeda.**
   Dokumen lama (`submit-prep/`, `docs/killswitch-checklist-2026-11-24.md:34`) masih memuat deadline
   5 Des — yang berasal dari teks kondisi form Google ("Ends December 5, 2026, 11:59pm EST") —
   sementara rules resmi menyebut Quest berakhir 12 Des 2026 dan form ditutup 12 Des 23:59 UTC
   (= 13 Des 07:59 WITA). README sendiri tidak memuat "5 Des", tapi statusnya stale (terverifikasi
   28 Nov; tabel hanya 26+27 Nov; hasil checkpoint 30 Nov tidak tercatat di mana pun).
   LICENSE: "Copyright (c) 2026 Irwan Liwan" vs kanal demo Septian Panjaya — Instinct benar bahwa
   ini soal konsistensi form/identitas, bukan bukti pelanggaran; verifikasinya Alex-only.

## Komentar atas skor 6,3/10 (judgment, bukan klaim keras — tidak "diverifikasi")
Pengurang skor terbesar bersandar pada fakta terverifikasi: keandalan daily 4,5 (klaim 1
TERKONFIRMASI), reproducibility 5,0 (klaim 2 TERKONFIRMASI), dokumen 5,5 (klaim 8 SEBAGIAN —
V4/LICENSE/checkpoint stale terkonfirmasi). Dua kesalahan faktual kecil di audit (pool $20.000 vs
resmi $21.000; "deadline 5 Des" yang tidak ada di README saat ini, meski ada di dokumen lama)
tidak mengubah arah skor. Satu nuansa yang meringankan: situs sendiri jujur soal rentang di
paragraf yang sama dengan klaim audit ("Daily briefs automated 25–27 Nov"), dan panel evidence
memberi tanggal eksplisit "simulation run, 23 Nov 2026" — jadi masalahnya adalah indikator
freshness di baris status ("● Synced … data as of 27 Nov") yang tanpa penanda stale, bukan
penyembunyian rentang data.

## Yang masih TAK TERVERIFIKASI
- **X (seluruhnya):** post submission hidup, tag @buildonbase, durasi video 125,733 dtk, 21 views,
  reply berisi site/repo — X diblokir dari mesin ini; hanya pemilik akun (Alex/Septian) yang bisa
  memverifikasi.
- **YouTube `uVDhSkgyIwQ`:** durasi 177,081 dtk / 4 views per Instinct — yt-dlp kena bot-check
  ("Sign in to confirm you're not a bot") sesudah proxy `RemoteDisconnected`; tidak dipaksa.
- **Layout desktop + 390px:** tidak di-render ulang (hanya fetch HTML); klaim kerapian Instinct
  tidak dikonfirmasi/dibantah di sini.
- **Form final / track / identitas entrant / deklarasi build-new:** Alex-only.
- **Diff vs radar.omdanny.site / repo `radar-tokenized-stocks`:** tidak dilakukan; klaim README
  "semuanya dibangun selama periode Quest" belum diuji.
- **Replay 22/22 sebagai skor stabil:** konten byte-exact (0 `result_mismatch` dalam 3 run;
  curl cocok 3/3), tapi skor 22/22-nya sendiri tidak terreproduksi dari VM ini saat ini
  (19/22, 17/22, 15/22 — semua gagal transport, file berbeda tiap run).
- **Live 415-token daily run, stress/load, pentest, scheduler host/cron, alert delivery:**
  tidak diuji (sama seperti batas audit Instinct).

## Scratch / salinan uji (hanya /tmp — hilang saat VM restart)
- `/tmp/gate-full` — salinan repo 104MB untuk run gate + live quote (tanpa `.git`).
- `/tmp/ctrl` — salinan manifest 27 Nov + verifier, keputusan dipalsukan untuk uji kontrol.
- `/tmp/verif-pub` — salinan public-only (manifest 25–27) + verifier.
- `/tmp/exit-site.html` (167.476 byte), `/tmp/base-stocks.html` (287.485 byte),
  `/tmp/base-rules.html` (211.023 byte) — fetch mentah 1 Des ~09:24–09:50 WITA.
- `/tmp/replay2.txt`, `/tmp/replay3.txt` — output run replay ke-2/ke-3.
