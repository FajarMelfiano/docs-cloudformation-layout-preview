# Brainstorming layout docs-cloudformation — 31 Des 2026

Skill dibaca utuh: local-brainstorming, local-anti-ui-slop, local-web-project-brainstorming.
Batas: mockup preview saja, situs final tidak diubah sebelum Fajar memilih. Tombol/header tanpa stroke. Tanpa card di dalam card. Tanpa surface transparan neon.

## Masalah layout sekarang (dari screenshot qa-onpage desktop+HP)
1. Header gelap besar + 4 pill memakan layar, di HP hampir separuh viewport sebelum isi.
2. Isi dibungkus kartu putih besar di atas abu-abu, lalu legend Properties 6 kotak lagi di dalamnya (card-in-card), mata lelah.
3. On this page melayang di tengah kanan, tidak sejajar awal isi, terasa tempelan.
4. Blok kode Syntax terpotong kanan (komentar label panjang), harus geser menyamping.
5. Semua elemen sama berat visualnya: pill, badge, kotak, tombol oranye "Ke atas" bersaing.

## Research referensi nyata (dibaca dari hasil pencarian resmi/teardown)
- AWS Template Reference: urutan Syntax → Properties (Required Yes/No per atribut) → Return values → Examples → See also. Keputusan turunan: urutan ini dipertahankan persis, itu yang Fajar minta.
  https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html
- Terraform Registry docs: Example Usage dulu, lalu Argument Reference dengan penanda (Required)/(Optional) di tiap argumen, lalu Attribute Reference. Keputusan: contoh template naik lebih awal / selalu terlihat, label wajib-opsional nempel di nama atribut, bukan legend terpisah.
  https://developer.hashicorp.com/terraform/registry/providers/docs
- Stripe API reference: tiga kolom navigasi kiri, isi tengah, panel kode kanan yang selalu terlihat dan mengikuti scroll. Keputusan arah B; risikonya kolom tengah sempit di laptop kecil.
  https://www.apidoke.com/blog/stripe-twilio-github-api-documentation-teardown/
- MDN: sidebar kiri + kolom baca tengah + daftar isi halaman, syntax box standar. Keputusan arah C: kolom baca sempit enak lama, navigasi tidak bersaing dengan isi.
  https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Page_structures

## Divergent: 12 ide mentah
1. Tiga kolom Stripe: cari kiri, isi tengah, kode kanan sticky.
2. Rel kiri ramping ala konsol: service/resource selalu terlihat.
3. Kolom baca buku 720px, tipografi besar, sisanya minggir.
4. Gelap total ala editor kode, properti kiri kode kanan.
5. Pencarian raksasa di tengah seperti Google, hasil langsung detail.
6. Tab bawah HP seperti aplikasi: Cari, Panduan, Template, Istilah.
7. Properties sebagai daftar definisi baris, bukan tabel/kotak.
8. Template melayang buletan seperti kalkulator Nilakandi, pencet membesar.
9. Peta service: grid nama service besar-besar bisa diklik.
10. Mode dua panel bandingkan resource berdampingan.
11. Garis waktu vertikal Syntax→Properties→Return→Examples.
12. Header sangat tipis satu baris, semua ruang untuk isi.

## SCAMPER (3 ide terkuat)
- Ide 1 Stripe: Combine dengan rel pencarian service kita (323 service) → arah A. Eliminate legend kotak, label nempel atribut.
- Ide 4 gelap editor: Modify panel kode jadi selalu sticky + tab Syntax/Template/Return → arah B. Substitute tabel properti jadi baris definisi padat.
- Ide 3 buku: Adapt On this page jadi strip sticky tipis di bawah header HP; Combine pencarian hero ringkas → arah C.

## Klaster
- Kerja cepat (A, B): cari, baca properti, salin template tanpa pindah halaman.
- Baca lama (C): belajar konsep panduan berurutan nyaman di mata.
- Navigasi (semua): pencarian EC2::vpc harus satu langkah ke detail.

## Tiga arah final
### A. Meja Referensi (rekomendasi)
Rel kiri pencarian+service, isi tengah, On this page+template mini kanan. Terang hangat, aksen oranye hemat. Paling seimbang HP/desktop, paling dekat kebiasaan AWS+Terraform. Risiko: tiga kolom sempit di tablet, diatasi rel kiri jadi strip atas di bawah 1100px.
### B. Konsol Gelap Fokus Kode
Gelap, panel kode kanan selalu terlihat, properti baris padat. Paling enak menyalin template sambil baca. Risiko: baca panduan panjang di gelap melelahkan sebagian orang, HP panel kode jadi tab bawah.
### C. Buku Panduan Lapang
Kolom baca tengah, tipografi editorial, hijau tua. Paling enak dibaca lama dan di HP. Risiko: template tidak selalu terlihat, kerja cepat butuh scroll ke Examples.

## Rekomendasi
A untuk pemakaian harian Fajar (cari resource, cek wajib/opsional, salin template), dengan panel template kanan meminjam kekuatan B. C bila prioritasnya belajar panduan. Menunggu pilihan Fajar, belum deploy final.
