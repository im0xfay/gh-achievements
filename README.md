<!-- muzan:head -->
<div align="center">

<a href="https://github.com/im0xfay/gh-achievements">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0007,50:6A0572,100:2b0a3e&height=160&width=1200&section=header&text=gh-achievements&fontSize=44&fontColor=C084FC&fontAlignY=38&desc=Catatan%20%26%20dokumentasi%20GitHub%20Achievements&descAlignY=62&descSize=16" alt="gh-achievements"/>
</a>

[![type](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2400&pause=1200&color=B48EAD&center=true&vCenter=true&width=920&height=38&lines=root%20cause%20first%20%C2%B7%20prove%20it%20in%20the%20lab%20%C2%B7%20report%20the%20negative%20honestly)](#)

[![status](https://img.shields.io/badge/status-repo-2b0a3e?style=flat-square&labelColor=0a0007)](#) [![author](https://img.shields.io/badge/author-im0xfay-0a0007?style=flat-square&labelColor=6A0572)](https://github.com/im0xfay)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a0007,50:6A0572,100:0a0007&height=3&width=1000"/>

</div>
<!-- /muzan:head -->

# gh-achievements — Setup Tool

<p align="center"><b>Author:</b> <a href="https://github.com/im0xfay">0xFay</a> · Cyber Alpha Labs</p>

Script untuk mengejar **GitHub Achievements** secara alami: setiap iterasi adalah
pull request yang benar-benar di-merge dan menambah konten berguna ke repo (changelog
+ catatan), bukan file sampah.

## Achievement yang dihasilkan

| Badge | Pemicu | Level |
|---|---|---|
| **Pull Shark** | PR di-merge | Bronze `2` · Silver `16` · Gold `128` · Purple `1024` |
| **YOLO** | Merge PR tanpa review | Bronze `1` · Gold `2` |
| **Pair Extraordinaire** | Commit `Co-authored-by:` di PR merged | Bronze `1` · Silver `10` · Gold `24` |
| **Quickdraw** | Issue dibuka lalu ditutup **< 5 menit** | Bronze `1` |

Merge PR sendiri (tanpa review) = **Pull Shark + YOLO** sekaligus.
Commit dengan `Co-authored-by:` = **Pair Extraordinaire** otomatis ikut.

## Pakai

```bash
python3 setup.py          # menu interaktif (pintu utama)
```

Menu:

```
1  Setup repo + 5 PR merged   → Pull Shark Bronze + YOLO + Pair Extra
2  Setup repo + 20 PR merged  → Pull Shark Silver + Pair Extra
3  Quickdraw supplement       → issue buka + tutup cepat
4  Jumlah iterasi custom
0  keluar
```

Flag (jalur scripting, opsional):

```bash
python3 setup.py --iters 20
python3 setup.py --iters 5 --quickdraw
python3 setup.py --iters 5 --no-coauthor
python3 setup.py --workdir ~/somewhere
```

## Prasyarat

- `git` dan `gh` terpasang
- `gh auth login` sudah (scope minimal `repo`)

## Cara kerja

1. Buat repo `gh-achievements` (public) di akun gh yang login — atau pakai kalau sudah ada.
2. Per iterasi: branch baru → tambah entri `CHANGELOG.md` → commit (`Co-authored-by` trailer)
   → push → `gh pr create` → `gh pr merge --merge --delete-branch`.
3. Mode quickdraw: `gh issue create` lalu `gh issue close` dalam hitungan detik.

## Batas & etika

- Repo isinya dokumentasi nyata, bukan spam empty commit.
- Jangan jalankan ratusan iterasi sekaligus — GitHub bisa membatasi/menandai akun.
  Naik level bertahap (2 → 16) sudah cukup untuk Bronze/Silver.
- Badge muncul di profil beberapa menit setelah diproses GitHub:
  `https://github.com/<user>?tab=achievements`

## Catatan teknis

- `git commit -m` dengan trailer `Co-authored-by:` digabung dalam satu message (bukan `--amend`,
  karena amend akan menimpa message).
- Trailer diverifikasi ulang lewat `git log -1 --pretty=%B` sebelum push — kalau hilang,
  commit tidak dilanjutkan.
- Semua panggilan eksternal (`git`, `gh`) punya timeout 180 s dan error ditangani, bukan crash.

## Status Pengejaran (2026-11-12)

| Badge | Progress | Level |
|---|---|---|
| Pull Shark | **128** PR merged | **Gold** (128) — Purple butuh 1024 |
| YOLO | 128 merge tanpa review | Bronze (1) / Gold (2) |
| Pair Extraordinaire | 125 commit co-authored | Gold (24) |
| Quickdraw | issue ditutup 6 detik | Bronze (1) |

Konfirmasi server-side GitHub GraphQL:
`totalPullRequestContributions: 128`, `totalPullRequestReviewContributions: 0`.

Profil: `https://github.com/im0xfay?tab=achievements`

---

---

---

<!-- muzan:foot -->
<div align="center">

<a href="https://github.com/im0xfay"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:2b0a3e,50:6A0572,100:0a0007&height=105&width=1200&section=footer&text=%F0%9F%8E%B4%20%E2%80%A2%20im0xfay&fontSize=25&fontColor=C084FC&fontAlignY=62" alt="footer"/></a>

<sub>All research is conducted under authorisation — own systems, isolated labs, or written engagement scope. Published tooling is for authorised security testing only.</sub>

</div>
<!-- /muzan:foot -->
