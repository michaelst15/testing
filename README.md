#!/bin/bash

# === Metadata ===
judul="5.5.4 Ensure default user shell timeout is configured"
deskripsi="Menetapkan timeout shell (TMOUT) maksimal 900 detik untuk sesi shell interaktif sistem-wide."
nilai_cis="Level 1 - Server & Workstation"
output_file="remediation_result.txt"
timestamp=$(date '+%F_%T' | tr ' :' '__')
base_backup_root="./backup"
mkdir -p "$base_backup_root"
backup_prefix="$base_backup_root/backup_5.5.4_tmout_$timestamp"

status_akhir=""
remediation_action=""
perubahan_dilakukan=false
tmout_file="" # Tidak lagi menggunakan file tunggal khusus
modified_files=""

# === Backup file terkait ===
[[ -f /etc/profile ]] && cp -p /etc/profile "$backup_prefix.profile"
[[ -f /etc/bashrc ]] && cp -p /etc/bashrc "$backup_prefix.bashrc"
[[ -d /etc/profile.d ]] && tar -czf "$backup_prefix.profile.d.tar.gz" -C /etc profile.d

# === Audit & Remediasi ===
targets=("/etc/profile" "/etc/bashrc")

for target_file in "${targets[@]}"; do
    if [[ -f "$target_file" ]]; then
        # Cek apakah konfigurasi sudah sesuai dengan format yang diminta
        if grep -q 'if \[ -z "\$TMOUT" \]; then' "$target_file" && \
           grep -q 'TMOUT=900' "$target_file" && \
           grep -q 'readonly TMOUT' "$target_file" && \
           grep -q 'export TMOUT' "$target_file"; then
            remediation_action+="Konfigurasi TMOUT sudah sesuai di $target_file.\n"
        else
            remediation_action+="Menambahkan konfigurasi TMOUT ke $target_file.\n"
            
            # Tambahkan konfigurasi di akhir file
            cat <<EOF >> "$target_file"

if [ -z "\$TMOUT" ]; then
  TMOUT=900
  readonly TMOUT
  export TMOUT
fi
EOF
            modified_files+="$target_file "
            perubahan_dilakukan=true
        fi
    else
        remediation_action+="File $target_file tidak ditemukan.\n"
    fi
done

if [[ "$perubahan_dilakukan" == true ]]; then
    status_akhir="Sudah Diperbaiki"
else
    status_akhir="Sudah Sesuai"
fi

# === Tulis hasil audit ke file ===
{
  echo "================================================================================"
  echo "$judul"
  echo "🕒 Waktu eksekusi: $(date)"
  echo ""
  echo "📄 Deskripsi:"
  echo "$deskripsi"
  echo ""
  echo "🎯 Nilai CIS:"
  echo "$nilai_cis"
  echo ""
  echo "📌 Hasil Audit:"
  echo -e "$remediation_action"
  echo ""
  echo "📂 File yang Diubah:"
  [[ "$perubahan_dilakukan" = true ]] && echo "$modified_files"
  echo "📁 Backup konfigurasi awal disimpan di prefix: $backup_prefix.*"
  echo ""
  echo "🔎 Status Akhir:"
  echo "$status_akhir"
  echo "================================================================================"
  echo ""
} >> "$output_file"

echo "✅ Audit selesai. Hasil disimpan di: $output_file"
echo "📦 Backup disimpan di prefix: $backup_prefix.*"
