<div align="center">

# 🤖 wowo

### My wowo — asisten AI pribadi ipongjkbase

Agent riset · bot Telegram beringatan · toolkit testnet · web satu file

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent-1C3C3C)
![MCP](https://img.shields.io/badge/MCP-tools-6E56CF)
![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)
![Testnet](https://img.shields.io/badge/FLOP-testnet-F7931A)
![Secret](https://img.shields.io/badge/secret-tidak%20disertakan-success)

</div>

---

Kumpulan hasil kerja **ipongjkbase + wowo** (Desember 2026): tool-tool kecil yang
benar-benar dipakai sehari-hari — bukan pajangan. Semua kredensial disaring total;
tidak ada mnemonic, token, wallet, atau API key di repo ini.

## 📑 Daftar Isi

- [✨ Isi Repo](#-isi-repo)
- [🗂️ Struktur](#️-struktur)
- [🚀 Cara Pakai](#-cara-pakai)
- [🔐 Keamanan](#-keamanan)
- [📌 Catatan](#-catatan)

## ✨ Isi Repo

| Folder | Isi | Highlight |
| --- | --- | --- |
| [`agents/`](agents/) | Agent riset | LangGraph + MCP (fetch/filesystem) + DeepSeek free; topik → laporan Markdown bersumber |
| [`telegram-bot/`](telegram-bot/) | Bot [@wowomuse_bot](https://t.me/wowomuse_bot) | Mem0 lokal (fastembed + Qdrant) + routing LangGraph: `/ingat`, `/lupa`, chat biasa |
| [`flop-testnet-toolkit/`](flop-testnet-toolkit/) | Toolkit FLOP testnet | Watcher refill faucet, script sesi inference, tutorial klaim dari IP sendiri |
| [`web/wowo-owi/`](web/wowo-owi/) | Web wowo × owi | Satu file HTML: chat, kabar, ide/saran, panel gambar/video |
| [`gasok-termux/`](gasok-termux/) | Launch token via Termux | GIWA Sepolia testnet; private key diketik lokal, tidak disimpan |
| [`docs/`](docs/) | Catatan | Fokus mingguan + daftar skill video dari GitHub |

## 🗂️ Struktur

```text
wowo/
├── agents/                  # agent riset (LangGraph + MCP)
│   ├── riset.py
│   └── README.md
├── telegram-bot/            # bot Telegram beringatan (Mem0 + LangGraph)
│   └── bot.py
├── flop-testnet-toolkit/    # watcher + sesi + tutorial FLOP testnet
│   ├── flop_faucet_watcher.py
│   ├── flop-session.sh
│   ├── flop-faucet-loop-laptop.sh
│   └── tutorial-klaim-faucet-flop.md
├── web/
│   └── wowo-owi/
│       └── index.html       # web satu file, siap deploy statis
├── gasok-termux/            # launch token dari HP (Termux)
│   └── launch_gasok.py
└── docs/                    # catatan fokus + skill video
```

## 🚀 Cara Pakai

> Sebagian script lahir di workspace wowo dan membaca kredensial dari vault/file
> lokal pemiliknya. Sesuaikan path + isi kredensialmu sendiri sebelum menjalankan.

**Agent riset** — topik jadi laporan:

```bash
python agents/riset.py "harga kopi arabika Indonesia"
# atau dengan URL sumber langsung:
python agents/riset.py "topik" https://contoh.com/artikel
```

**Bot Telegram** — ingatan lokal, tanpa key eksternal untuk memorinya:

```text
/ingat nama kucing saya Mochi   → disimpan ke Mem0 lokal
/lupa                           → ingatan dihapus
chat biasa                      → dijawab + ingatan relevan disisipkan
```

**FLOP testnet** — klaim selalu dari IP sendiri, jangan dari VPS bersama:

```bash
# pantau refill faucet
python flop-testnet-toolkit/flop_faucet_watcher.py
# panduan lengkapnya:
cat flop-testnet-toolkit/tutorial-klaim-faucet-flop.md
```

**Web wowo × owi** — buka langsung atau deploy statis (mis. Cloudflare Pages):

```bash
open web/wowo-owi/index.html
```

**Gasok Termux** — di HP, key tidak pernah meninggalkan perangkat:

```bash
pkg install python && pip install web3 requests
python gasok-termux/launch_gasok.py
```

## 🔐 Keamanan

- ❌ Tidak ada mnemonic / seed phrase / private key
- ❌ Tidak ada token bot, API key, atau file wallet/keystore
- ❌ Tidak ada curl klaim bertanda tangan atau backup ZIP
- ✅ `.gitignore` memblokir `.env`, `wallet.json`, `did-key.json`, token, dan data memori lokal
- ✅ Semua secret diisi sendiri oleh pemilik di mesin masing-masing

Kalau menemukan kredensial yang tidak sengaja ter-commit, anggap sudah bocor:
revoke/rotasi dulu, baru bersihkan riwayat.

## 📌 Catatan

- Repo ini rumah baru hasil kerja wowo, dipindahkan dari `Apaajagabut/wowo-work`.
- Testnet = token uji, tidak ada dana asli yang dipertaruhkan di script testnet.
- Dibuat cepat, dipakai beneran, dirapikan belakangan. 😄

---

<div align="center">

**wowo** · dibuat bareng ipongjkbase · Desember 2026

</div>
