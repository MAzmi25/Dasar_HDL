<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Bahasa Deskripsi Perangkat Keras (HDL)?", "id": "Bahasa Untuk Mendeskripsikan Sirkuit Elektronik Digital." },
  { "en": "Sebutkan Dua HDL Paling Populer?", "id": "VHDL Dan Verilog." },
  { "en": "Apa Kepanjangan Dari VHDL?", "id": "Very High Speed Integrated Circuit HDL." },
  { "en": "Apa Kepanjangan Dari Verilog?", "id": "Verifying Logic." },
  { "en": "Apa Perbedaan Utama HDL Dan Bahasa Pemrograman?", "id": "HDL Mendeskripsikan Eksekusi Paralel." },
  { "en": "Apa Itu Sintesis?", "id": "Proses Mengubah Kode HDL Menjadi Gerbang Logika." },
  { "en": "Apa Itu Simulasi?", "id": "Memverifikasi Fungsionalitas Desain HDL." },
  { "en": "Apa Itu Abstraksi Level Perilaku?", "id": "Mendeskripsikan Fungsi Tanpa Implementasi." },
  { "en": "Apa Itu Abstraksi Level Aliran Data?", "id": "Mendeskripsikan Aliran Data Antar Register." },
  { "en": "Apa Itu Abstraksi Level Struktural?", "id": "Menghubungkan Komponen Dan Gerbang Logika." },
  { "en": "Apa Itu Entitas Dalam VHDL?", "id": "Mendefinisikan Nama Dan Port Suatu Desain." },
  { "en": "Apa Itu Arsitektur Dalam VHDL?", "id": "Mendeskripsikan Bagaimana Entitas Bekerja." },
  { "en": "Bisakah Satu Entitas Memiliki Banyak Arsitektur?", "id": "Ya, Untuk Mendeskripsikan Implementasi Berbeda." },
  { "en": "Apa Itu Port Dalam HDL?", "id": "Antarmuka Input, Output, Atau Dua Arah." },
  { "en": "Sebutkan Mode Port Dalam VHDL?", "id": "In, Out, Inout, Buffer." },
  { "en": "Apa Itu Modul Dalam Verilog?", "id": "Blok Bangunan Dasar Suatu Desain." },
  { "en": "Bagaimana Cara Mendefinisikan Modul Verilog?", "id": "Menggunakan Kata Kunci Module Dan Endmodule." },
  { "en": "Apa Itu Sinyal (Signal) Dalam VHDL?", "id": "Objek Yang Menahan Nilai Dan Terhubung." },
  { "en": "Apa Itu Wire Dalam Verilog?", "id": "Merepresentasikan Koneksi Fisik Antar Komponen." },
  { "en": "Apa Itu Reg Dalam Verilog?", "id": "Merepresentasikan Elemen Penyimpanan Seperti Flip-Flop." },
  { "en": "Apa Itu Proses (Process) Dalam VHDL?", "id": "Blok Kode Sekuensial Yang Sensitif." },
  { "en": "Apa Itu Daftar Sensitivitas (Sensitivity List)?", "id": "Menentukan Kapan Proses Dijalankan." },
  { "en": "Apa Itu Blok Always Dalam Verilog?", "id": "Blok Kode Yang Berjalan Berdasarkan Pemicu." },
  { "en": "Apa Jenis Utama Blok Always?", "id": "Kombinasional (@*) Dan Sekuensial (@posedge clk)." },
  { "en": "Apa Itu Pernyataan Sekuensial?", "id": "Pernyataan Yang Dijalankan Secara Berurutan." },
  { "en": "Apa Itu Pernyataan Konkuren?", "id": "Pernyataan Yang Dijalankan Secara Paralel." },
  { "en": "Apakah Proses VHDL Bersifat Konkuren?", "id": "Ya, Semua Proses Berjalan Secara Paralel." },
  { "en": "Apa Itu Library Dalam VHDL?", "id": "Kumpulan Unit Desain Yang Telah Dikompilasi." },
  { "en": "Apa Library Standar Utama VHDL?", "id": "IEEE." },
  { "en": "Paket Apa Yang Paling Umum Digunakan?", "id": "Std_logic_1164." },
  { "en": "Apa Itu Tipe Data Std_logic?", "id": "Merepresentasikan Sembilan Kemungkinan Nilai Logika." },
  { "en": "Sebutkan Beberapa Nilai Std_logic?", "id": "'1', '0', 'Z', 'X'." },
  { "en": "Apa Arti 'Z' Dalam Std_logic?", "id": "Impedansi Tinggi (High Impedance)." },
  { "en": "Apa Arti 'X' Dalam Std_logic?", "id": "Nilai Tidak Diketahui (Unknown)." },
  { "en": "Apa Itu Variabel Dalam HDL?", "id": "Objek Penyimpanan Sementara Di Dalam Proses." },
  { "en": "Apa Beda Sinyal Dan Variabel?", "id": "Sinyal Punya Waktu, Variabel Diperbarui Seketika." },
  { "en": "Apa Itu Testbench?", "id": "Kode HDL Untuk Memverifikasi Desain Lain." },
  { "en": "Apa Fungsi Utama Testbench?", "id": "Memberikan Stimulus Dan Memeriksa Output." },
  { "en": "Apa Itu Simulator?", "id": "Perangkat Lunak Yang Menjalankan Kode HDL." },
  { "en": "Apa Itu Bentuk Gelombang (Waveform)?", "id": "Tampilan Grafis Sinyal Terhadap Waktu." },
  { "en": "Apa Itu Operator Logika?", "id": "And, Or, Not, Xor." },
  { "en": "Apa Itu Operator Relasional?", "id": "Sama Dengan (=), Tidak Sama Dengan (/=)." },
  { "en": "Apa Itu Operator Aritmetika?", "id": "Penjumlahan (+), Pengurangan (-), Perkalian (*)." },
  { "en": "Apa Itu Operator Penggabungan (Concatenation)?", "id": "Menggabungkan Beberapa Sinyal Menjadi Satu Bus." },
  { "en": "Apa Itu Pernyataan If-Then-Else?", "id": "Struktur Kondisional Untuk Alur Kontrol." },
  { "en": "Apa Itu Pernyataan Case?", "id": "Memilih Satu Cabang Dari Banyak." },
  { "en": "Apa Itu Loop For?", "id": "Mengulangi Pernyataan Sebanyak Jumlah Tertentu." },
  { "en": "Kapan Loop For Digunakan?", "id": "Untuk Deskripsi Struktural Berulang." },
  { "en": "Apa Itu Sirkuit Kombinasional?", "id": "Output Hanya Bergantung Pada Input Saat Ini." },
  { "en": "Bagaimana Cara Mendeskripsikan Sirkuit Kombinasional?", "id": "Menggunakan Pernyataan Konkuren Atau Blok Kombinasional." },
  { "en": "Apa Itu Sirkuit Sekuensial?", "id": "Output Bergantung Pada Input Dan Keadaan." },
  { "en": "Bagaimana Cara Mendeskripsikan Sirkuit Sekuensial?", "id": "Menggunakan Proses Atau Blok Sekuensial." },
  { "en": "Apa Itu Latch?", "id": "Elemen Memori Transparan Level-Sensitif." },
  { "en": "Mengapa Latch Harus Dihindari?", "id": "Dapat Menyebabkan Masalah Waktu (Timing)." },
  { "en": "Bagaimana Latch Bisa Terinferensi?", "id": "Kondisi Tidak Lengkap Dalam Blok Kombinasional." },
  { "en": "Apa Itu Flip-Flop?", "id": "Elemen Memori Sinkron Tepi-Sensitif." },
  { "en": "Apa Itu Tepi Naik (Posedge)?", "id": "Transisi Sinyal Clock Dari 0 Ke 1." },
  { "en": "Apa Itu Tepi Turun (Negedge)?", "id": "Transisi Sinyal Clock Dari 1 Ke 0." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Implementasi Fisik Dari Operasi Boolean." },
  { "en": "Apa Itu Half Adder?", "id": "Menjumlahkan Dua Bit Menghasilkan Sum Dan Carry." },
  { "en": "Apa Itu Full Adder?", "id": "Menjumlahkan Tiga Bit." },
  { "en": "Apa Itu Ripple-Carry Adder?", "id": "Penjumlah Multi-bit Berbasis Full Adder." },
  { "en": "Apa Itu Multiplexer (Mux)?", "id": "Memilih Satu Dari Banyak Sinyal Input." },
  { "en": "Apa Itu Decoder?", "id": "Mengaktifkan Satu Output Berdasarkan Kode Input." },
  { "en": "Apa Itu Encoder?", "id": "Menghasilkan Kode Biner Untuk Input Aktif." },
  { "en": "Apa Itu Encoder Prioritas?", "id": "Encoder Yang Mengatasi Beberapa Input Aktif." },
  { "en": "Apa Itu Penugasan Blocking Dalam Verilog?", "id": "Dieksekusi Berurutan (Menggunakan =)." },
  { "en": "Apa Itu Penugasan Non-Blocking Dalam Verilog?", "id": "Dieksekusi Secara Paralel (Menggunakan <=)." },
  { "en": "Di Mana Penugasan Non-Blocking Digunakan?", "id": "Dalam Blok Sekuensial Untuk Flip-Flop." },
  { "en": "Di Mana Penugasan Blocking Digunakan?", "id": "Dalam Blok Kombinasional." },
  { "en": "Apa Itu Parameter Dalam Verilog?", "id": "Konstanta Yang Dapat Didefinisikan Ulang." },
  { "en": "Apa Itu Generic Dalam VHDL?", "id": "Parameter Untuk Membuat Komponen Fleksibel." },
  { "en": "Apa Itu Instansiasi?", "id": "Proses Menggunakan Komponen Dalam Desain Lain." },
  { "en": "Apa Itu Pemetaan Port?", "id": "Menghubungkan Sinyal Ke Port Komponen." },
  { "en": "Apa Itu Desain Hirarkis?", "id": "Membagi Desain Kompleks Menjadi Modul." },
  { "en": "Apa Itu Komponen?", "id": "Unit Desain Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu Fungsi?", "id": "Subprogram Yang Mengembalikan Satu Nilai." },
  { "en": "Apa Itu Prosedur?", "id": "Subprogram Yang Menjalankan Urutan Pernyataan." },
  { "en": "Apa Itu Waktu Penyiapan (Setup Time)?", "id": "Waktu Data Stabil Sebelum Clock." },
  { "en": "Apa Itu Waktu Penahanan (Hold Time)?", "id": "Waktu Data Stabil Setelah Clock." },
  { "en": "Apa Itu Keterlambatan Propagasi?", "id": "Waktu Dari Input Berubah Ke Output." },
  { "en": "Apa Itu FPGA (Field-Programmable Gate Array)?", "id": "IC Digital Yang Dapat Diprogram." },
  { "en": "Apa Itu ASIC (Application-Specific Integrated Circuit)?", "id": "IC Yang Didesain Untuk Tugas Khusus." },
  { "en": "Apa Itu Look-Up Table (LUT)?", "id": "Blok Logika Dasar Dalam FPGA." },
  { "en": "Apa Itu Elemen Logika Yang Dapat Dikonfigurasi (CLB)?", "id": "Blok Bangunan FPGA." },
  { "en": "Apa Itu Aliran Desain (Design Flow)?", "id": "Langkah-langkah Dari Desain Hingga Implementasi." },
  { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Waktu Desain Tanpa Simulasi." },
  { "en": "Apa Itu Penempatan Dan Perutean (Place & Route)?", "id": "Proses Implementasi Fisik Dalam FPGA/ASIC." },
  { "en": "Apa Itu Netlist?", "id": "Representasi Desain Sebagai Kumpulan Gerbang." },
  { "en": "Apa Itu Kode Yang Dapat Disintesis?", "id": "Subset HDL Yang Dapat Diterjemahkan." },
  { "en": "Apa Contoh Kode Yang Tidak Dapat Disintesis?", "id": "Penundaan Waktu (Delay) Tertentu." },
  { "en": "Apa Itu Komentar Dalam Kode?", "id": "Teks Penjelasan Yang Diabaikan Oleh Kompiler." },
  { "en": "Apa Itu Tipe Data Integer?", "id": "Merepresentasikan Bilangan Bulat." },
  { "en": "Apa Itu Array?", "id": "Kumpulan Elemen Dengan Tipe Sama." },
  { "en": "Apa Itu Bus?", "id": "Sekelompok Sinyal Yang Diperlakukan Sebagai Satu." },
  { "en": "Apa Itu Mesin Keadaan (State Machine)?", "id": "Model Perilaku Sekuensial." },
  { "en": "Apa Itu Keadaan (State)?", "id": "Kondisi Spesifik Dari Mesin Keadaan." },
  { "en": "Apa Itu Transisi?", "id": "Perpindahan Dari Satu Keadaan Ke Keadaan Lain." },
  { "en": "Apa Itu Mesin Keadaan Moore?", "id": "Output Hanya Bergantung Pada Keadaan." },
  { "en": "Apa Itu Mesin Keadaan Mealy?", "id": "Output Bergantung Pada Keadaan Dan Input." },
  { "en": "Apa Itu Pengkodean One-Hot?", "id": "Representasi Keadaan Dengan Satu Bit Aktif." },
  { "en": "Apa Keuntungan Pengkodean One-Hot?", "id": "Logika Dekode Sederhana Dan Cepat." },
  { "en": "Apa Itu Pengkodean Biner?", "id": "Representasi Keadaan Dengan Jumlah Bit Minimum." },
  { "en": "Apa Itu Register?", "id": "Sekelompok Flip-Flop Untuk Menyimpan Data." },
  { "en": "Apa Itu Register Geser (Shift Register)?", "id": "Menggeser Data Bit Demi Bit." },
  { "en": "Apa Itu Serial-In, Serial-Out (SISO)?", "id": "Data Masuk Dan Keluar Secara Serial." },
  { "en": "Apa Itu Serial-In, Parallel-Out (SIPO)?", "id": "Data Masuk Serial, Keluar Paralel." },
  { "en": "Apa Itu Parallel-In, Serial-Out (PISO)?", "id": "Data Masuk Paralel, Keluar Serial." },
  { "en": "Apa Itu Parallel-In, Parallel-Out (PIPO)?", "id": "Data Masuk Dan Keluar Paralel." },
  { "en": "Apa Itu Penghitung (Counter)?", "id": "Sirkuit Yang Menghitung Urutan Pulsa." },
  { "en": "Apa Itu Penghitung Asinkron?", "id": "Flip-Flop Digerakkan Oleh Output Sebelumnya." },
  { "en": "Apa Nama Lain Penghitung Asinkron?", "id": "Ripple Counter." },
  { "en": "Apa Itu Penghitung Sinkron?", "id": "Semua Flip-Flop Digerakkan Oleh Clock Sama." },
  { "en": "Apa Itu Register Umpan Balik Linier (LFSR)?", "id": "Register Geser Dengan Umpan Balik Linier." },
  { "en": "Apa Kegunaan LFSR?", "id": "Generator Angka Acak Semu, CRC." },
  { "en": "Apa Itu Memori?", "id": "Sirkuit Untuk Menyimpan Informasi Biner." },
  { "en": "Apa Itu RAM (Random-Access Memory)?", "id": "Memori Yang Dapat Dibaca Dan Ditulis." },
  { "en": "Apa Itu ROM (Read-Only Memory)?", "id": "Memori Yang Hanya Dapat Dibaca." },
  { "en": "Bagaimana Cara Mendeskripsikan ROM Dalam HDL?", "id": "Menggunakan Array Konstan Atau Pernyataan Case." },
  { "en": "Bagaimana Cara Mendeskripsikan RAM Dalam HDL?", "id": "Menggunakan Array Sinyal Atau Variabel." },
  { "en": "Apa Itu Memori Dua Port (Dual-Port)?", "id": "Memori Yang Dapat Diakses Dari Dua Port." },
  { "en": "Apa Itu FIFO (First-In, First-Out)?", "id": "Memori Dimana Data Pertama Masuk." },
  { "en": "Apa Itu LIFO (Last-In, First-Out)?", "id": "Juga Dikenal Sebagai Tumpukan (Stack)." },
  { "en": "Apa Itu Paket Dalam VHDL?", "id": "Kumpulan Deklarasi Tipe, Konstanta, Dan Fungsi." },
  { "en": "Apa Kegunaan Paket?", "id": "Untuk Penggunaan Kembali Kode Dan Organisasi." },
  { "en": "Apa Itu `include Dalam Verilog?", "id": "Direktif Kompiler Untuk Memasukkan File Lain." },
  { "en": "Apa Itu Pernyataan Generate?", "id": "Membuat Struktur Perangkat Keras Secara Berulang." },
  { "en": "Apa Itu Generate Kondisional?", "id": "Membuat Struktur Berdasarkan Kondisi." },
  { "en": "Apa Itu Generate For-Loop?", "id": "Membuat Struktur Berulang." },
  { "en": "Apa Itu Pemodelan Waktu?", "id": "Mendeskripsikan Perilaku Waktu Dalam Desain." },
  { "en": "Apa Itu Pernyataan After Dalam VHDL?", "id": "Menjadwalkan Penugasan Sinyal Di Masa Depan." },
  { "en": "Apa Itu Penundaan (#) Dalam Verilog?", "id": "Mensimulasikan Keterlambatan Propagasi." },
  { "en": "Apakah Penundaan Dapat Disintesis?", "id": "Umumnya Tidak, Hanya Untuk Simulasi." },
  { "en": "Apa Itu Verifikasi Formal?", "id": "Menggunakan Bukti Matematis Untuk Memverifikasi." },
  { "en": "Apa Itu Penegasan (Assertion)?", "id": "Pernyataan Yang Harus Benar Selama Simulasi." },
  { "en": "Apa Itu SystemVerilog?", "id": "Ekstensi Verilog Untuk Verifikasi Canggih." },
  { "en": "Apa Itu Kelas Dalam SystemVerilog?", "id": "Mendukung Pemrograman Berorientasi Objek." },
  { "en": "Apa Itu Universal Verification Methodology (UVM)?", "id": "Metodologi Standar Untuk Verifikasi." },
  { "en": "Apa Itu Transaksi?", "id": "Item Data Abstrak Dalam Testbench." },
  { "en": "Apa Itu Generator?", "id": "Komponen Testbench Yang Membuat Transaksi." },
  { "en": "Apa Itu Driver?", "id": "Mengubah Transaksi Menjadi Sinyal Port." },
  { "en": "Apa Itu Monitor?", "id": "Mengambil Sinyal Port Menjadi Transaksi." },
  { "en": "Apa Itu Scoreboard?", "id": "Memeriksa Apakah Perilaku Desain Benar." },
  { "en": "Apa Itu Cakupan Fungsional (Functional Coverage)?", "id": "Ukuran Seberapa Baik Verifikasi Dilakukan." },
  { "en": "Apa Itu Logika Tiga Keadaan (Tri-State)?", "id": "Logika Dengan Keadaan '0', '1', 'Z'." },
  { "en": "Bagaimana Cara Membuat Buffer Tri-State?", "id": "Menggunakan Sinyal Enable." },
  { "en": "Kapan Logika Tri-State Digunakan?", "id": "Untuk Berbagi Bus Antara Banyak Driver." },
  { "en": "Apa Itu Bus contention?", "id": "Saat Dua Driver Menggerakkan Bus." },
  { "en": "Apa Itu Pull-up Resistor?", "id": "Menarik Sinyal Ke Level Logika Tinggi." },
  { "en": "Apa Itu Pull-down Resistor?", "id": "Menarik Sinyal Ke Level Logika Rendah." },
  { "en": "Apa Itu Tipe Data Signed Dan Unsigned?", "id": "Merepresentasikan Bilangan Bertanda Dan Tidak Bertanda." },
  { "en": "Apa Itu Aritmetika Dua Komplemen?", "id": "Metode Standar Untuk Representasi Bilangan Bertanda." },
  { "en": "Apa Itu Overflow Aritmetika?", "id": "Hasil Operasi Melebihi Kapasitas." },
  { "en": "Apa Itu Carry Flag?", "id": "Menunjukkan Adanya Sisa Penjumlahan." },
  { "en": "Apa Itu Zero Flag?", "id": "Menunjukkan Hasil Operasi Adalah Nol." },
  { "en": "Apa Itu Finite State Machine (FSM)?", "id": "Sinonim Untuk Mesin Keadaan." },
  { "en": "Apa Itu Diagram Keadaan?", "id": "Representasi Grafis Dari Mesin Keadaan." },
  { "en": "Apa Itu Tabel Keadaan?", "id": "Representasi Tabular Dari Mesin Keadaan." },
  { "en": "Apa Itu Register Keadaan?", "id": "Flip-Flop Untuk Menyimpan Keadaan Saat Ini." },
  { "en": "Apa Itu Logika Keadaan Berikutnya?", "id": "Sirkuit Kombinasional Untuk Menentukan Keadaan." },
  { "en": "Apa Itu Logika Output?", "id": "Sirkuit Kombinasional Untuk Menentukan Output." },
  { "en": "Apa Itu Pipelining?", "id": "Teknik Memecah Operasi Menjadi Tahapan." },
  { "en": "Apa Tujuan Pipelining?", "id": "Meningkatkan Throughput Dan Frekuensi Clock." },
  { "en": "Apa Itu Tahapan Pipeline?", "id": "Langkah-langkah Independen Dalam Pipeline." },
  { "en": "Apa Itu Latensi Dalam Pipeline?", "id": "Waktu Total Untuk Satu Data." },
  { "en": "Apa Itu Throughput Dalam Pipeline?", "id": "Tingkat Data Yang Diselesaikan." },
  { "en": "Apa Itu Kendala (Constraint) Waktu?", "id": "Persyaratan Waktu Untuk Desain." },
  { "en": "Apa Itu Clock Skew?", "id": "Perbedaan Waktu Tiba Clock." },
  { "en": "Apa Itu Clock Jitter?", "id": "Variasi Periodik Dari Tepi Clock." },
  { "en": "Apa Itu Pohon Clock?", "id": "Jaringan Untuk Mendistribusikan Sinyal Clock." },
  { "en": "Apa Itu Clock Gating?", "id": "Menonaktifkan Clock Untuk Menghemat Daya." },
  { "en": "Apa Itu Desain Daya Rendah?", "id": "Teknik Untuk Mengurangi Konsumsi Daya." },
  { "en": "Apa Itu Daya Statis?", "id": "Daya Yang Dikonsumsi Saat Tidak Ber-Switching." },
  { "en": "Apa Itu Daya Dinamis?", "id": "Daya Yang Dikonsumsi Selama Switching." },
  { "en": "Apa Itu Skala Tegangan?", "id": "Menurunkan Tegangan Suplai Untuk Menghemat Daya." },
  { "en": "Apa Itu Desain Sinkron?", "id": "Semua Elemen Penyimpanan Menggunakan Clock Sama." },
  { "en": "Apa Itu Desain Asinkron?", "id": "Tidak Menggunakan Sinyal Clock Global." },
  { "en": "Apa Itu Sinkronisasi Lintas Domain Clock?", "id": "Mentransfer Data Antara Domain Clock." },
  { "en": "Apa Itu Metastabilitas?", "id": "Keadaan Tidak Stabil Dalam Flip-Flop." },
  { "en": "Apa Penyebab Metastabilitas?", "id": "Pelanggaran Waktu Setup Atau Hold." },
  { "en": "Bagaimana Cara Mengurangi Metastabilitas?", "id": "Menggunakan Sinkronisasi Dua Flip-Flop." },
  { "en": "Apa Itu Gray Code?", "id": "Urutan Biner Dengan Perubahan Satu Bit." },
  { "en": "Mengapa Gray Code Digunakan?", "id": "Untuk Transfer Data Asinkron Yang Andal." },
  { "en": "Apa Itu Arithmetic Logic Unit (ALU)?", "id": "Bagian Prosesor Untuk Operasi Aritmetika." },
  { "en": "Apa Itu Floating Point Unit (FPU)?", "id": "Unit Untuk Operasi Bilangan Floating-Point." },
  { "en": "Apa Itu Central Processing Unit (CPU)?", "id": "Otak Dari Komputer." },
  { "en": "Apa Itu Memory Management Unit (MMU)?", "id": "Menerjemahkan Alamat Virtual Ke Fisik." },
  { "en": "Apa Itu Direct Memory Access (DMA) Controller?", "id": "Mengelola Transfer Data Tanpa CPU." },
  { "en": "Apa Itu Antarmuka?", "id": "Batas Bersama Antara Dua Komponen." },
  { "en": "Apa Itu Protokol?", "id": "Sekumpulan Aturan Untuk Komunikasi." },
  { "en": "Apa Itu Handshaking?", "id": "Proses Sinkronisasi Antara Dua Unit." },
  { "en": "Apa Itu Sintesis Tingkat Tinggi (HLS)?", "id": "Membuat Perangkat Keras Dari C/C++." },
  { "en": "Apa Itu Kekayaan Intelektual (IP) Core?", "id": "Blok Logika Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu Hard IP Core?", "id": "Disediakan Sebagai Tata Letak Fisik." },
  { "en": "Apa Itu Soft IP Core?", "id": "Disediakan Sebagai Kode HDL Yang Dapat Disintesis." },
  { "en": "Apa Itu Verifikasi Berbasis Penegasan?", "id": "Menggunakan Penegasan Untuk Memeriksa Properti." },
  { "en": "Apa Itu Model Checker?", "id": "Alat Verifikasi Formal." },
  { "en": "Apa Itu Bahasa Properti?", "id": "Bahasa Untuk Menentukan Properti Desain." },
  { "en": "Apa Itu SystemVerilog Assertions (SVA)?", "id": "Bahasa Penegasan Untuk SystemVerilog." },
  { "en": "Apa Itu Simulasi Siklus Akurat?", "id": "Simulasi Yang Mencocokkan Perilaku Siklus Clock." },
  { "en": "Apa Itu Simulasi Gerbang Level?", "id": "Simulasi Netlist Setelah Sintesis." },
  { "en": "Mengapa Simulasi Gerbang Level Penting?", "id": "Untuk Memverifikasi Waktu Dan Fungsionalitas." },
  { "en": "Apa Itu Back-Annotation?", "id": "Memasukkan Informasi Waktu Ke Netlist." },
  { "en": "Apa Itu Standard Delay Format (SDF) File?", "id": "File Yang Berisi Informasi Waktu." },
  { "en": "Apa Itu Glitch?", "id": "Transisi Sinyal Sesaat Yang Tidak Diinginkan." },
  { "en": "Apa Penyebab Glitch Dalam Sirkuit Kombinasional?", "id": "Keterlambatan Propagasi Yang Berbeda." },
  { "en": "Apa Itu Bahaya Statis (Static Hazard)?", "id": "Menyebabkan Glitch Saat Input Stabil." },
  { "en": "Apa Itu Bahaya Dinamis (Dynamic Hazard)?", "id": "Menyebabkan Transisi Output Yang Tidak Diinginkan." },
  { "en": "Apa Itu Komparator?", "id": "Sirkuit Yang Membandingkan Dua Bilangan Biner." },
  { "en": "Apa Itu Dekoder Biner Ke Tujuh Segmen?", "id": "Mengubah Biner Menjadi Sinyal Tampilan." },
  { "en": "Apa Itu Barrel Shifter?", "id": "Sirkuit Kombinasional Untuk Menggeser Bit." },
  { "en": "Apa Itu Dinding Logika (Logic Cone)?", "id": "Struktur Logika Yang Menuju Satu Output." },
  { "en": "Apa Itu Fan-in?", "id": "Jumlah Input Ke Sebuah Gerbang." },
  { "en": "Apa Itu Fan-out?", "id": "Jumlah Input Gerbang Yang Digerakkan." },
  { "en": "Apa Itu Driving Strength?", "id": "Kemampuan Output Menggerakkan Beban." },
  { "en": "Apa Itu Beban Kapasitif?", "id": "Kapasitansi Yang Dilihat Oleh Output." },
  { "en": "Apa Itu Proses, Tegangan, Suhu (PVT)?", "id": "Variasi Yang Mempengaruhi Kinerja Sirkuit." },
  { "en": "Apa Itu Analisis Pojok (Corner Analysis)?", "id": "Memverifikasi Desain Di Kondisi PVT Ekstrem." },
  { "en": "Apa Itu Atribut Sintesis?", "id": "Direktif Dalam Kode Untuk Memandu Sintesis." },
  { "en": "Apa Itu `dont_touch`?", "id": "Atribut Untuk Mencegah Optimisasi Sinyal." },
  { "en": "Apa Itu Desain Untuk Pengujian (DFT)?", "id": "Teknik Untuk Membuat Sirkuit Mudah Diuji." },
  { "en": "Apa Itu Scan Chain?", "id": "Menghubungkan Flip-Flop Untuk Pengujian Serial." },
  { "en": "Apa Itu Automatic Test Pattern Generation (ATPG)?", "id": "Membuat Vektor Uji Secara Otomatis." },
  { "en": "Apa Itu Built-In Self-Test (BIST)?", "id": "Sirkuit Menguji Dirinya Sendiri." },
  { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Standar Untuk Pengujian Papan Sirkuit." },
  { "en": "Apa Itu Boundary Scan?", "id": "Teknik Pengujian Dalam Standar JTAG." },
  { "en": "Apa Itu Test Access Port (TAP)?", "id": "Antarmuka Untuk Kontrol JTAG." },
  { "en": "Apa Itu Tipe Data Abstrak?", "id": "Tipe Data Yang Didefinisikan Oleh Perilaku." },
  { "en": "Apa Itu Enumerasi?", "id": "Tipe Data Dengan Nilai Bernama." },
  { "en": "Apa Itu Record Dalam VHDL?", "id": "Kumpulan Elemen Dengan Tipe Berbeda." },
  { "en": "Apa Itu Struct Dalam Verilog?", "id": "Kumpulan Variabel Dengan Tipe Berbeda." },
  { "en": "Apa Itu File I/O?", "id": "Membaca Dan Menulis File Dalam Testbench." },
  { "en": "Apa Itu Tipe Data Textio?", "id": "Paket VHDL Untuk Operasi File Teks." },
  { "en": "Apa Itu Verilog Procedural Interface (VPI)?", "id": "Antarmuka Untuk Mengakses Desain Verilog." },
  { "en": "Apa Itu Aliran Kontrol?", "id": "Urutan Eksekusi Pernyataan." },
  { "en": "Apa Itu Label?", "id": "Nama Yang Diberikan Untuk Loop Atau Blok." },
  { "en": "Apa Itu Pernyataan Wait Dalam VHDL?", "id": "Menghentikan Eksekusi Hingga Kondisi Terpenuhi." },
  { "en": "Apa Itu Pernyataan Fork-Join Dalam Verilog?", "id": "Membuat Blok Pernyataan Paralel." },
  { "en": "Apa Itu Primitif UDP (User Defined Primitive)?", "id": "Mendefinisikan Gerbang Kombinasional Dalam Verilog." },
  { "en": "Apa Itu Tabel Kebenaran?", "id": "Mendefinisikan Output Untuk Semua Input." },
  { "en": "Apa Itu Linting?", "id": "Menganalisis Kode Untuk Potensi Kesalahan." },
  { "en": "Apa Itu Cross-Domain Clock (CDC) Verification?", "id": "Memverifikasi Transfer Data Antar Clock." },
  { "en": "Apa Itu Resolusi Sinyal?", "id": "Menentukan Nilai Sinyal Dengan Banyak Driver." },
  { "en": "Apa Itu Fungsi Resolusi Dalam VHDL?", "id": "Fungsi Yang Mendefinisikan Resolusi Sinyal." },
  { "en": "Apa Itu Tipe Data Resolved?", "id": "Tipe Data Dengan Fungsi Resolusi." },
  { "en": "Apakah Std_logic Merupakan Tipe Resolved?", "id": "Ya, Itu Adalah Tipe Resolved." },
  { "en": "Apa Itu SystemC?", "id": "Pustaka C++ Untuk Pemodelan Sistem." },
  { "en": "Apa Itu Transaction-Level Modeling (TLM)?", "id": "Abstraksi Tinggi Untuk Komunikasi Sistem." },
  { "en": "Apa Itu Bahasa Properti?", "id": "Seperti SystemVerilog Assertions (SVA) Atau PSL." },
  { "en": "Apa Itu Properti?", "id": "Spesifikasi Perilaku Yang Harus Dipenuhi." },
  { "en": "Apa Itu Model Formal?", "id": "Representasi Matematis Dari Suatu Sistem." },
  { "en": "Apa Itu Equivalence Checking?", "id": "Membandingkan Dua Representasi Desain." },
  { "en": "Apa Itu Emulasi Perangkat Keras?", "id": "Mensimulasikan Desain Menggunakan Perangkat Keras Khusus." },
  { "en": "Apa Itu Akselerasi Perangkat Keras?", "id": "Menggunakan Perangkat Keras Untuk Mempercepat Simulasi." },
  { "en": "Apa Itu Prototyping FPGA?", "id": "Mengimplementasikan Desain ASIC Di FPGA." },
  { "en": "Apa Itu Kekayaan Intelektual (IP) Encryption?", "id": "Melindungi Kode Sumber IP Core." },
  { "en": "Apa Itu Watermarking?", "id": "Menanamkan Tanda Tak Terlihat Dalam Desain." },
  { "en": "Apa Itu Power-Aware Simulation?", "id": "Simulasi Yang Memperkirakan Konsumsi Daya." },
  { "en": "Apa Itu Unified Power Format (UPF)?", "id": "Standar Untuk Spesifikasi Daya Rendah." },
  { "en": "Apa Itu Desain Analog/Mixed-Signal?", "id": "Desain Yang Mengandung Sirkuit Analog Dan Digital." },
  { "en": "Apa Itu VHDL-AMS?", "id": "Ekstensi VHDL Untuk Sinyal Analog." },
  { "en": "Apa Itu Verilog-AMS?", "id": "Ekstensi Verilog Untuk Sinyal Analog." },
  { "en": "Apa Itu Bahasa Pemrograman Tingkat Tinggi?", "id": "Seperti C, C++, Java." },
  { "en": "Apa Itu Sintesis Perilaku?", "id": "Sama Dengan Sintesis Tingkat Tinggi." },
  { "en": "Apa Itu Pengoptimalan Logika?", "id": "Menyederhanakan Logika Untuk Area Atau Kecepatan." },
  { "en": "Apa Itu Pemetaan Teknologi?", "id": "Memetakan Gerbang Logika Ke Sel Pustaka." },
  { "en": "Apa Itu Sel Standar?", "id": "Kumpulan Gerbang Logika Pre-desain." },
  { "en": "Apa Itu Pustaka Waktu?", "id": "Berisi Informasi Waktu Untuk Sel Standar." },
  { "en": "Apa Itu Keterlambatan Sel?", "id": "Keterlambatan Propagasi Melalui Sel Logika." },
  { "en": "Apa Itu Keterlambatan Interkoneksi?", "id": "Keterlambatan Propagasi Melalui Kawat." },
  { "en": "Model Kawat Mana Yang Digunakan?", "id": "Model Wire Load, RC Tree." },
  { "en": "Apa Itu Elmore Delay Model?", "id": "Model Perkiraan Untuk Keterlambatan RC." },
  { "en": "Apa Itu Timing Closure?", "id": "Proses Memenuhi Semua Kendala Waktu." },
  { "en": "Apa Itu Iterasi Desain?", "id": "Mengulangi Langkah Desain Untuk Perbaikan." },
  { "en": "Apa Itu Skrip?", "id": "Program Untuk Mengotomatiskan Tugas." },
  { "en": "Bahasa Skrip Apa Yang Populer?", "id": "Tcl, Perl, Python." },
  { "en": "Apa Itu Tcl (Tool Command Language)?", "id": "Bahasa Skrip Yang Umum Dalam Alat EDA." },
  { "en": "Apa Itu Electronic Design Automation (EDA)?", "id": "Perangkat Lunak Untuk Mendesain Sistem Elektronik." },
  { "en": "Apa Itu Papan Sirkuit Tercetak (PCB)?", "id": "Papan Untuk Menghubungkan Komponen." },
  { "en": "Apa Itu Skematik?", "id": "Diagram Sirkuit." },
  { "en": "Apa Itu Daftar Jaringan (Netlist)?", "id": "Deskripsi Konektivitas Sirkuit." },
  { "en": "Apa Itu Tata Letak (Layout)?", "id": "Desain Fisik Dari Sirkuit." },
  { "en": "Apa Itu Aturan Desain (Design Rules)?", "id": "Aturan Geometris Untuk Fabrikasi." },
  { "en": "Apa Itu Design Rule Check (DRC)?", "id": "Memverifikasi Tata Letak Terhadap Aturan." },
  { "en": "Apa Itu Layout Versus Schematic (LVS)?", "id": "Membandingkan Tata Letak Dengan Skematik." },
  { "en": "Apa Itu Fabrikasi Semikonduktor?", "id": "Proses Pembuatan Chip." },
  { "en": "Apa Itu Ruang Bersih (Cleanroom)?", "id": "Lingkungan Terkontrol Untuk Fabrikasi." },
  { "en": "Apa Itu Fotolitografi?", "id": "Proses Transfer Pola Menggunakan Cahaya." },
  { "en": "Apa Itu Wafer?", "id": "Cakram Tipis Bahan Semikonduktor." },
  { "en": "Apa Itu Die?", "id": "Satu Chip Individual Di Atas Wafer." },
  { "en": "Apa Itu Paket IC?", "id": "Wadah Yang Melindungi Die." },
  { "en": "Apa Itu Wire Bonding?", "id": "Menghubungkan Die Ke Kaki Paket." },
  { "en": "Apa Itu Flip-Chip?", "id": "Metode Pemasangan Die Langsung." },
  { "en": "Apa Itu Pemodelan Perangkat?", "id": "Membuat Model Matematis Perangkat." },
  { "en": "Apa Itu SPICE?", "id": "Simulator Sirkuit Analog Populer." },
  { "en": "Apa Itu Pengujian Fungsional?", "id": "Memverifikasi Apakah Desain Bekerja." },
  { "en": "Apa Itu Vektor Uji?", "id": "Pola Input Untuk Pengujian." },
  { "en": "Apa Itu Cakupan Kesalahan (Fault Coverage)?", "id": "Persentase Kesalahan Yang Dapat Dideteksi." },
  { "en": "Apa Itu Model Kesalahan Stuck-at?", "id": "Simpul Terjebak Di Logika 0 Atau 1." },
  { "en": "Apa Itu At-Speed Testing?", "id": "Pengujian Pada Kecepatan Operasi Normal." },
  { "en": "Apa Itu Yield?", "id": "Persentase Chip Yang Berfungsi." },
  { "en": "Apa Itu Desain Asinkron?", "id": "Sirkuit Tanpa Sinyal Clock Global." },
  { "en": "Apa Itu Handshaking?", "id": "Protokol Sinyal Permintaan Dan Pengakuan." },
  { "en": "Apa Itu Sirkuit Self-Timed?", "id": "Jenis Sirkuit Asinkron." },
  { "en": "Apa Itu Gate-Level Netlist?", "id": "Deskripsi Desain Dalam Bentuk Gerbang." },
  { "en": "Apa Itu Library Sel?", "id": "Kumpulan Gerbang Logika Untuk Sintesis." },
  { "en": "Apa Itu Physical Design?", "id": "Proses Mengubah Netlist Menjadi Tata Letak." },
  { "en": "Apa Itu Floorplanning?", "id": "Menentukan Penempatan Blok-blok Besar." },
  { "en": "Apa Itu Power Planning?", "id": "Merancang Jaringan Distribusi Daya." },
  { "en": "Apa Itu Clock Tree Synthesis (CTS)?", "id": "Membangun Jaringan Distribusi Clock." },
  { "en": "Apa Itu Buffer?", "id": "Gerbang Untuk Memperkuat Sinyal." },
  { "en": "Apa Itu Routing?", "id": "Menghubungkan Pin Komponen Dengan Kawat." },
  { "en": "Apa Itu Global Routing?", "id": "Merencanakan Jalur Interkoneksi Secara Kasar." },
  { "en": "Apa Itu Detailed Routing?", "id": "Menentukan Jalur Kawat Yang Tepat." },
  { "en": "Apa Itu Timing-Driven Layout?", "id": "Tata Letak Yang Dioptimalkan Untuk Waktu." },
  { "en": "Apa Itu Crosstalk?", "id": "Interferensi Antara Jalur Sinyal Berdekatan." },
  { "en": "Apa Itu Electromigration?", "id": "Pergerakan Atom Logam Dalam Kawat." },
  { "en": "Apa Itu IR Drop?", "id": "Penurunan Tegangan Akibat Resistansi Jaringan." },
  { "en": "Apa Itu SystemVerilog?", "id": "Superset Dari Verilog." },
  { "en": "Apa Itu Operator `inside`?", "id": "Operator SystemVerilog Untuk Memeriksa Keanggotaan." },
  { "en": "Apa Itu Tipe Data `logic`?", "id": "Tipe Empat Keadaan Dalam SystemVerilog." },
  { "en": "Apa Itu Tipe Data `bit`?", "id": "Tipe Dua Keadaan Dalam SystemVerilog." },
  { "en": "Apa Itu Paket Dalam SystemVerilog?", "id": "Mekanisme Untuk Berbagi Deklarasi." },
  { "en": "Apa Itu Antarmuka (Interface)?", "id": "Mengelompokkan Sinyal Komunikasi." },
  { "en": "Apa Itu Modport?", "id": "Mendefinisikan Arah Sinyal Dalam Antarmuka." },
  { "en": "Apa Itu Clocking Block?", "id": "Menspesifikasikan Perilaku Sinyal Terkait Clock." },
  { "en": "Apa Itu Program Block?", "id": "Blok Kode Utama Dalam Testbench SystemVerilog." },
  { "en": "Apa Itu Kelas?", "id": "Konstruk Pemrograman Berorientasi Objek." },
  { "en": "Apa Itu Objek?", "id": "Instansi Dari Sebuah Kelas." },
  { "en": "Apa Itu Constraint?", "id": "Aturan Untuk Mengacak Variabel." },
  { "en": "Apa Itu Randomization?", "id": "Menghasilkan Nilai Acak Untuk Verifikasi." },
  { "en": "Apa Itu Constrained-Random Verification?", "id": "Verifikasi Menggunakan Nilai Acak Terkendali." },
  { "en": "Apa Itu Mailbox?", "id": "Mekanisme Komunikasi Antar Proses." },
  { "en": "Apa Itu Semaphore?", "id": "Objek Sinkronisasi." },
  { "en": "Apa Itu Fork-Join Dalam SystemVerilog?", "id": "Membuat Thread Paralel." },
  { "en": "Apa Itu `join_any`?", "id": "Menunggu Salah Satu Thread Selesai." },
  { "en": "Apa Itu `join_none`?", "id": "Melanjutkan Tanpa Menunggu Thread." },
  { "en": "Apa Itu Tipe Casting?", "id": "Mengubah Tipe Data Suatu Variabel." },
  { "en": "Apa Itu `static_cast`?", "id": "Casting Tipe Statis." },
  { "en": "Apa Itu `dynamic_cast`?", "id": "Casting Tipe Dinamis." },
  { "en": "Apa Itu Pewarisan (Inheritance)?", "id": "Kelas Turunan Mewarisi Sifat Kelas Dasar." },
  { "en": "Apa Itu Polimorfisme?", "id": "Objek Dengan Tipe Berbeda Merespons." },
  { "en": "Apa Itu Fungsi Virtual?", "id": "Fungsi Yang Dapat Diganti." },
  { "en": "Apa Itu DPI (Direct Programming Interface)?", "id": "Menghubungkan SystemVerilog Dengan C/C++." },
  { "en": "Apa Itu Co-simulation?", "id": "Menjalankan Simulator Berbeda Secara Bersamaan." },
  { "en": "Apa Itu Akselerasi Emulasi?", "id": "Menggunakan Perangkat Keras Untuk Mempercepat." },
  { "en": "Apa Itu Kompilasi?", "id": "Menerjemahkan Kode Sumber Ke Kode Mesin." },
  { "en": "Apa Itu Interpretasi?", "id": "Mengeksekusi Kode Sumber Baris Demi Baris." },
  { "en": "Apakah HDL Biasanya Dikompilasi Atau Diinterpretasi?", "id": "Biasanya Dikompilasi Untuk Simulasi." },
  { "en": "Apa Itu Event Queue?", "id": "Struktur Data Untuk Menjadwalkan Peristiwa." },
  { "en": "Apa Itu Delta Cycle?", "id": "Langkah Simulasi Waktu Nol." },
  { "en": "Apa Itu VHDL-2008?", "id": "Versi Revisi Dari Standar VHDL." },
  { "en": "Apa Itu `all` Dalam Daftar Sensitivitas?", "id": "Kata Kunci Untuk Blok Kombinasional." },
  { "en": "Apa Itu SystemC?", "id": "Pustaka C++ Untuk Pemodelan Sistem." },
  { "en": "Apa Itu Electronic System-Level (ESL) Design?", "id": "Mendesain Pada Tingkat Abstraksi Tinggi." },
  { "en": "Apa Itu Bluespec SystemVerilog?", "id": "HDL Tingkat Tinggi." },
  { "en": "Apa Itu Desain Berbasis Aturan?", "id": "Mendeskripsikan Perilaku Sebagai Aturan." },
  { "en": "Apa Itu Guard?", "id": "Kondisi Untuk Menjalankan Aturan." },
  { "en": "Apa Itu Aksi?", "id": "Operasi Yang Dilakukan Oleh Aturan." },
  { "en": "Apa Itu Aturan Atomik?", "id": "Aturan Yang Dieksekusi Seketika." },
  { "en": "Apa Itu FPGA berbasis SRAM?", "id": "Konfigurasi Disimpan Dalam Sel Memori SRAM." },
  { "en": "Apa Itu FPGA berbasis Flash?", "id": "Konfigurasi Disimpan Dalam Memori Flash." },
  { "en": "Apa Itu FPGA Antifuse?", "id": "Diprogram Sekali Dan Tidak Dapat Diubah." },
  { "en": "Apa Itu Bitstream?", "id": "File Konfigurasi Untuk FPGA." },
  { "en": "Apa Itu Pemrograman JTAG?", "id": "Menggunakan Antarmuka JTAG Untuk Mengkonfigurasi." },
  { "en": "Apa Itu Soft Core Processor?", "id": "Prosesor Yang Diimplementasikan Dalam Logika FPGA." },
  { "en": "Contoh Soft Core Processor Adalah Apa?", "id": "Nios II, MicroBlaze." },
  { "en": "Apa Itu Hard Core Processor?", "id": "Prosesor Fisik Di Dalam Chip FPGA." },
  { "en": "Apa Itu DSP Slice?", "id": "Blok Perangkat Keras Khusus Untuk DSP." },
  { "en": "Apa Itu Block RAM (BRAM)?", "id": "Blok Memori Khusus Di FPGA." },
  { "en": "Apa Itu Transceiver Berkecepatan Tinggi?", "id": "Sirkuit Khusus Untuk Antarmuka Serial." },
  { "en": "Apa Itu Partial Reconfiguration?", "id": "Mengkonfigurasi Ulang Sebagian FPGA." },
  { "en": "Apa Itu Signed Number?", "id": "Bilangan Yang Dapat Bernilai Positif Atau Negatif." },
  { "en": "Apa Itu Unsigned Number?", "id": "Bilangan Yang Hanya Dapat Bernilai Positif." },
  { "en": "Apa Itu Fixed-Point Arithmetic?", "id": "Aritmetika Dengan Posisi Titik Radiks Tetap." },
  { "en": "Apa Itu Floating-Point Arithmetic?", "id": "Aritmetika Dengan Posisi Titik Radiks Mengambang." },
  { "en": "Standar Apa Untuk Floating-Point?", "id": "IEEE 754." },
  { "en": "Apa Itu CORDIC (Coordinate Rotation Digital Computer)?", "id": "Algoritma Untuk Menghitung Fungsi Trigonometri." },
  { "en": "Apa Itu Multiplier?", "id": "Sirkuit Untuk Melakukan Operasi Perkalian." },
  { "en": "Apa Itu Divider?", "id": "Sirkuit Untuk Melakukan Operasi Pembagian." },
  { "en": "Apa Itu Pemodelan Siklus Akurat?", "id": "Model Yang Cocok Dengan Perilaku Siklus." },
  { "en": "Apa Itu Pemodelan Register-Transfer Level (RTL)?", "id": "Mendeskripsikan Aliran Data Antar Register." },
  { "en": "Apa Itu Pemodelan Perilaku?", "id": "Mendeskripsikan Fungsi Tanpa Implementasi." },
  { "en": "Apa Itu Pemodelan Struktural?", "id": "Menghubungkan Instansi Komponen." },
  { "en": "Apa Itu Test Point?", "id": "Simpul Internal Yang Dapat Diamati." },
  { "en": "Apa Itu Cakupan Kode?", "id": "Ukuran Baris Kode Yang Dieksekusi." },
  { "en": "Apa Itu Cakupan Cabang?", "id": "Ukuran Cabang Keputusan Yang Diambil." },
  { "en": "Apa Itu Cakupan Kondisi?", "id": "Menguji Setiap Kondisi Boolean." },
  { "en": "Apa Itu Cakupan Toggle?", "id": "Menguji Transisi 0->1 Dan 1->0." },
  { "en": "Apa Itu Cakupan Mesin Keadaan?", "id": "Menguji Semua Keadaan Dan Transisi." },
  { "en": "Apa Itu Verifikasi Berbasis Simulasi?", "id": "Verifikasi Menggunakan Vektor Uji." },
  { "en": "Apa Itu Verifikasi Berbasis Formal?", "id": "Verifikasi Menggunakan Metode Matematis." },
  { "en": "Apa Itu Library?", "id": "Kumpulan Komponen Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu Desain Sinkronisasi?", "id": "Menangani Sinyal Antara Domain Asinkron." },
  { "en": "Apa Itu FIFO Asinkron?", "id": "FIFO Untuk Transfer Antar Domain Clock." },
  { "en": "Apa Itu Pointer Gray Code?", "id": "Digunakan Dalam FIFO Asinkron." },
  { "en": "Apa Itu Atribut?", "id": "Informasi Tambahan Tentang Objek HDL." },
  { "en": "Apa Atribut `'event` Dalam VHDL?", "id": "Benar Jika Sinyal Baru Saja Berubah." },
  { "en": "Apa Itu Tipe Data `time`?", "id": "Untuk Merepresentasikan Waktu Dalam Simulasi." },
  { "en": "Apa Itu Tipe Data `real`?", "id": "Untuk Merepresentasikan Bilangan Floating-Point." },
  { "en": "Apakah Tipe Data `real` Dapat Disintesis?", "id": "Umumnya Tidak, Hanya Untuk Simulasi." },
  { "en": "Apa Itu Paket `numeric_std`?", "id": "Paket VHDL Untuk Operasi Aritmetika." },
  { "en": "Apa Itu Paket `math_real`?", "id": "Paket VHDL Untuk Fungsi Matematika." },
  { "en": "Apa Itu Alias Dalam VHDL?", "id": "Memberikan Nama Alternatif Untuk Objek." },
  { "en": "Apa Itu Konfigurasi Dalam VHDL?", "id": "Memilih Arsitektur Untuk Instansi Entitas." },
  { "en": "Apa Itu Direct Instantiation?", "id": "Menginstansiasi Entitas Secara Langsung." },
  { "en": "Apa Itu Overloading?", "id": "Mendefinisikan Ulang Operator Atau Subprogram." },
  { "en": "Apa Itu Literal?", "id": "Nilai Konstan Dalam Kode." },
  { "en": "Apa Itu Literal String?", "id": "Urutan Karakter." },
  { "en": "Apa Itu Literal Bit String?", "id": "Urutan Bit (Contoh: X\"F0\")." },
  { "en": "Apa Itu Identifier?", "id": "Nama Yang Diberikan Untuk Objek HDL." },
  { "en": "Apa Aturan Untuk Identifier?", "id": "Harus Dimulai Dengan Huruf." },
  { "en": "Apa Itu Kata Kunci (Keyword)?", "id": "Kata Yang Dicadangkan Dalam Bahasa." },
  { "en": "Apa Itu `std_logic_vector`?", "id": "Array Satu Dimensi Dari `std_logic`." },
  { "en": "Bagaimana Cara Mendeklarasikan Array Dua Dimensi?", "id": "Menggunakan Tipe Array Dari Array." },
  { "en": "Apa Itu Port Unconstrained?", "id": "Port Yang Ukurannya Tidak Ditentukan." },
  { "en": "Apa Atribut `'length`?", "id": "Mengembalikan Panjang Dari Sebuah Array." },
  { "en": "Apa Itu Slice?", "id": "Bagian Dari Sebuah Vektor Atau Array." },
  { "en": "Apa Itu Skalar?", "id": "Tipe Data Yang Memiliki Nilai Tunggal." },
  { "en": "Apa Itu Tipe Komposit?", "id": "Tipe Data Yang Terdiri Dari Elemen." },
  { "en": "Apa Itu Subtipe?", "id": "Subset Dari Tipe Data Lain." },
  { "en": "Apa Itu Pernyataan `assert`?", "id": "Memeriksa Kondisi Dan Melaporkan Kegagalan." },
  { "en": "Apa Itu Tingkat Keparahan (Severity Level)?", "id": "Menunjukkan Tingkat Keseriusan Pesan." },
  { "en": "Apa Tingkat Keparahan Dalam VHDL?", "id": "Note, Warning, Error, Failure." },
  { "en": "Apa Itu File Teks?", "id": "File Yang Berisi Karakter ASCII." },
  { "en": "Apa Itu Logika Empat Nilai (Four-Value)?", "id": "0, 1, X, Z." },
  { "en": "Apa Itu Logika Sembilan Nilai (Nine-Value)?", "id": "Standar `std_logic_1164`." },
  { "en": "Apa Itu Pengoptimalan Batas Register?", "id": "Memindahkan Register Melintasi Logika Kombinasional." },
  { "en": "Apa Itu Retiming?", "id": "Teknik Pengoptimalan Waktu." },
  { "en": "Apa Itu Penggandaan Register (Register Duplication)?", "id": "Menggandakan Register Untuk Mengurangi Fan-out." },
  { "en": "Apa Itu Penyeimbangan Register (Register Balancing)?", "id": "Nama Lain Untuk Retiming." },
  { "en": "Apa Itu Desain Multi-Siklus?", "id": "Operasi Yang Membutuhkan Beberapa Siklus Clock." },
  { "en": "Apa Itu Jalur Kritis (Critical Path)?", "id": "Jalur Dengan Keterlambatan Terbesar." },
  { "en": "Bagaimana Cara Memperbaiki Pelanggaran Waktu?", "id": "Pipelining, Retiming, Atau Optimisasi Logika." },
  { "en": "Apa Itu Slack?", "id": "Perbedaan Waktu Tiba Dan Waktu Diperlukan." },
  { "en": "Apa Itu Slack Positif?", "id": "Berarti Kendala Waktu Terpenuhi." },
  { "en": "Apa Itu Slack Negatif?", "id": "Berarti Ada Pelanggaran Waktu." },
  { "en": "Apa Itu Analisis Jalur?", "id": "Menganalisis Keterlambatan Sepanjang Jalur Logika." },
  { "en": "Apa Itu Model Keterlambatan?", "id": "Model Untuk Keterlambatan Gerbang Dan Kawat." },
  { "en": "Apa Itu Library Waktu?", "id": "Berisi Informasi Waktu Untuk Sel." },
  { "en": "Apa Itu Propagated Clock?", "id": "Clock Yang Diperhitungkan Keterlambatan Jaringannya." },
  { "en": "Apa Itu Ideal Clock?", "id": "Clock Tanpa Keterlambatan Atau Skew." },
  { "en": "Apa Itu Uncertainty Clock?", "id": "Mewakili Jitter Dan Skew." },
  { "en": "Apa Itu Domain Clock?", "id": "Bagian Desain Yang Digerakkan Clock." },
  { "en": "Apa Itu Reset Sinkron?", "id": "Reset Yang Hanya Aktif Pada Tepi Clock." },
  { "en": "Apa Itu Reset Asinkron?", "id": "Reset Yang Bekerja Independen Dari Clock." },
  { "en": "Mana Yang Lebih Disukai: Sinkron Atau Asinkron?", "id": "Reset Sinkron Lebih Andal Untuk Sintesis." },
  { "en": "Apa Masalah Reset Asinkron?", "id": "Dapat Menyebabkan Metastabilitas Saat Dilepaskan." },
  { "en": "Apa Itu Reset Synchronizer?", "id": "Sirkuit Untuk Mensinkronkan Pelepasan Reset." },
  { "en": "Apa Itu Power-On Reset (POR)?", "id": "Sirkuit Yang Mereset Chip Saat Dinyalakan." },
  { "en": "Apa Itu Verifikasi Konsumsi Daya?", "id": "Menganalisis Dan Memverifikasi Penggunaan Daya." },
  { "en": "Apa Itu Analisis Daya Statis?", "id": "Menganalisis Daya Akibat Arus Bocor." },
  { "en": "Apa Itu Analisis Daya Dinamis?", "id": "Menganalisis Daya Akibat Aktivitas Switching." },
  { "en": "Apa Itu Switching Activity?", "id": "Tingkat Transisi Sinyal." },
  { "en": "Apa Itu SAIF (Switching Activity Interchange Format)?", "id": "File Yang Merekam Aktivitas Switching." },
  { "en": "Apa Itu Operator Shift?", "id": "Menggeser Bit Ke Kiri Atau Kanan." },
  { "en": "Apa Itu Pergeseran Logis?", "id": "Mengisi Dengan Nol." },
  { "en": "Apa Itu Pergeseran Aritmetika?", "id": "Mempertahankan Bit Tanda." },
  { "en": "Apa Itu Operator Rotate?", "id": "Menggeser Bit Dan Memutarnya Kembali." },
  { "en": "Apa Itu Carry Look-Ahead Adder?", "id": "Penjumlah Cepat Dengan Logika Prediksi." },
  { "en": "Apa Itu Pengganda Wallace Tree?", "id": "Struktur Pengganda Yang Cepat." },
  { "en": "Apa Itu Saturation Arithmetic?", "id": "Membatasi Hasil Ke Nilai Maksimum/Minimum." },
  { "en": "Apa Itu Barrel Shifter?", "id": "Sirkuit Yang Dapat Menggeser Banyak Bit." },
  { "en": "Apa Itu Priority Encoder?", "id": "Menentukan Input Prioritas Tertinggi." },
  { "en": "Apa Itu Termometer-ke-Biner Encoder?", "id": "Mengubah Representasi One-Hot." },
  { "en": "Apa Itu Blok Memori?", "id": "Array Memori Khusus Di FPGA." },
  { "en": "Apa Itu Inferensi Memori?", "id": "Alat Sintesis Mengenali Kode Memori." },
  { "en": "Apa Itu Inisialisasi Memori?", "id": "Memuat Memori Dengan Nilai Awal." },
  { "en": "Apa Itu File MIF (Memory Initialization File)?", "id": "File Teks Untuk Inisialisasi Memori." },
  { "en": "Apa Itu ROM?", "id": "Read-Only Memory." },
  { "en": "Apa Itu RAM?", "id": "Random-Access Memory." },
  { "en": "Apa Itu Register File?", "id": "Kumpulan Register Dengan Akses Cepat." },
  { "en": "Apa Itu Pengalamatan (Addressing)?", "id": "Proses Memilih Lokasi Memori." },
  { "en": "Apa Itu Dekoder Alamat?", "id": "Sirkuit Untuk Menerjemahkan Alamat." },
  { "en": "Apa Itu Peta Memori (Memory Map)?", "id": "Organisasi Alamat Dalam Sistem." },
  { "en": "Apa Itu Verifikasi Siklus Akurat?", "id": "Memastikan Perilaku Sama Di Setiap Siklus." },
  { "en": "Apa Itu Co-simulation?", "id": "Menggabungkan Simulator Berbeda." },
  { "en": "Apa Itu FPGA-in-the-Loop?", "id": "Menggunakan FPGA Untuk Mempercepat Simulasi." },
  { "en": "Apa Itu Pengujian Regresi?", "id": "Menjalankan Ulang Tes Setelah Perubahan." },
  { "en": "Apa Itu Skrip Otomasi?", "id": "Mengotomatiskan Proses Verifikasi." },
  { "en": "Apa Itu Debugging?", "id": "Proses Menemukan Dan Memperbaiki Bug." },
  { "en": "Apa Itu Breakpoint?", "id": "Menghentikan Simulasi Di Titik Tertentu." },
  { "en": "Apa Itu Pelacakan Sinyal?", "id": "Mengamati Nilai Sinyal Seiring Waktu." },
  { "en": "Apa Itu Simulator Event-Driven?", "id": "Hanya Mengevaluasi Saat Sesuatu Berubah." },
  { "en": "Apa Itu Simulator Cycle-Based?", "id": "Mengevaluasi Sekali Per Siklus Clock." },
  { "en": "Mana Yang Lebih Cepat: Event Atau Cycle?", "id": "Simulator Cycle-Based Umumnya Lebih Cepat." },
  { "en": "Apa Itu Netlist?", "id": "Representasi Desain Berbasis Gerbang." },
  { "en": "Apa Itu File Kendala (Constraint File)?", "id": "Menspesifikasikan Persyaratan Waktu Dan Fisik." },
  { "en": "Apa Itu SDC (Synopsys Design Constraints)?", "id": "Format Standar Untuk Kendala Waktu." },
  { "en": "Apa Itu Clock Period Constraint?", "id": "Mendefinisikan Frekuensi Operasi Clock." },
  { "en": "Apa Itu Input Delay Constraint?", "id": "Menspesifikasikan Waktu Sinyal Input." },
  { "en": "Apa Itu Output Delay Constraint?", "id": "Menspesifikasikan Persyaratan Waktu Sinyal Output." },
  { "en": "Apa Itu False Path?", "id": "Jalur Logika Yang Seharusnya Tidak Dianalisis." },
  { "en": "Apa Itu Multicycle Path?", "id": "Jalur Yang Diberi Lebih Dari Satu Siklus." },
  { "en": "Apa Itu Gaya Pengkodean (Coding Style)?", "id": "Konvensi Untuk Menulis Kode HDL." },
  { "en": "Mengapa Gaya Pengkodean Penting?", "id": "Meningkatkan Keterbacaan Dan Pemeliharaan." },
  { "en": "Apa Itu Kontrol Versi?", "id": "Sistem Untuk Melacak Perubahan Kode." },
  { "en": "Contoh Sistem Kontrol Versi Adalah Apa?", "id": "Git, Subversion." },
  { "en": "Apa Itu Repositori?", "id": "Tempat Penyimpanan Kode Dan Sejarahnya." },
  { "en": "Apa Itu `commit`?", "id": "Menyimpan Perubahan Ke Repositori." },
  { "en": "Apa Itu Komentar Kode?", "id": "Catatan Penjelasan Dalam Kode Sumber." },
  { "en": "Apa Itu Header File?", "id": "Berisi Deklarasi Untuk Dibagikan." },
  { "en": "Apa Itu Tipe Data `integer` Dalam VHDL?", "id": "Tipe Data Bilangan Bulat." },
  { "en": "Apa Rentang Tipe Data `natural`?", "id": "Nol Hingga Bilangan Bulat Positif." },
  { "en": "Apa Rentang Tipe Data `positive`?", "id": "Bilangan Bulat Positif Lebih Besar Nol." },
  { "en": "Apa Itu Tipe Data `real` Dalam VHDL?", "id": "Bilangan Floating-Point." },
  { "en": "Apa Itu Literal?", "id": "Representasi Teks Dari Nilai Konstan." },
  { "en": "Apa Itu Agregat Array?", "id": "Menentukan Nilai Untuk Elemen Array." },
  { "en": "Apa Itu Klausa `others`?", "id": "Menentukan Nilai Untuk Elemen Sisa." },
  { "en": "Apa Itu Tipe Akses (Access Type)?", "id": "Sama Dengan Pointer Di Bahasa Lain." },
  { "en": "Apa Itu Alokasi Memori Dinamis?", "id": "Mengalokasikan Memori Selama Eksekusi." },
  { "en": "Apa Itu File Tipe?", "id": "Mendeklarasikan Tipe Untuk Objek File." },
  { "en": "Apa Itu End-of-File (EOF)?", "id": "Menandakan Akhir Dari Sebuah File." },
  { "en": "Apa Itu `timescale` Dalam Verilog?", "id": "Direktif Untuk Menentukan Unit Waktu." },
  { "en": "Apa Itu Macro?", "id": "Penggantian Teks Yang Didefinisikan." },
  { "en": "Bagaimana Mendefinisikan Macro Dalam Verilog?", "id": "Menggunakan Direkif ``define`." },
  { "en": "Apa Itu `ifdef`?", "id": "Direktif Untuk Kompilasi Kondisional." },
  { "en": "Apa Itu Operator Reduksi?", "id": "Menerapkan Operasi Pada Bit-bit Vektor." },
  { "en": "Contoh Operator Reduksi Adalah Apa?", "id": "& (AND), | (OR), ^ (XOR)." },
  { "en": "Apa Itu Ekspresi Kondisional?", "id": "Sama Dengan Operator Ternary (?:)." },
  { "en": "Apa Itu `casex` Dalam Verilog?", "id": "Pernyataan Case Yang Menganggap X Dont Care." },
  { "en": "Apa Itu `casez` Dalam Verilog?", "id": "Pernyataan Case Yang Menganggap Z Dont Care." },
  { "en": "Apa Itu `full_case`?", "id": "Atribut Sintesis Yang Menyatakan Semua Kasus." },
  { "en": "Apa Itu `parallel_case`?", "id": "Atribut Sintesis Yang Menyatakan Kasus Paralel." },
  { "en": "Apa Itu Loop `forever`?", "id": "Loop Tak Terhingga Dalam Verilog." },
  { "en": "Apa Itu Loop `repeat`?", "id": "Mengulangi Blok Sebanyak Jumlah Tertentu." },
  { "en": "Apa Itu Loop `while`?", "id": "Mengulangi Blok Selama Kondisi Benar." },
  { "en": "Apa Itu Tugas (Task) Dalam Verilog?", "id": "Sama Dengan Prosedur." },
  { "en": "Apa Itu Fungsi (Function) Dalam Verilog?", "id": "Mengembalikan Nilai Tunggal." },
  { "en": "Apa Itu Fungsi Otomatis?", "id": "Variabel Lokal Dialokasikan Ulang." },
  { "en": "Apa Itu `defparam`?", "id": "Mengganti Nilai Parameter." },
  { "en": "Apa Itu Instansiasi Berparameter?", "id": "Memberikan Nilai Parameter Saat Instansiasi." },
  { "en": "Apa Itu Verifikasi Berbasis Cakupan?", "id": "Menggunakan Metrik Cakupan Untuk Mengukur." },
  { "en": "Apa Itu Covergroup Dalam SystemVerilog?", "id": "Menspesifikasikan Metrik Cakupan Fungsional." },
  { "en": "Apa Itu Coverpoint?", "id": "Menspesifikasikan Nilai Yang Harus Dicakup." },
  { "en": "Apa Itu Cross Coverage?", "id": "Mengukur Kombinasi Nilai Antar Coverpoint." },
  { "en": "Apa Itu Desain Berbasis Penegasan?", "id": "Menggunakan Penegasan Untuk Spesifikasi." },
  { "en": "Apa Itu Penegasan Konkuren?", "id": "Dievaluasi Berdasarkan Perilaku Terkait Clock." },
  { "en": "Apa Itu Penegasan Langsung?", "id": "Dievaluasi Seketika Di Dalam Kode." },
  { "en": "Apa Itu Antarmuka Pemrograman Aplikasi (API)?", "id": "Antarmuka Untuk Berinteraksi Dengan Perangkat Lunak." },
  { "en": "Apa Itu Skema Proteksi?", "id": "Mekanisme Untuk Melindungi Desain." },
  { "en": "Apa Itu Desain Multi-Tegangan?", "id": "Desain Yang Menggunakan Beberapa Level Tegangan." },
  { "en": "Apa Itu Power Domain?", "id": "Bagian Desain Dengan Suplai Tegangan." },
  { "en": "Apa Itu Level Shifter?", "id": "Mengubah Sinyal Antara Domain Tegangan." },
  { "en": "Apa Itu Isolation Cell?", "id": "Mengisolasi Sinyal Saat Power Domain Mati." },
  { "en": "Apa Itu Retention Register?", "id": "Menyimpan Keadaan Saat Daya Dimatikan." },
  { "en": "Apa Itu Clock Gating Berbasis Latch?", "id": "Implementasi Clock Gating Yang Andal." },
  { "en": "Apa Itu Resource Sharing?", "id": "Menggunakan Satu Komponen Untuk Banyak Operasi." },
  { "en": "Kapan Resource Sharing Digunakan?", "id": "Untuk Mengurangi Area Perangkat Keras." },
  { "en": "Apa Itu Chaining?", "id": "Menghubungkan Operasi Kombinasional." },
  { "en": "Apa Itu Register Transfer Level (RTL)?", "id": "Abstraksi Desain Yang Paling Umum." },
  { "en": "Apa Itu Verifikasi RTL?", "id": "Memastikan Fungsionalitas Kode RTL Benar." },
  { "en": "Apa Itu Linting Kode?", "id": "Menganalisis Kode Untuk Kesalahan Gaya." },
  { "en": "Apa Itu Bahasa Skrip?", "id": "Untuk Mengotomatiskan Aliran Desain." },
  { "en": "Apa Itu `force` Dan `release`?", "id": "Perintah Simulator Untuk Mengganti Nilai." },
  { "en": "Apa Itu Backdoor Access?", "id": "Mengakses Sinyal Internal Untuk Verifikasi." },
  { "en": "Apa Itu Error Correction Code (ECC)?", "id": "Kode Untuk Mendeteksi Dan Memperbaiki Kesalahan." },
  { "en": "Bagaimana ECC Diimplementasikan Dalam HDL?", "id": "Sebagai Logika Kombinasional Untuk Encoder/Decoder." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Tambahan Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu Parity Ganjil?", "id": "Jumlah Total Bit 1 Adalah Ganjil." },
  { "en": "Apa Itu Parity Genap?", "id": "Jumlah Total Bit 1 Adalah Genap." },
  { "en": "Apa Itu Parity Tree?", "id": "Struktur Efisien Untuk Menghasilkan Paritas." },
  { "en": "Apa Itu AMBA (Advanced Microcontroller Bus Architecture)?", "id": "Standar Bus On-Chip." },
  { "en": "Apa Itu AXI (Advanced eXtensible Interface)?", "id": "Protokol Kinerja Tinggi Dalam AMBA." },
  { "en": "Apa Itu Kanal AXI?", "id": "Tulis Alamat, Tulis Data, Baca Alamat." },
  { "en": "Apa Itu AHB (Advanced High-performance Bus)?", "id": "Protokol Bus AMBA Lainnya." },
  { "en": "Apa Itu APB (Advanced Peripheral Bus)?", "id": "Protokol Bus Sederhana Untuk Periferal." },
  { "en": "Apa Itu UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Sirkuit Untuk Komunikasi Serial." },
  { "en": "Apa Itu Baud Rate?", "id": "Tingkat Simbol Dalam Komunikasi Serial." },
  { "en": "Apa Itu Start Bit?", "id": "Menandakan Awal Transmisi Karakter." },
  { "en": "Apa Itu Stop Bit?", "id": "Menandakan Akhir Transmisi Karakter." },
  { "en": "Apa Itu I2C (Inter-Integrated Circuit)?", "id": "Bus Dua Kawat Untuk Komunikasi." },
  { "en": "Apa Dua Sinyal Dalam I2C?", "id": "Serial Data (SDA) Dan Serial Clock (SCL)." },
  { "en": "Apa Itu SPI (Serial Peripheral Interface)?", "id": "Antarmuka Serial Empat Kawat." },
  { "en": "Apa Empat Sinyal Dalam SPI?", "id": "SCLK, MOSI, MISO, SS." },
  { "en": "Apa Itu Transceiver?", "id": "Perangkat Yang Dapat Mengirim Dan Menerima." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital?", "id": "Memproses Sinyal Dalam Domain Digital." },
  { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Digital Tanpa Umpan Balik." },
  { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Digital Dengan Umpan Balik." },
  { "en": "Apa Itu MAC (Multiply-Accumulate) Unit?", "id": "Operasi Umum Dalam DSP." },
  { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Dasar Dalam DSP." },
  { "en": "Apa Itu Fast Fourier Transform (FFT)?", "id": "Algoritma Untuk Menghitung DFT." },
  { "en": "Apa Itu Representasi Titik Tetap (Fixed-Point)?", "id": "Representasi Bilangan Dengan Skala Tetap." },
  { "en": "Apa Itu Kesalahan Kuantisasi?", "id": "Kesalahan Akibat Representasi Dengan Bit." },
  { "en": "Apa Itu Saturation?", "id": "Membatasi Nilai Ke Rentang Maksimum." },
  { "en": "Apa Itu Wrapping?", "id": "Memutar Kembali Nilai Saat Overflow." },
  { "en": "Apa Itu Verifikasi Properti Formal (FPV)?", "id": "Menggunakan Bukti Matematis." },
  { "en": "Apa Itu Model Checking?", "id": "Teknik Dalam Verifikasi Properti Formal." },
  { "en": "Apa Itu Bounded Model Checking?", "id": "Memeriksa Properti Hingga Kedalaman Batas." },
  { "en": "Apa Itu Bahasa Sinkron?", "id": "Seperti Esterel, Lustre." },
  { "en": "Apa Itu Pemodelan Berbasis Komponen?", "id": "Membangun Sistem Dari Komponen." },
  { "en": "Apa Itu Desain Berbasis Platform?", "id": "Mendesain Untuk Platform Perangkat Keras." },
  { "en": "Apa Itu Reusabilitas Desain?", "id": "Kemampuan Menggunakan Kembali Bagian Desain." },
  { "en": "Apa Itu Blok IP?", "id": "Unit Fungsional Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu SoC (System-on-Chip)?", "id": "Seluruh Sistem Dalam Satu Chip." },
  { "en": "Apa Itu `others` Dalam Pernyataan Case?", "id": "Menangkap Semua Nilai Yang Tidak Tercantum." },
  { "en": "Apa Itu `null` Dalam VHDL?", "id": "Pernyataan Yang Tidak Melakukan Apa-apa." },
  { "en": "Apa Itu Tipe Data Fisik?", "id": "Tipe Data Dengan Unit (Contoh: ns)." },
  { "en": "Apa Itu `use` Clause Dalam VHDL?", "id": "Membuat Deklarasi Dari Library Terlihat." },
  { "en": "Apa Itu Konversi Tipe?", "id": "Mengubah Nilai Dari Satu Tipe Ke Tipe Lain." },
  { "en": "Apa Itu Fungsi Konversi?", "id": "Fungsi Untuk Mengubah Tipe Data." },
  { "en": "Apa Itu `to_integer`?", "id": "Fungsi Untuk Mengubah Vektor Menjadi Integer." },
  { "en": "Apa Itu `to_unsigned`?", "id": "Fungsi Untuk Mengubah Integer Menjadi Unsigned." },
  { "en": "Apa Itu `'instance_name` Dalam VHDL?", "id": "Label Untuk Instansiasi Komponen." },
  { "en": "Apa Itu `port map`?", "id": "Menghubungkan Port Instansi Ke Sinyal Lokal." },
  { "en": "Apa Itu Pemetaan Positional?", "id": "Menghubungkan Port Berdasarkan Urutan." },
  { "en": "Apa Itu Pemetaan Nominal?", "id": "Menghubungkan Port Berdasarkan Nama." },
  { "en": "Mana Yang Lebih Disarankan: Positional Atau Nominal?", "id": "Pemetaan Nominal Lebih Aman Dan Jelas." },
  { "en": "Apa Itu `disconnect`?", "id": "Memutuskan Driver Dari Sinyal." },
  { "en": "Apa Itu Sinyal Guarded?", "id": "Sinyal Yang Nilainya Dapat Diputus." },
  { "en": "Apa Itu `timescale` Dalam Verilog?", "id": "Menentukan Unit Waktu Dan Presisi." },
  { "en": "Apa Itu `default` Dalam Pernyataan Case?", "id": "Sama Seperti `others` Dalam VHDL." },
  { "en": "Apa Itu Blok `initial`?", "id": "Blok Kode Yang Dijalankan Sekali." },
  { "en": "Di Mana Blok `initial` Digunakan?", "id": "Terutama Di Dalam Testbench." },
  { "en": "Apa Itu `$display`?", "id": "Tugas Sistem Verilog Untuk Mencetak Teks." },
  { "en": "Apa Itu `$monitor`?", "id": "Mencetak Teks Saat Sinyal Berubah." },
  { "en": "Apa Itu `$stop`?", "id": "Menghentikan Simulasi." },
  { "en": "Apa Itu `$finish`?", "id": "Mengakhiri Simulasi." },
  { "en": "Apa Itu `$time`?", "id": "Fungsi Sistem Yang Mengembalikan Waktu." },
  { "en": "Apa Itu `reg` Multi-bit?", "id": "Contoh: `reg [7:0] data`." },
  { "en": "Apa Itu `wire` Multi-bit?", "id": "Contoh: `wire [3:0] address`." },
  { "en": "Apa Itu Operator Bitwise?", "id": "Beroperasi Pada Setiap Bit Vektor." },
  { "en": "Apa Itu Bitwise AND?", "id": "Operator `&`." },
  { "en": "Apa Itu Bitwise OR?", "id": "Operator `|`." },
  { "en": "Apa Itu Bitwise NOT?", "id": "Operator `~`." },
  { "en": "Apa Itu Operator Logika?", "id": "Memperlakukan Seluruh Vektor Sebagai Boolean." },
  { "en": "Apa Itu Logical AND?", "id": "Operator `&&`." },
  { "en": "Apa Itu Logical OR?", "id": "Operator `||`." },
  { "en": "Apa Itu Logical NOT?", "id": "Operator `!`." },
  { "en": "Apa Itu Operator Kesetaraan?", "id": "== (Sama Dengan), != (Tidak Sama)." },
  { "en": "Apa Itu Operator Kesetaraan Case?", "id": "===, !== (Membandingkan X Dan Z)." },
  { "en": "Apa Itu Array Asosiatif?", "id": "Array Yang Diindeks Oleh Nilai Apapun." },
  { "en": "Apa Itu Antrian (Queue)?", "id": "Array Berukuran Variabel." },
  { "en": "Apa Itu Struct?", "id": "Tipe Data Yang Mengelompokkan Variabel." },
  { "en": "Apa Itu Union?", "id": "Beberapa Variabel Berbagi Lokasi Memori Sama." },
  { "en": "Apa Itu `typedef`?", "id": "Membuat Nama Baru Untuk Tipe Data." },
  { "en": "Apa Itu `enum`?", "id": "Tipe Data Dengan Daftar Nilai Bernama." },
  { "en": "Apa Itu `always_comb`?", "id": "Blok SystemVerilog Untuk Logika Kombinasional." },
  { "en": "Apa Itu `always_ff`?", "id": "Blok SystemVerilog Untuk Flip-Flop." },
  { "en": "Apa Itu `always_latch`?", "id": "Blok SystemVerilog Untuk Latch." },
  { "en": "Apa Itu Physically Unclonable Function (PUF)?", "id": "Fungsi Berbasis Variasi Fisik." },
  { "en": "Untuk Apa PUF Digunakan?", "id": "Untuk Keamanan Perangkat Keras Dan Kunci." },
  { "en": "Bagaimana Cara Membuat PUF Dalam HDL?", "id": "Memanfaatkan Keterlambatan Atau Sel Memori." },
  { "en": "Apa Itu Hardware Trojan?", "id": "Sirkuit Jahat Yang Dimasukkan Ke Desain." },
  { "en": "Apa Itu Side-Channel Attack?", "id": "Serangan Berdasarkan Informasi Fisik." },
  { "en": "Contoh Side-Channel Attack Adalah Apa?", "id": "Analisis Daya, Analisis Waktu." },
  { "en": "Bagaimana HDL Dapat Melawan Serangan Ini?", "id": "Dengan Menambahkan Operasi Acak Atau Dummy." },
  { "en": "Apa Itu Masking?", "id": "Teknik Kriptografi Untuk Menyembunyikan Nilai." },
  { "en": "Apa Itu Operand Isolation?", "id": "Teknik Daya Rendah." },
  { "en": "Bagaimana Operand Isolation Bekerja?", "id": "Mencegah Switching Yang Tidak Perlu." },
  { "en": "Apa Itu Desain Multi-Vth?", "id": "Menggunakan Transistor Dengan Tegangan Ambang Berbeda." },
  { "en": "Apa Itu Transistor High-Vth?", "id": "Arus Bocor Rendah, Lebih Lambat." },
  { "en": "Apa Itu Transistor Low-Vth?", "id": "Lebih Cepat, Arus Bocor Tinggi." },
  { "en": "Apa Itu State Retention Power Gating?", "id": "Menyimpan Keadaan Register Saat Daya Mati." },
  { "en": "Apa Itu UVM (Universal Verification Methodology)?", "id": "Metodologi Standar Industri Untuk Verifikasi." },
  { "en": "Apa Itu Agent Dalam UVM?", "id": "Komponen Yang Mengandung Driver, Monitor." },
  { "en": "Apa Itu Sequencer?", "id": "Mengontrol Urutan Transaksi." },
  { "en": "Apa Itu Sequence?", "id": "Mendefinisikan Urutan Transaksi." },
  { "en": "Apa Itu Fasa UVM?", "id": "Tahapan Terstruktur Dalam Testbench UVM." },
  { "en": "Contoh Fasa UVM Adalah Apa?", "id": "Build, Connect, Run, Report." },
  { "en": "Apa Itu Factory Dalam UVM?", "id": "Mekanisme Untuk Membuat Objek Dan Komponen." },
  { "en": "Apa Itu TLM (Transaction-Level Modeling)?", "id": "Komunikasi Abstrak Berbasis Transaksi." },
  { "en": "Apa Itu Port TLM?", "id": "Titik Koneksi Untuk Komunikasi TLM." },
  { "en": "Apa Itu Formal Property Verification (FPV)?", "id": "Verifikasi Berbasis Bukti Matematis." },
  { "en": "Apa Itu Bounded Proof?", "id": "Bukti Yang Valid Hingga Kedalaman Siklus." },
  { "en": "Apa Itu Unbounded Proof?", "id": "Bukti Yang Valid Untuk Semua Waktu." },
  { "en": "Apa Itu Cover Property?", "id": "Penegasan Untuk Memeriksa Apakah Sesuatu Terjadi." },
  { "en": "Apa Itu Assert Property?", "id": "Penegasan Untuk Memeriksa Sesuatu Tidak Pernah." },
  { "en": "Apa Itu Urutan (Sequence) Dalam SVA?", "id": "Mendefinisikan Pola Perilaku Sinyal." },
  { "en": "Apa Itu Operator Implikasi?", "id": "|-> Atau |=>." },
  { "en": "Apa Itu Logic Equivalence Check?", "id": "Membandingkan Fungsionalitas Dua Netlist." },
  { "en": "Apa Itu Register CORDIC?", "id": "Implementasi Algoritma CORDIC." },
  { "en": "Apa Itu Radix-2 FFT?", "id": "Algoritma FFT Yang Umum." },
  { "en": "Apa Itu Butterfly Structure?", "id": "Operasi Dasar Dalam Algoritma FFT." },
  { "en": "Apa Itu Bit Reversal?", "id": "Pengurutan Ulang Data Untuk FFT." },
  { "en": "Apa Itu Twiddle Factor?", "id": "Konstanta Kompleks Dalam FFT." },
  { "en": "Apa Itu Desain Toleran Kesalahan?", "id": "Desain Yang Dapat Beroperasi." },
  { "en": "Apa Itu Redundansi Tiga Kali Lipat (TMR)?", "id": "Menggunakan Tiga Modul Dan Pemilih." },
  { "en": "Apa Itu Pemilih Mayoritas (Majority Voter)?", "id": "Memilih Output Yang Paling Umum." },
  { "en": "Apa Itu Single Event Upset (SEU)?", "id": "Bit Flip Akibat Partikel Radiasi." },
  { "en": "Bagaimana Melindungi Dari SEU?", "id": "Menggunakan Register Yang Dikeraskan Atau ECC." },
  { "en": "Apa Itu Desain Top-Down?", "id": "Memulai Dari Level Sistem Turun." },
  { "en": "Apa Itu Desain Bottom-Up?", "id": "Memulai Dari Level Gerbang Naik." },
  { "en": "Apa Itu Platform-Based Design?", "id": "Mendesain Untuk Platform Perangkat Keras." },
  { "en": "Apa Itu NoC (Network-on-Chip)?", "id": "Infrastruktur Komunikasi Di Dalam Chip." },
  { "en": "Apa Itu Router Dalam NoC?", "id": "Mengalihkan Paket Data Antar Node." },
  { "en": "Apa Itu Topologi NoC?", "id": "Seperti Mesh, Torus, Atau Ring." },
  { "en": "Apa Itu Paketisasi?", "id": "Memecah Data Menjadi Paket-paket." },
  { "en": "Apa Itu Flow Control?", "id": "Mengatur Aliran Data Untuk Mencegah." },
  { "en": "Apa Itu Deadlock?", "id": "Situasi Dimana Paket Tidak Dapat Bergerak." },
  { "en": "Apa Itu Abstraksi?", "id": "Menyembunyikan Detail Implementasi." },
  { "en": "Apa Itu Refinement?", "id": "Menambahkan Detail Implementasi Ke Model." },
  { "en": "Apa Itu Tipe Data Abstrak?", "id": "Tipe Yang Didefinisikan Oleh Operasinya." },
  { "en": "Apa Itu `generate` Loop Dalam VHDL?", "id": "Membuat Struktur Berulang Secara Konkuren." },
  { "en": "Apa Itu `generate` If Dalam VHDL?", "id": "Membuat Struktur Secara Kondisional." },
  { "en": "Apa Itu Blok `component`?", "id": "Mendeklarasikan Antarmuka Komponen." },
  { "en": "Apa Itu `port map`?", "id": "Menghubungkan Sinyal Ke Port Komponen." },
  { "en": "Apa Itu Operator `&` Dalam VHDL?", "id": "Operator Penggabungan (Concatenation)." },
  { "en": "Apa Itu Tipe `boolean`?", "id": "Hanya Dapat Bernilai True Atau False." },
  { "en": "Apa Itu Tipe `bit`?", "id": "Hanya Dapat Bernilai '0' Atau '1'." },
  { "en": "Apa Beda `bit` Dan `std_logic`?", "id": "`std_logic` Memiliki Lebih Banyak Nilai." },
  { "en": "Apa Itu Tipe `character`?", "id": "Merepresentasikan Satu Karakter ASCII." },
  { "en": "Apa Itu Tipe `string`?", "id": "Array Dari Tipe `character`." },
  { "en": "Apa Itu `variable`?", "id": "Objek Penyimpanan Lokal Di Dalam Proses." },
  { "en": "Kapan Variabel Diperbarui?", "id": "Seketika, Tanpa Penundaan." },
  { "en": "Apa Itu `shared variable`?", "id": "Variabel Yang Dapat Dibagi Antar Proses." },
  { "en": "Mengapa `shared variable` Harus Dihindari?", "id": "Dapat Menyebabkan Kondisi Lomba (Race Condition)." },
  { "en": "Apa Itu `signal`?", "id": "Merepresentasikan Kawat Atau Register." },
  { "en": "Kapan Sinyal Diperbarui?", "id": "Di Akhir Langkah Simulasi Delta." },
  { "en": "Apa Itu Driver Sinyal?", "id": "Sumber Nilai Untuk Sebuah Sinyal." },
  { "en": "Bisakah Sinyal Memiliki Banyak Driver?", "id": "Ya, Jika Tipenya Resolved." },
  { "en": "Apa Itu Pernyataan `report`?", "id": "Mencetak Pesan Selama Simulasi." },
  { "en": "Apa Itu `synthesis tool`?", "id": "Menerjemahkan Kode HDL Ke Gerbang." },
  { "en": "Apa Itu `linter`?", "id": "Memeriksa Kode Untuk Kesalahan Sintaks." },
  { "en": "Apa Itu `simulator`?", "id": "Mengeksekusi Kode HDL Untuk Verifikasi." },
  { "en": "Apa Itu `waveform viewer`?", "id": "Menampilkan Nilai Sinyal Secara Grafis." },
  { "en": "Apa Itu `elaboration`?", "id": "Tahap Membangun Hirarki Desain." },
  { "en": "Apa Itu `initialization`?", "id": "Tahap Menetapkan Nilai Awal Sinyal." },
  { "en": "Apa Itu `execution`?", "id": "Tahap Menjalankan Simulasi." },
  { "en": "Apa Itu `timescale`?", "id": "Direktif Verilog Untuk Waktu." },
  { "en": "Apa Itu `+incdir`?", "id": "Opsi Kompiler Untuk Direktori Include." },
  { "en": "Apa Itu `define`?", "id": "Direktif Verilog Untuk Mendefinisikan Makro." },
  { "en": "Apa Itu Verilog-XL?", "id": "Simulator Verilog Klasik Dari Cadence." },
  { "en": "Apa Itu VCS?", "id": "Simulator Verilog Kinerja Tinggi Synopsys." },
  { "en": "Apa Itu ModelSim/Questa?", "id": "Simulator HDL Dari Mentor Graphics." },
  { "en": "Apa Itu Xilinx Vivado?", "id": "Lingkungan Desain Untuk FPGA Xilinx." },
  { "en": "Apa Itu Intel Quartus?", "id": "Lingkungan Desain Untuk FPGA Intel." },
  { "en": "Apa Itu `task`?", "id": "Subrutin Dalam Verilog." },
  { "en": "Apa Itu `function`?", "id": "Subrutin Yang Mengembalikan Nilai." },
  { "en": "Apa Perbedaan `task` Dan `function`?", "id": "Fungsi Tidak Dapat Memiliki Penundaan." },
  { "en": "Apa Itu Tugas Sistem (System Task)?", "id": "Perintah Built-in (Contoh: `$display`)." },
  { "en": "Apa Itu Literal `'b`?", "id": "Merepresentasikan Nilai Biner." },
  { "en": "Apa Itu Literal `'h`?", "id": "Merepresentasikan Nilai Heksadesimal." },
  { "en": "Apa Itu Literal `'d`?", "id": "Merepresentasikan Nilai Desimal." },
  { "en": "Apa Itu Literal `'o`?", "id": "Merepresentasikan Nilai Oktal." },
  { "en": "Apa Itu Operator `~&`?", "id": "Gerbang NAND Bitwise." },
  { "en": "Apa Itu Operator `~|`?", "id": "Gerbang NOR Bitwise." },
  { "en": "Apa Itu Operator `~^`?", "id": "Gerbang XNOR Bitwise." },
  { "en": "Apa Itu Operator `?:`?", "id": "Operator Kondisional Atau Ternary." },
  { "en": "Apa Itu `case` Inside?", "id": "Fitur SystemVerilog Untuk Perbandingan." },
  { "en": "Apa Itu `wildcard`?", "id": "Karakter Yang Cocok Dengan Apapun." },
  { "en": "Apa Itu `packed array`?", "id": "Array Yang Direpresentasikan Sebagai Vektor." },
  { "en": "Apa Itu `unpacked array`?", "id": "Array Dari Elemen-elemen." },
  { "en": "Apa Itu `struct`?", "id": "Tipe Data Untuk Mengelompokkan Variabel." },
  { "en": "Apa Itu `union`?", "id": "Variabel Yang Berbagi Memori." },
  { "en": "Apa Itu Tagged Union?", "id": "Union Dengan Tag Untuk Tipe." },
  { "en": "Apa Itu Clock Divider?", "id": "Sirkuit Untuk Mengurangi Frekuensi Clock." },
  { "en": "Apa Itu Clock Multiplier?", "id": "Sirkuit Untuk Meningkatkan Frekuensi Clock." },
  { "en": "Apa Itu PLL (Phase-Locked Loop)?", "id": "Sirkuit Untuk Sintesis Frekuensi." },
  { "en": "Apa Itu DCM (Digital Clock Manager)?", "id": "Fitur FPGA Untuk Manajemen Clock." },
  { "en": "Apa Itu Deserializer?", "id": "Mengubah Data Serial Menjadi Paralel." },
  { "en": "Apa Itu Serializer?", "id": "Mengubah Data Paralel Menjadi Serial." },
  { "en": "Apa Itu SerDes (Serializer/Deserializer)?", "id": "Sirkuit Yang Menggabungkan Keduanya." },
  { "en": "Apa Itu PRBS (Pseudo-Random Binary Sequence)?", "id": "Urutan Biner Acak Semu." },
  { "en": "Untuk Apa PRBS Digunakan?", "id": "Untuk Pengujian Antarmuka Berkecepatan Tinggi." },
  { "en": "Apa Itu Eye Diagram?", "id": "Visualisasi Kualitas Sinyal Serial." },
  { "en": "Apa Itu Buka Mata (Eye Opening)?", "id": "Area Jelas Di Tengah Diagram." },
  { "en": "Apa Itu Bathtub Curve?", "id": "Grafik Bit Error Rate." },
  { "en": "Apa Itu Ekualisasi?", "id": "Mengkompensasi Distorsi Kanal." },
  { "en": "Apa Itu Pre-emphasis?", "id": "Meningkatkan Amplitudo Transisi Sinyal." },
  { "en": "Apa Itu De-emphasis?", "id": "Mengurangi Amplitudo Frekuensi Tinggi." },
  { "en": "Apa Itu FIR (Finite Impulse Response) Filter?", "id": "Jenis Filter Digital." },
  { "en": "Apa Itu Koefisien Filter?", "id": "Konstanta Yang Mendefinisikan Respons Filter." },
  { "en": "Apa Itu Jendela (Windowing)?", "id": "Fungsi Untuk Mendesain Filter FIR." },
  { "en": "Apa Itu DSP (Digital Signal Processing) Slice?", "id": "Blok Perangkat Keras Di FPGA." },
  { "en": "Apa Itu Intellectual Property (IP)?", "id": "Komponen Desain Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu Bus Wishbone?", "id": "Spesifikasi Antarmuka On-Chip." },
  { "en": "Apa Itu Avalon Bus?", "id": "Antarmuka On-Chip Milik Intel/Altera." },
  { "en": "Apa Itu CoreConnect Bus?", "id": "Arsitektur Bus On-Chip IBM." },
  { "en": "Apa Itu Jaringan On-Chip (NoC)?", "id": "Infrastruktur Komunikasi Untuk SoC." },
  { "en": "Apa Itu Topologi Mesh?", "id": "Setiap Node Terhubung Ke Tetangga." },
  { "en": "Apa Itu Wormhole Routing?", "id": "Teknik Perutean Paket." },
  { "en": "Apa Itu Virtual Channel?", "id": "Membagi Buffer Fisik Menjadi Beberapa Antrian." },
  { "en": "Apa Itu Flow Control?", "id": "Mekanisme Untuk Mencegah Kemacetan." },
  { "en": "Apa Itu Credit-Based Flow Control?", "id": "Metode Kontrol Aliran Umum." },
  { "en": "Apa Itu Keamanan Perangkat Keras?", "id": "Melindungi Desain Dari Serangan." },
  { "en": "Apa Itu Obfuscation?", "id": "Membuat Desain Sulit Dipahami." },
  { "en": "Apa Itu Logic Locking?", "id": "Mengunci Fungsionalitas Sirkuit." },
  { "en": "Apa Itu Kunci Aktivasi?", "id": "Kunci Biner Untuk Membuka Sirkuit." },
  { "en": "Apa Itu Serangan SAT (Boolean Satisfiability)?", "id": "Serangan Terhadap Sirkuit Terkunci." },
  { "en": "Apa Itu Rekayasa Balik (Reverse Engineering)?", "id": "Menganalisis Desain Untuk Memahaminya." },
  { "en": "Apa Itu Pemalsuan IC?", "id": "Membuat Dan Menjual Chip Palsu." },
  { "en": "Apa Itu Overproduction?", "id": "Fabrikasi Membuat Lebih Banyak Chip." },
  { "en": "Apa Itu Desain Berbasis Kepercayaan?", "id": "Memastikan Kepercayaan Sepanjang Rantai Pasokan." },
  { "en": "Apa Itu Analisis Waktu?", "id": "Sama Dengan Analisis Waktu Statis." },
  { "en": "Apa Itu Linting CDC?", "id": "Memeriksa Masalah Clock Domain Crossing." },
  { "en": "Apa Itu Model Verifikasi?", "id": "Model Referensi Untuk Perilaku Benar." },
  { "en": "Apa Itu Golden Model?", "id": "Model Referensi Terpercaya." },
  { "en": "Apa Itu Opcodes?", "id": "Kode Operasi Instruksi Mesin." },
  { "en": "Apa Itu Instruction Set Architecture (ISA)?", "id": "Bagian Arsitektur Komputer." },
  { "en": "Apa Itu Reduced Instruction Set Computer (RISC)?", "id": "Arsitektur Komputer Dengan Instruksi Sederhana." },
  { "en": "Apa Itu Complex Instruction Set Computer (CISC)?", "id": "Arsitektur Dengan Instruksi Yang Kompleks." },
  { "en": "Apa Itu Harvard Architecture?", "id": "Memisahkan Memori Instruksi Dan Data." },
  { "en": "Apa Itu Von Neumann Architecture?", "id": "Menggunakan Memori Yang Sama Untuk Instruksi." },
  { "en": "Apa Itu Bahasa Assembly?", "id": "Bahasa Pemrograman Tingkat Rendah." },
  { "en": "Apa Itu Kompiler?", "id": "Menerjemahkan Bahasa Tingkat Tinggi Ke Mesin." },
  { "en": "Apa Itu Linker?", "id": "Menggabungkan File Objek Menjadi Eksekutabel." },
  { "en": "Apa Itu Loader?", "id": "Memuat Program Ke Memori." },
  { "en": "Apa Itu Sistem Operasi (OS)?", "id": "Perangkat Lunak Yang Mengelola Perangkat Keras." },
  { "en": "Apa Itu Kernel?", "id": "Inti Dari Sistem Operasi." },
  { "en": "Apa Itu Tipe Data `file` Dalam VHDL?", "id": "Untuk Mendeklarasikan Objek File." },
  { "en": "Bagaimana Cara Membuka File Dalam VHDL?", "id": "Menggunakan Prosedur `file_open`." },
  { "en": "Bagaimana Cara Menulis Ke File Teks?", "id": "Menggunakan Prosedur `write` Dan `writeline`." },
  { "en": "Bagaimana Cara Membaca Dari File Teks?", "id": "Menggunakan Prosedur `read` Dan `readline`." },
  { "en": "Apa Itu `textio`?", "id": "Paket Standar VHDL Untuk Operasi File." },
  { "en": "Apa Itu `$fopen` Dalam Verilog?", "id": "Fungsi Sistem Untuk Membuka File." },
  { "en": "Apa Itu `$fwrite` Dalam Verilog?", "id": "Fungsi Sistem Untuk Menulis Ke File." },
  { "en": "Apa Itu `$fscanf` Dalam Verilog?", "id": "Fungsi Sistem Untuk Membaca Dari File." },
  { "en": "Apa Itu `$fclose` Dalam Verilog?", "id": "Fungsi Sistem Untuk Menutup File." },
  { "en": "Apa Itu Mode Akses File?", "id": "Baca, Tulis, Atau Tambah." },
  { "en": "Apa Itu Atribut `'range`?", "id": "Mengembalikan Rentang Dari Sebuah Array." },
  { "en": "Apa Itu Atribut `'reverse_range`?", "id": "Mengembalikan Rentang Terbalik." },
  { "en": "Apa Itu Atribut `'left`?", "id": "Mengembalikan Batas Kiri Rentang." },
  { "en": "Apa Itu Atribut `'right`?", "id": "Mengembalikan Batas Kanan Rentang." },
  { "en": "Apa Itu Atribut `'high`?", "id": "Mengembalikan Batas Atas Rentang." },
  { "en": "Apa Itu Atribut `'low`?", "id": "Mengembalikan Batas Bawah Rentang." },
  { "en": "Apa Itu Pernyataan `block`?", "id": "Mengelompokkan Pernyataan Konkuren." },
  { "en": "Apa Itu Guard Block?", "id": "Blok Yang Dieksekusi Berdasarkan Ekspresi Boolean." },
  { "en": "Apa Itu `disable` Dalam Verilog?", "id": "Menghentikan Eksekusi Blok Bernama." },
  { "en": "Apa Itu Event?", "id": "Objek Sinkronisasi Dalam Verilog." },
  { "en": "Bagaimana Memicu Event?", "id": "Menggunakan Operator `->`." },
  { "en": "Bagaimana Menunggu Event?", "id": "Menggunakan Operator `@`." },
  { "en": "Apa Itu VHDL Foreign Language Interface (FLI)?", "id": "Antarmuka Untuk Memanggil Kode Bahasa Lain." },
  { "en": "Apa Itu `specify` Block Dalam Verilog?", "id": "Untuk Mendefinisikan Keterlambatan Jalur." },
  { "en": "Apa Itu Keterlambatan Modul Jalur?", "id": "Keterlambatan Antara Input Dan Output." },
  { "en": "Apa Itu Verifikasi Berbasis Sifat?", "id": "Sama Dengan Verifikasi Berbasis Penegasan." },
  { "en": "Apa Itu Sifat Liveness?", "id": "Sesuatu Yang Baik Akhirnya Terjadi." },
  { "en": "Apa Itu Sifat Safety?", "id": "Sesuatu Yang Buruk Tidak Pernah Terjadi." },
  { "en": "Apa Itu Counterexample?", "id": "Jejak Simulasi Yang Melanggar Properti." },
  { "en": "Apa Itu Desain Berbasis Antarmuka?", "id": "Mendesain Modul Berdasarkan Antarmuka." },
  { "en": "Apa Itu Abstraksi Perilaku?", "id": "Menyembunyikan Detail Implementasi Internal." },
  { "en": "Apa Itu Enkapsulasi?", "id": "Menggabungkan Data Dan Metode." },
  { "en": "Apa Itu Kelas Parameterisasi?", "id": "Kelas Dengan Parameter Yang Dapat Dikonfigurasi." },
  { "en": "Apa Itu Constraint Solver?", "id": "Mesin Yang Memecahkan Kendala." },
  { "en": "Apa Itu Distribusi Constraint?", "id": "Mengontrol Probabilitas Nilai Acak." },
  { "en": "Apa Itu Pre-synthesis Simulation?", "id": "Simulasi Kode RTL." },
  { "en": "Apa Itu Post-synthesis Simulation?", "id": "Simulasi Netlist Gerbang Level." },
  { "en": "Apa Itu Post-layout Simulation?", "id": "Simulasi Setelah Penempatan Dan Perutean." },
  { "en": "Apa Itu Skew Jaringan Clock?", "id": "Perbedaan Waktu Tiba Clock Maksimum." },
  { "en": "Apa Itu Insertion Delay?", "id": "Keterlambatan Dari Sumber Clock Ke Flip-Flop." },
  { "en": "Apa Itu Metastability Hardening?", "id": "Teknik Untuk Membuat Sinkronisasi Lebih Andal." },
  { "en": "Apa Itu Mean Time Between Failures (MTBF)?", "id": "Waktu Rata-rata Antara Kegagalan." },
  { "en": "Bagaimana MTBF Terkait Metastabilitas?", "id": "Menunjukkan Tingkat Kegagalan Akibat Metastabilitas." },
  { "en": "Apa Itu Desain Multi-Clock?", "id": "Desain Dengan Lebih Dari Satu Domain Clock." },
  { "en": "Apa Itu Sinyal Asinkron?", "id": "Sinyal Yang Tidak Terkait Dengan Clock." },
  { "en": "Apa Itu Jitter Siklus-ke-Siklus?", "id": "Perubahan Periode Clock." },
  { "en": "Apa Itu Jitter Periode?", "id": "Deviasi Maksimum Periode Clock." },
  { "en": "Apa Itu Phase Noise?", "id": "Representasi Jitter Dalam Domain Frekuensi." },
  { "en": "Apa Itu Clock Enable?", "id": "Sinyal Untuk Mengontrol Kapan Register." },
  { "en": "Apa Itu Gaya Pengkodean RTL?", "id": "Konvensi Untuk Menulis Kode RTL." },
  { "en": "Apa Itu Inferensi?", "id": "Proses Alat Sintesis Mengenali Struktur." },
  { "en": "Apa Itu Inferensi Latch?", "id": "Alat Sintesis Membuat Latch." },
  { "en": "Apa Itu Inferensi RAM?", "id": "Alat Sintesis Membuat Blok RAM." },
  { "en": "Apa Itu Inferensi Pengganda?", "id": "Alat Sintesis Menggunakan Blok Pengganda." },
  { "en": "Apa Itu Teknologi Sel?", "id": "Kumpulan Gerbang Logika Dasar." },
  { "en": "Apa Itu Karakterisasi Library?", "id": "Proses Mengukur Waktu Sel." },
  { "en": "Apa Itu Model Waktu Non-Linier?", "id": "Model Keterlambatan Yang Akurat." },
  { "en": "Apa Itu Analisis Jalur Palsu?", "id": "Mengidentifikasi Jalur Yang Logikanya Tidak Mungkin." },
  { "en": "Apa Itu Analisis Jalur Multi-Siklus?", "id": "Mengidentifikasi Jalur Yang Membutuhkan Banyak." },
  { "en": "Apa Itu OCV (On-Chip Variation)?", "id": "Variasi Kinerja Di Dalam Chip." },
  { "en": "Apa Itu Library Derating?", "id": "Menyesuaikan Waktu Library Untuk Kondisi PVT." },
  { "en": "Apa Itu Analisis Waktu Statistik?", "id": "Analisis Waktu Yang Mempertimbangkan Variasi." },
  { "en": "Apa Itu Buffer Clock?", "id": "Buffer Khusus Untuk Sinyal Clock." },
  { "en": "Apa Itu Clock Spine?", "id": "Struktur Utama Jaringan Distribusi Clock." },
  { "en": "Apa Itu Clock Gating Terintegrasi?", "id": "Sel Khusus Untuk Clock Gating." },
  { "en": "Apa Itu IR Drop Statis?", "id": "Penurunan Tegangan Akibat Arus Rata-rata." },
  { "en": "Apa Itu IR Drop Dinamis?", "id": "Penurunan Tegangan Akibat Switching." },
  { "en": "Apa Itu Power Grid Analysis?", "id": "Menganalisis Jaringan Distribusi Daya." },
  { "en": "Apa Itu Decap (Decoupling Capacitor)?", "id": "Kapasitor Untuk Menstabilkan Suplai Daya." },
  { "en": "Apa Itu Decap On-Chip?", "id": "Kapasitor Yang Dibuat Di Atas Die." },
  { "en": "Apa Itu Decap Paket?", "id": "Kapasitor Di Dalam Paket IC." },
  { "en": "Apa Itu Decap Papan?", "id": "Kapasitor Di Papan Sirkuit." },
  { "en": "Apa Itu Efek Resonansi PDN?", "id": "Osilasi Pada Jaringan Daya." },
  { "en": "Apa Itu Impedansi Jaringan Distribusi Daya (PDN)?", "id": "Impedansi Yang Dilihat Oleh Chip." },
  { "en": "Apa Itu Target Impedansi?", "id": "Impedansi PDN Maksimum Yang Diizinkan." },
  { "en": "Apa Itu ESL (Equivalent Series Inductance)?", "id": "Induktansi Parasitik Kapasitor." },
  { "en": "Apa Itu ESR (Equivalent Series Resistance)?", "id": "Resistansi Parasitik Kapasitor." },
  { "en": "Apa Itu Frekuensi Resonansi Diri Kapasitor?", "id": "Frekuensi Dimana Kapasitor Beresonansi." },
  { "en": "Apa Itu Model Behavioral?", "id": "Sama Dengan Model Perilaku." },
  { "en": "Apa Itu Mixed-Signal Simulation?", "id": "Mensimulasikan Sirkuit Analog Dan Digital." },
  { "en": "Apa Itu Antarmuka Digital-Analog?", "id": "Menghubungkan Domain Digital Dan Analog." },
  { "en": "Apa Itu VHDL-AMS?", "id": "Ekstensi VHDL Untuk Pemodelan Analog." },
  { "en": "Apa Itu Verilog-A?", "id": "Bahasa Pemodelan Perilaku Analog." },
  { "en": "Apa Itu Verilog-AMS?", "id": "Menggabungkan Verilog-A Dan Verilog." },
  { "en": "Apa Itu Real Number Modeling?", "id": "Pemodelan Menggunakan Bilangan Real." },
  { "en": "Apa Itu Wreal?", "id": "Tipe Data Real Dalam Verilog-AMS." },
  { "en": "Apa Itu Properti Konservasi?", "id": "Hukum Kirchhoff Berlaku." },
  { "en": "Apa Itu Sifat Alami?", "id": "Sifat Sinyal Seperti Tegangan." },
  { "en": "Apa Itu Disiplin?", "id": "Menentukan Sifat Untuk Domain." },
  { "en": "Apa Itu Connect Module?", "id": "Menghubungkan Domain Berbeda." },
  { "en": "Apa Itu `configuration` Dalam VHDL?", "id": "Mengikat Entitas Ke Arsitektur Tertentu." },
  { "en": "Apa Itu Binding?", "id": "Proses Menghubungkan Komponen." },
  { "en": "Apa Itu Pernyataan `postponed`?", "id": "Menunda Eksekusi Hingga Akhir Siklus." },
  { "en": "Apa Itu Tipe Terproteksi (Protected Type)?", "id": "Menyediakan Akses Aman Ke Data Bersama." },
  { "en": "Apa Itu Metode Dalam Tipe Terproteksi?", "id": "Prosedur Atau Fungsi." },
  { "en": "Apa Itu `wand` (Wired AND)?", "id": "Tipe Net Verilog Untuk Logika AND." },
  { "en": "Apa Itu `wor` (Wired OR)?", "id": "Tipe Net Verilog Untuk Logika OR." },
  { "en": "Apa Itu Tipe `trireg`?", "id": "Net Yang Dapat Menyimpan Muatan." },
  { "en": "Apa Itu `scalared` Dan `vectored`?", "id": "Deklarasi Untuk Skalar Dan Vektor." },
  { "en": "Apa Itu `specify` Block?", "id": "Untuk Pemodelan Waktu Jalur." },
  { "en": "Apa Itu `specparam`?", "id": "Parameter Di Dalam Blok Specify." },
  { "en": "Apa Itu `PLI` (Programming Language Interface)?", "id": "Antarmuka Verilog Lama Ke Bahasa C." },
  { "en": "Apa Itu `VPI` (Verilog Procedural Interface)?", "id": "Antarmuka Prosedural Yang Lebih Baru." },
  { "en": "Apa Itu `random`?", "id": "Fungsi Sistem SystemVerilog Untuk Acak." },
  { "en": "Apa Itu `solve...before` Constraint?", "id": "Menentukan Urutan Penyelesaian Variabel." },
  { "en": "Apa Itu `soft` Constraint?", "id": "Kendala Dengan Prioritas Rendah." },
  { "en": "Apa Itu `randcase`?", "id": "Pernyataan Case Dengan Pilihan Acak." },
  { "en": "Apa Itu `randsequence`?", "id": "Membuat Urutan Produksi Acak." },
  { "en": "Apa Itu UVM (Universal Verification Methodology) Phase?", "id": "Tahapan Eksekusi Dalam UVM." },
  { "en": "Apa Itu Fasa `build`?", "id": "Membuat Komponen Testbench." },
  { "en": "Apa Itu Fasa `connect`?", "id": "Menghubungkan Port Komponen." },
  { "en": "Apa Itu Fasa `run`?", "id": "Fasa Utama Dimana Stimulus Dijalankan." },
  { "en": "Apa Itu `objection`?", "id": "Mekanisme Untuk Menjaga Fasa Tetap Berjalan." },
  { "en": "Apa Itu UVM Factory Override?", "id": "Mengganti Tipe Komponen Saat Dibuat." },
  { "en": "Apa Itu UVM Configuration Database?", "id": "Mekanisme Untuk Mengkonfigurasi Komponen." },
  { "en": "Apa Itu Sequence Item?", "id": "Representasi Transaksi." },
  { "en": "Apa Itu Sequence Library?", "id": "Kumpulan Urutan (Sequence)." },
  { "en": "Apa Itu Virtual Sequencer?", "id": "Mengkoordinasikan Beberapa Sequencer." },
  { "en": "Apa Itu Analisis Jalur Salah?", "id": "Mengidentifikasi Jalur Yang Tidak Mungkin." },
  { "en": "Bagaimana Cara Menspesifikasikan Jalur Salah?", "id": "Menggunakan Perintah `set_false_path`." },
  { "en": "Apa Itu Analisis Jalur Multi-Siklus?", "id": "Jalur Yang Diberi Waktu Lebih." },
  { "en": "Bagaimana Cara Menspesifikasikan Jalur Multi-Siklus?", "id": "Menggunakan Perintah `set_multicycle_path`." },
  { "en": "Apa Itu Latency?", "id": "Waktu Tunda Melalui Sirkuit." },
  { "en": "Apa Itu Throughput?", "id": "Tingkat Data Yang Diproses." },
  { "en": "Apa Itu Sharing Sumber Daya?", "id": "Menggunakan Satu Unit Fungsional." },
  { "en": "Apa Itu Operator Balancing?", "id": "Menyeimbangkan Keterlambatan Dalam Ekspresi." },
  { "en": "Apa Itu Pragmas Sintesis?", "id": "Komentar Khusus Untuk Memandu Sintesis." },
  { "en": "Contoh Pragmas Sintesis Adalah Apa?", "id": "`synthesis translate_off/on`." },
  { "en": "Apa Itu Gaya Pengkodean Sinkron?", "id": "Semua Pembaruan Register Terjadi Di Tepi." },
  { "en": "Apa Itu Gaya Pengkodean Asinkron?", "id": "Pembaruan Terjadi Kapan Saja." },
  { "en": "Apa Itu Handshake Dua Arah?", "id": "Menggunakan Sinyal Request Dan Acknowledge." },
  { "en": "Apa Itu Handshake Empat Arah?", "id": "Protokol Handshake Yang Lebih Kuat." },
  { "en": "Apa Itu Arbitrase?", "id": "Memutuskan Siapa Yang Mendapat Akses Bus." },
  { "en": "Apa Itu Arbiter Round-Robin?", "id": "Memberikan Akses Secara Bergiliran." },
  { "en": "Apa Itu Arbiter Prioritas Tetap?", "id": "Master Tertentu Selalu Mendapat Prioritas." },
  { "en": "Apa Itu Synchronizer?", "id": "Sirkuit Untuk Mentransfer Data Antar Clock." },
  { "en": "Apa Itu Sinkronisasi Dua Flip-Flop?", "id": "Desain Sinkronisasi Paling Umum." },
  { "en": "Apa Itu Sinkronisasi MUX?", "id": "Menggunakan Multiplexer Untuk Transfer Data." },
  { "en": "Apa Itu FIFO (First-In, First-Out) Asinkron?", "id": "Menangani Transfer Data Antar Clock." },
  { "en": "Apa Itu Bendera Penuh (Full Flag)?", "id": "Menunjukkan FIFO Penuh." },
  { "en": "Apa Itu Bendera Kosong (Empty Flag)?", "id": "Menunjukkan FIFO Kosong." },
  { "en": "Apa Itu Pointer Tulis?", "id": "Menunjuk Lokasi Tulis Berikutnya." },
  { "en": "Apa Itu Pointer Baca?", "id": "Menunjuk Lokasi Baca Berikutnya." },
  { "en": "Mengapa Pointer Gray Code Digunakan?", "id": "Untuk Mencegah Kesalahan Saat Membandingkan." },
  { "en": "Apa Itu Konversi Biner-ke-Gray?", "id": "XOR Biner Dengan Versi Gesernya." },
  { "en": "Apa Itu Konversi Gray-ke-Biner?", "id": "Proses Iteratif Menggunakan XOR." },
  { "en": "Apa Itu Desain Tahan Radiasi?", "id": "Membuat Sirkuit Tahan Efek Radiasi." },
  { "en": "Apa Itu Redundansi?", "id": "Menggunakan Komponen Ekstra Untuk Keandalan." },
  { "en": "Apa Itu scrubbing Memori?", "id": "Membaca Dan Menulis Ulang Memori." },
  { "en": "Apa Itu Watchdog Timer?", "id": "Mereset Sistem Jika Macet." },
  { "en": "Apa Itu `initial` Block?", "id": "Blok Kode Yang Dieksekusi Sekali." },
  { "en": "Apa Itu `final` Block?", "id": "Dieksekusi Tepat Sebelum Simulasi Berakhir." },
  { "en": "Apa Itu `randc`?", "id": "Variabel Acak Yang Mengunjungi Semua Nilai." },
  { "en": "Apa Itu Covergroup `bin`?", "id": "Mendefinisikan Kumpulan Nilai Untuk Dicakup." },
  { "en": "Apa Itu `illegal_bins`?", "id": "Menyebabkan Kesalahan Jika Nilai Ini Muncul." },
  { "en": "Apa Itu `ignore_bins`?", "id": "Mengecualikan Nilai Dari Cakupan." },
  { "en": "Apa Itu Cross?", "id": "Mendefinisikan Cakupan Lintas Antar Variabel." },
  { "en": "Apa Itu Immediate Assertion?", "id": "Penegasan Yang Diperiksa Seketika." },
  { "en": "Apa Itu Concurrent Assertion?", "id": "Penegasan Yang Diperiksa Terkait Clock." },
  { "en": "Apa Itu Properti?", "id": "Spesifikasi Perilaku Temporal." },
  { "en": "Apa Itu `disable iff`?", "id": "Menonaktifkan Properti Secara Kondisional." },
  { "en": "Apa Itu `checker`?", "id": "Blok Verifikasi Yang Dapat Diinstansiasi." },
  { "en": "Apa Itu Bahasa PSL (Property Specification Language)?", "id": "Bahasa Penegasan Standar." },
  { "en": "Apa Itu Verilog-2001?", "id": "Versi Penting Dari Standar Verilog." },
  { "en": "Apa Itu `generate`?", "id": "Fitur Verilog-2001 Untuk Elaborasi." },
  { "en": "Apa Itu `signed` Keyword?", "id": "Fitur Verilog-2001 Untuk Aritmetika." },
  { "en": "Apa Itu `always @*`?", "id": "Sintaks Untuk Blok Kombinasional." },
  { "en": "Apa Itu VHDL-93?", "id": "Versi Penting Dari Standar VHDL." },
  { "en": "Apa Itu `xnor` Operator?", "id": "Operator Logika Yang Diperkenalkan." },
  { "en": "Apa Itu `report` Statement?", "id": "Pernyataan Untuk Mencetak Pesan." },
  { "en": "Apa Itu Sintesis Logika?", "id": "Proses Mengubah RTL Menjadi Gerbang." },
  { "en": "Apa Itu Optimisasi?", "id": "Meningkatkan Area, Kecepatan, Atau Daya." },
  { "en": "Apa Itu Technology Mapping?", "id": "Memetakan Gerbang Ke Sel Library." },
  { "en": "Apa Itu Verifikasi Fungsional?", "id": "Memastikan Desain Melakukan Fungsi Benar." },
  { "en": "Apa Itu Formal Verification?", "id": "Menggunakan Metode Matematis." },
  { "en": "Apa Itu Prototyping?", "id": "Membuat Model Awal." },
  { "en": "Apa Itu Emulation?", "id": "Meniru Perilaku Satu Sistem." },
  { "en": "Apa Itu HDL Simulator?", "id": "Alat Perangkat Lunak Untuk Menjalankan HDL." },
  { "en": "Apa Itu Abstraksi?", "id": "Menyembunyikan Detail Kompleksitas." },
  { "en": "Apa Itu Level Transistor?", "id": "Level Abstraksi Terendah." },
  { "en": "Apa Itu Level Gerbang?", "id": "Abstraksi Berbasis Gerbang Logika." },
  { "en": "Apa Itu Level RTL?", "id": "Abstraksi Berbasis Transfer Register." },
  { "en": "Apa Itu Level Perilaku?", "id": "Abstraksi Fungsional Tingkat Tinggi." },
  { "en": "Apa Itu Level Sistem?", "id": "Abstraksi Tertinggi Dari Sistem." },
  { "en": "Apa Itu Desain Hierarkis?", "id": "Membagi Desain Menjadi Sub-modul." },
  { "en": "Apa Itu Modul?", "id": "Blok Bangunan Dalam Desain." },
  { "en": "Apa Itu Instansiasi?", "id": "Membuat Salinan Modul." },
  { "en": "Apa Itu Port?", "id": "Antarmuka Input/Output Dari Modul." },
  { "en": "Apa Itu Top-Level Module?", "id": "Modul Terluar Dalam Hirarki Desain." },
  { "en": "Apa Itu `timescale` Compiler Directive?", "id": "Menentukan Unit Waktu Simulasi." },
  { "en": "Apa Itu Bit Select?", "id": "Memilih Satu Bit Dari Vektor." },
  { "en": "Apa Itu Part Select?", "id": "Memilih Bagian Dari Vektor." },
  { "en": "Apa Itu `case` Statement?", "id": "Pernyataan Pilihan Multi-arah." },
  { "en": "Apa Itu `if-else` Statement?", "id": "Pernyataan Kondisional." },
  { "en": "Apa Itu `for` Loop?", "id": "Pernyataan Perulangan." },
  { "en": "Apa Itu `while` Loop?", "id": "Loop Yang Berlanjut Selama Kondisi Benar." },
  { "en": "Apa Itu `forever` Loop?", "id": "Loop Tak Terhingga." },
  { "en": "Apa Itu Procedural Block?", "id": "Blok Kode Sekuensial." },
  { "en": "Contoh Procedural Block Adalah Apa?", "id": "`initial` Dan `always`." },
  { "en": "Apa Itu Continuous Assignment?", "id": "Menugaskan Nilai Ke Net." },
  { "en": "Apa Kata Kunci Untuk Continuous Assignment?", "id": "`assign`." },
  { "en": "Apa Itu Procedural Assignment?", "id": "Penugasan Di Dalam Procedural Block." },
  { "en": "Apa Itu Blocking Assignment?", "id": "Penugasan Prosedural Yang Mengeblok." },
  { "en": "Apa Itu Non-blocking Assignment?", "id": "Penugasan Prosedural Yang Tidak Mengeblok." },
  { "en": "Kapan Menggunakan Blocking Assignment?", "id": "Untuk Logika Kombinasional." },
  { "en": "Kapan Menggunakan Non-blocking Assignment?", "id": "Untuk Logika Sekuensial." },
  { "en": "Apa Itu Data Type?", "id": "Menentukan Jenis Nilai Yang Dapat Ditampung." },
  { "en": "Apa Itu `integer`?", "id": "Tipe Data Bilangan Bulat Bertanda." },
  { "en": "Apa Itu `real`?", "id": "Tipe Data Bilangan Floating-Point." },
  { "en": "Apa Itu `time`?", "id": "Tipe Data Untuk Waktu Simulasi." },
  { "en": "Apa Itu Parameter?", "id": "Konstanta Waktu-Elaborasi." },
  { "en": "Apa Itu Local Parameter?", "id": "Parameter Lokal Di Dalam Modul." },
  { "en": "Apa Itu `defparam` Statement?", "id": "Mengganti Nilai Parameter Secara Hirarkis." },
  { "en": "Apa Itu `generate` Block?", "id": "Membuat Kode Secara Kondisional Atau Berulang." },
  { "en": "Apa Itu `genvar`?", "id": "Variabel Perulangan Untuk `generate`." },
  { "en": "Apa Itu Konkurensi?", "id": "Beberapa Proses Berjalan Secara Bersamaan." },
  { "en": "Bagaimana HDL Menangani Konkurensi?", "id": "Semua Blok `always` Berjalan Paralel." },
  { "en": "Apa Itu VCD (Value Change Dump) File?", "id": "File Teks Yang Merekam Aktivitas Sinyal." },
  { "en": "Untuk Apa File VCD Digunakan?", "id": "Untuk Debugging Dan Analisis Bentuk Gelombang." },
  { "en": "Apa Itu `$dumpvars`?", "id": "Tugas Sistem Untuk Memulai Dumping." },
  { "en": "Apa Itu `$dumpfile`?", "id": "Tugas Sistem Untuk Menspesifikasikan File." },
  { "en": "Apa Itu `synthesis`?", "id": "Menerjemahkan HDL Ke Netlist Gerbang." },
  { "en": "Apa Itu `synthesis pragma`?", "id": "Komentar Khusus Untuk Mengontrol Sintesis." },
  { "en": "Apa Itu `synthesis translate_off/on`?", "id": "Mengabaikan Bagian Kode Untuk Sintesis." },
  { "en": "Apa Itu `full_case` Pragma?", "id": "Menunjukkan Semua Kasus Telah Ditentukan." },
  { "en": "Apa Itu `parallel_case` Pragma?", "id": "Menunjukkan Kasus Tidak Saling Eksklusif." },
  { "en": "Apa Itu Inferensi?", "id": "Proses Alat Sintesis Mengenali Struktur." },
  { "en": "Apa Itu Clock Domain Crossing (CDC)?", "id": "Transfer Sinyal Antara Domain Clock." },
  { "en": "Apa Itu Two-Flip-Flop Synchronizer?", "id": "Sirkuit Umum Untuk Sinkronisasi CDC." },
  { "en": "Apa Itu Glitch?", "id": "Pulsa Sesaat Yang Tidak Diinginkan." },
  { "en": "Apa Itu Hazard?", "id": "Penyebab Potensial Glitch." },
  { "en": "Apa Itu Static-0 Hazard?", "id": "Output Mungkin Glitch Ke 1." },
  { "en": "Apa Itu Static-1 Hazard?", "id": "Output Mungkin Glitch Ke 0." },
  { "en": "Apa Itu Dynamic Hazard?", "id": "Menyebabkan Output Berubah Beberapa Kali." },
  { "en": "Apa Itu Adder?", "id": "Sirkuit Untuk Penjumlahan." },
  { "en": "Apa Itu Subtractor?", "id": "Sirkuit Untuk Pengurangan." },
  { "en": "Apa Itu Arithmetic Overflow?", "id": "Hasil Melebihi Rentang Representasi." },
  { "en": "Apa Itu Two's Complement?", "id": "Metode Untuk Representasi Bilangan Bertanda." },
  { "en": "Apa Itu Sign Extension?", "id": "Memperluas Bilangan Bertanda Ke Lebih Banyak." },
  { "en": "Apa Itu Zero Padding?", "id": "Menambahkan Nol Ke Bit Paling Signifikan." },
  { "en": "Apa Itu Truncation?", "id": "Membuang Bit Paling Tidak Signifikan." },
  { "en": "Apa Itu Rounding?", "id": "Menyesuaikan Nilai Ke Angka Terdekat." },
  { "en": "Apa Itu Saturation?", "id": "Membatasi Nilai Ke Rentang Maksimum." },
  { "en": "Apa Itu Assertion?", "id": "Memeriksa Apakah Properti Benar." },
  { "en": "Apa Itu `assert` Statement?", "id": "Pernyataan Penegasan." },
  { "en": "Apa Itu Severity Level?", "id": "Menunjukkan Keseriusan Kegagalan Penegasan." },
  { "en": "Apa Itu `report` Statement?", "id": "Mencetak Pesan Diagnostik." },
  { "en": "Apa Itu `configuration`?", "id": "Mengikat Arsitektur Ke Instansi Entitas." },
  { "en": "Apa Itu `binding`?", "id": "Mengaitkan Komponen." },
  { "en": "Apa Itu `generic map`?", "id": "Menentukan Nilai Generic Saat Instansiasi." },
  { "en": "Apa Itu `parameter map`?", "id": "Menentukan Nilai Parameter." },
  { "en": "Apa Itu Behavioral Model?", "id": "Model Tingkat Tinggi Dari Fungsionalitas." },
  { "en": "Apa Itu Structural Model?", "id": "Model Berbasis Interkoneksi Komponen." },
  { "en": "Apa Itu Dataflow Model?", "id": "Model Berbasis Aliran Data." },
  { "en": "Apa Itu Library Kerja (Work)?", "id": "Library Default Tempat Desain Dikompilasi." },
  { "en": "Apa Itu `library` Clause?", "id": "Mendeklarasikan Library." },
  { "en": "Apa Itu `use` Clause?", "id": "Membuat Isi Paket Terlihat." },
  { "en": "Apa Itu Package?", "id": "Mengelompokkan Deklarasi Yang Terkait." },
  { "en": "Apa Itu Package Body?", "id": "Implementasi Subprogram Dalam Paket." },
  { "en": "Apa Itu Tipe Data Abstrak?", "id": "Tipe Yang Menyembunyikan Representasi Internalnya." },
  { "en": "Apa Itu Overloading?", "id": "Beberapa Subprogram Dengan Nama Sama." },
  { "en": "Apa Itu Operator Overloading?", "id": "Mendefinisikan Ulang Perilaku Operator." },
  { "en": "Apa Itu Tipe `file`?", "id": "Tipe Untuk Operasi File." },
  { "en": "Apa Itu `textio` Package?", "id": "Menyediakan Utilitas I/O Teks." },
  { "en": "Apa Itu `std_logic_textio` Package?", "id": "Menyediakan I/O Untuk Tipe `std_logic`." },
  { "en": "Apa Itu Alias?", "id": "Nama Alternatif Untuk Objek." },
  { "en": "Apa Itu `shared variable`?", "id": "Variabel Yang Dibagi Antar Proses." },
  { "en": "Apa Itu `protected type`?", "id": "Menyediakan Akses Aman Ke Data." },
  { "en": "Apa Itu `impure function`?", "id": "Fungsi Yang Dapat Memiliki Efek Samping." },
  { "en": "Apa Itu `pure function`?", "id": "Outputnya Hanya Bergantung Pada Input." },
  { "en": "Apa Itu Atribut?", "id": "Informasi Tentang Objek HDL." },
  { "en": "Apa Itu `'event`?", "id": "Atribut Sinyal Yang Benar." },
  { "en": "Apa Itu `'last_value`?", "id": "Atribut Sinyal Yang Mengembalikan Nilai." },
  { "en": "Apa Itu `'stable`?", "id": "Atribut Sinyal Untuk Memeriksa Stabilitas." },
  { "en": "Apa Itu `'delayed`?", "id": "Atribut Sinyal Dengan Penundaan." },
  { "en": "Apa Itu `'transaction`?", "id": "Atribut Sinyal Yang Membuat Sinyal." },
  { "en": "Apa Itu Signal Driver?", "id": "Sumber Nilai Untuk Sinyal." },
  { "en": "Apa Itu Resolution Function?", "id": "Menentukan Nilai Sinyal Dengan Banyak Driver." },
  { "en": "Apa Itu `std_logic`?", "id": "Tipe Logika Sembilan Nilai." },
  { "en": "Apa Itu `bit_vector`?", "id": "Array Dari Tipe `bit`." },
  { "en": "Apa Itu Konversi Tipe?", "id": "Mengubah Dari Satu Tipe Ke Tipe Lain." },
  { "en": "Apa Itu Sintesis Tingkat Tinggi (HLS)?", "id": "Membuat Perangkat Keras Dari C/C++." },
  { "en": "Apa Itu Kekayaan Intelektual (IP) Core?", "id": "Blok Desain Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu SoC (System-on-Chip) Design?", "id": "Mengintegrasikan Seluruh Sistem Dalam Satu Chip." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
