# ROM dipecah (untuk batas unggah 25 MB)

File BS_nds_xz_00.part dan BS_nds_xz_01.part adalah ROM .nds yang dikompres xz lalu dipecah.
Menyatukan kembali (di terminal Claude Code):

    cat BS_nds_xz_*.part | xz -dc > "BS_Digital_Starter_JP.nds"
