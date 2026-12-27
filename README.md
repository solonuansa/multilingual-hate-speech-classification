# Klasifikasi Hate Speech Multibahasa dengan Qwen3.5-9B dan LoRA

Proyek ini membandingkan Qwen3.5-9B dan XLM-RoBERTa Base untuk Subtask B StereoQueerEval (SemEval-2027 Task 8). Kedua model mengklasifikasikan komentar YouTube berbahasa Inggris, Italia, dan Belanda ke dalam tiga kelas `no`, `yes_implicit`, dan `yes_explicit`. Eksperimen juga menguji pengaruh bahasa prompt terhadap kinerja Qwen. [Paper (PDF)](paper/stereoqueereval-qwen-lora.pdf)

## Data dan metode

1. **Prapemrosesan dan pembagian data.** Dataset berisi 7.627 komentar berlabel. Teks dinormalisasi dengan Unicode NFKC sambil mempertahankan kapitalisasi, emoji, tanda baca, dan bahasa asli. Data dibagi per bahasa dengan target *train*, *validation*, dan *test* sebesar 70%, 10%, dan 20%. Stratifikasi menjaga proporsi label, sementara pengelompokan konteks video dan komentar duplikat mencegah grup yang sama tersebar ke subset berbeda. [Rincian pembagian data](experiments/data/split-summary.md)
2. **XLM-RoBERTa Base.** Seluruh parameter model dilatih satu kali per bahasa komentar. Lapisan klasifikasi memprediksi salah satu dari tiga kelas. Pembobotan kelas berdasarkan frekuensi label memberi kelas minoritas bobot lebih besar pada *loss*.
3. **Qwen3.5-9B.** *Supervised fine-tuning* (SFT) dengan LoRA dilakukan pada sembilan pasangan bahasa komentar dan bahasa prompt. Tiga versi prompt memuat instruksi yang setara. Pelatihan memperbarui parameter LoRA ($r=16$, $\alpha=32$) dengan *loss* pada token output. Prediksi memakai label dengan jumlah log-probabilitas tertinggi.
4. **Evaluasi.** Checkpoint dipilih berdasarkan *macro-F1* tertinggi pada *validation*. Kedua model memakai split *test* internal yang sama, dengan *macro-F1* sebagai metrik utama dan F1 per kelas sebagai rincian. Hasil berasal dari pembagian data berlabel penyelenggara.

## Hasil

### Macro-F1 pada test internal

| Bahasa komentar | XLM-RoBERTa Base | Qwen ? Prompt EN | Qwen ? Prompt IT | Qwen ? Prompt NL |
| --- | ---: | ---: | ---: | ---: |
| Inggris (EN) | 0,529052 | **0,719146** | 0,715757 | 0,688340 |
| Italia (IT) | 0,574515 | **0,7036** | 0,694249 | 0,701449 |
| Belanda (NL) | 0,507678 | 0,629927 | 0,630810 | **0,641522** |

Ketiga pilihan prompt Qwen melampaui XLM-RoBERTa pada setiap bahasa komentar. Selisih antara skor terbaik Qwen dan pembanding adalah **0,1901** untuk Inggris, **0,1291** untuk Italia, dan **0,1338** untuk Belanda. Prompt Inggris memperoleh skor tertinggi untuk komentar Inggris dan Italia, sedangkan prompt Belanda unggul untuk komentar Belanda.

### F1 per kelas

| Bahasa komentar | Model | Prompt | `no` | `yes_implicit` | `yes_explicit` |
| --- | --- | --- | ---: | ---: | ---: |
| EN | XLM-RoBERTa Base | ? | 0,6569 | 0,4085 | 0,5217 |
| EN | Qwen3.5-9B | EN | **0,8406** | **0,6172** | 0,6996 |
| EN | Qwen3.5-9B | IT | 0,8229 | 0,5882 | **0,7362** |
| EN | Qwen3.5-9B | NL | 0,8250 | 0,5397 | 0,7003 |
| IT | XLM-RoBERTa Base | ? | 0,7056 | 0,4747 | 0,5432 |
| IT | Qwen3.5-9B | EN | **0,7876** | **0,6127** | 0,7104 |
| IT | Qwen3.5-9B | IT | 0,7786 | 0,5815 | **0,7227** |
| IT | Qwen3.5-9B | NL | 0,7806 | 0,6020 | 0,7217 |
| NL | XLM-RoBERTa Base | ? | 0,6742 | 0,3304 | 0,5185 |
| NL | Qwen3.5-9B | EN | 0,8118 | **0,5094** | 0,5686 |
| NL | Qwen3.5-9B | IT | 0,7908 | 0,4806 | 0,6210 |
| NL | Qwen3.5-9B | NL | **0,8140** | 0,4828 | **0,6278** |

Kelas `yes_implicit` memperoleh F1 terendah pada semua konfigurasi. Pada komentar Belanda, prompt Inggris paling baik untuk kelas itu, sedangkan prompt Belanda memperoleh *macro-F1* tertinggi. [Tabel eksperimen](experiments/results/experiment-summary.md)

### Keterbatasan

Setiap kombinasi Qwen dilatih sekali dengan satu *seed*, sehingga variasi antarpelatihan belum diukur. Kedua model juga berbeda dalam ukuran, tokenizer, panjang input, dan metode pelatihan. Selisih skor menggambarkan kinerja konfigurasi secara keseluruhan.

## Isi repo

| Lokasi | Isi |
| --- | --- |
| [`paper/`](paper/) | Paper, sumber LaTeX, bibliografi, tabel, dan gambar. |
| [`experiments/notebooks/`](experiments/notebooks/) | Eksplorasi data, pelatihan Qwen3.5-9B, dan evaluasi XLM-RoBERTa Base. |
| [`experiments/data/`](experiments/data/) | Data sumber dan split train, validation, serta test per bahasa. |
| [`experiments/results/`](experiments/results/) | Metrik, prediksi, dan ringkasan eksperimen. |
| [`experiments/docs/`](experiments/docs/) | Dokumentasi eksperimen dan panduan Modal. |
