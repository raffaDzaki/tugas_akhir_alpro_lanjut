# tugas alpro lanjut Raffa-Deva
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

struct Mobil
{
    string kode;
    string merk;
    string tipe;
    int tahun;
    long long harga;
    bool tersedia;
};

struct Penjualan
{
    string kodeMobil;
    string namaPembeli;
    long long hargaJual;
};

Mobil showroom[100];
Penjualan jual[100];

int jumlahMobil = 0;
int jumlahJual = 0;

void tambahMobil()
{
    int n;

    cout << "\nJumlah mobil yang ingin ditambah : ";
    cin >> n;

    for(int i = 0; i < n; i++)
    {
        cout << "\nMobil ke-" << i + 1 << endl;

        cout << "Kode Mobil : ";
        cin >> showroom[jumlahMobil].kode;

        cout << "Merk Mobil : ";
        cin >> showroom[jumlahMobil].merk;

        cout << "Tipe Mobil : ";
        cin >> showroom[jumlahMobil].tipe;

        cout << "Tahun Mobil : ";
        cin >> showroom[jumlahMobil].tahun;

        cout << "Harga Mobil : ";
        cin >> showroom[jumlahMobil].harga;

        showroom[jumlahMobil].tersedia = true;

        jumlahMobil++;
    }

    cout << "\nData berhasil ditambahkan!\n";
}

void tampilMobil()
{
    if(jumlahMobil == 0)
    {
        cout << "\nData kosong!\n";
        return;
    }

    cout << "\n================ DATA SHOWROOM ================\n";

    for(int i = 0; i < jumlahMobil; i++)
    {
        cout << "\nMobil ke-" << i + 1 << endl;
        cout << "Kode   : " << showroom[i].kode << endl;
        cout << "Merk   : " << showroom[i].merk << endl;
        cout << "Tipe   : " << showroom[i].tipe << endl;
        cout << "Tahun  : " << showroom[i].tahun << endl;
        cout << "Harga  : Rp " << showroom[i].harga << endl;
        cout << "Status : ";

        if(showroom[i].tersedia)
            cout << "Tersedia";
        else
            cout << "Terjual";

        cout << endl;
    }
}

void cariKode()
{
    string kode;
    bool ketemu = false;

    cout << "\nMasukkan kode mobil : ";
    cin >> kode;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].kode == kode)
        {
            cout << "\nDATA DITEMUKAN\n";
            cout << "Merk  : " << showroom[i].merk << endl;
            cout << "Tipe  : " << showroom[i].tipe << endl;
            cout << "Tahun : " << showroom[i].tahun << endl;
            cout << "Harga : Rp " << showroom[i].harga << endl;

            ketemu = true;
        }
    }

    if(!ketemu)
        cout << "Data tidak ditemukan!\n";
}

void cariMerk()
{
    string merk;
    bool ketemu = false;

    cout << "\nMasukkan merk : ";
    cin >> merk;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].merk == merk)
        {
            cout << "\nKode : " << showroom[i].kode;
            cout << "\nTipe : " << showroom[i].tipe;
            cout << "\nHarga: Rp " << showroom[i].harga;
            cout << "\n----------------------";

            ketemu = true;
        }
    }

    if(!ketemu)
        cout << "\nMerk tidak ditemukan!\n";
}

void sortHarga()
{
    Mobil temp;

    for(int i = 0; i < jumlahMobil - 1; i++)
    {
        for(int j = 0; j < jumlahMobil - i - 1; j++)
        {
            if(showroom[j].harga > showroom[j+1].harga)
            {
                temp = showroom[j];
                showroom[j] = showroom[j+1];
                showroom[j+1] = temp;
            }
        }
    }

    cout << "\nData berhasil diurutkan berdasarkan harga.\n";
}

void sortTahun()
{
    Mobil temp;

    for(int i = 0; i < jumlahMobil - 1; i++)
    {
        for(int j = 0; j < jumlahMobil - i - 1; j++)
        {
            if(showroom[j].tahun < showroom[j+1].tahun)
            {
                temp = showroom[j];
                showroom[j] = showroom[j+1];
                showroom[j+1] = temp;
            }
        }
    }

    cout << "\nData berhasil diurutkan berdasarkan tahun terbaru.\n";
}

void editMobil()
{
    string kode;

    cout << "\nMasukkan kode mobil : ";
    cin >> kode;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].kode == kode)
        {
            cout << "\nData Baru\n";

            cout << "Merk : ";
            cin >> showroom[i].merk;

            cout << "Tipe : ";
            cin >> showroom[i].tipe;

            cout << "Tahun : ";
            cin >> showroom[i].tahun;

            cout << "Harga : ";
            cin >> showroom[i].harga;

            cout << "\nData berhasil diubah!\n";
            return;
        }
    }

    cout << "\nData tidak ditemukan!\n";
}

void hapusMobil()
{
    string kode;

    cout << "\nMasukkan kode mobil : ";
    cin >> kode;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].kode == kode)
        {
            for(int j = i; j < jumlahMobil - 1; j++)
            {
                showroom[j] = showroom[j + 1];
            }

            jumlahMobil--;

            cout << "\nData berhasil dihapus!\n";
            return;
        }
    }

    cout << "\nData tidak ditemukan!\n";
}

void jualMobil()
{
    string kode;
    string pembeli;

    cout << "\nKode mobil yang dijual : ";
    cin >> kode;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].kode == kode)
        {
            if(!showroom[i].tersedia)
            {
                cout << "\nMobil sudah terjual!\n";
                return;
            }

            cout << "Nama pembeli : ";
            cin >> pembeli;

            showroom[i].tersedia = false;

            jual[jumlahJual].kodeMobil = kode;
            jual[jumlahJual].namaPembeli = pembeli;
            jual[jumlahJual].hargaJual = showroom[i].harga;

            jumlahJual++;

            cout << "\nTransaksi berhasil!\n";
            return;
        }
    }

    cout << "\nMobil tidak ditemukan!\n";
}

void laporanPenjualan()
{
    long long total = 0;

    cout << "\n=========== LAPORAN PENJUALAN ===========\n";

    for(int i = 0; i < jumlahJual; i++)
    {
        cout << "\nKode Mobil : " << jual[i].kodeMobil;
        cout << "\nPembeli    : " << jual[i].namaPembeli;
        cout << "\nHarga      : Rp " << jual[i].hargaJual;
        cout << "\n--------------------------------";
        
        total += jual[i].hargaJual;
    }

    cout << "\n\nTotal Omzet : Rp " << total << endl;
}

void statistik()
{
    int tersedia = 0;
    int terjual = 0;

    for(int i = 0; i < jumlahMobil; i++)
    {
        if(showroom[i].tersedia)
            tersedia++;
        else
            terjual++;
    }

    cout << "\n=========== STATISTIK ===========\n";
    cout << "Jumlah Mobil    : " << jumlahMobil << endl;
    cout << "Mobil Tersedia  : " << tersedia << endl;
    cout << "Mobil Terjual   : " << terjual << endl;
}

void simpanMobil()
{
    ofstream file("mobil.txt");

    for(int i = 0; i < jumlahMobil; i++)
    {
        file << showroom[i].kode << " "
             << showroom[i].merk << " "
             << showroom[i].tipe << " "
             << showroom[i].tahun << " "
             << showroom[i].harga << " "
             << showroom[i].tersedia << endl;
    }

    file.close();

    cout << "\nData mobil berhasil disimpan!\n";
}

void bacaMobil()
{
    ifstream file("mobil.txt");

    jumlahMobil = 0;

    while(file >> showroom[jumlahMobil].kode
               >> showroom[jumlahMobil].merk
               >> showroom[jumlahMobil].tipe
               >> showroom[jumlahMobil].tahun
               >> showroom[jumlahMobil].harga
               >> showroom[jumlahMobil].tersedia)
    {
        jumlahMobil++;
    }

    file.close();

    cout << "\nData mobil berhasil dibaca!\n";
}

int main()
{
    int pilih;

    do
    {
        cout << "\n\n========== SHOWROOM MOBIL ==========\n";
        cout << "1. Tambah Mobil\n";
        cout << "2. Tampilkan Mobil\n";
        cout << "3. Cari Mobil Berdasarkan Kode\n";
        cout << "4. Cari Mobil Berdasarkan Merk\n";
        cout << "5. Sorting Harga\n";
        cout << "6. Sorting Tahun\n";
        cout << "7. Edit Mobil\n";
        cout << "8. Hapus Mobil\n";
        cout << "9. Jual Mobil\n";
        cout << "10. Laporan Penjualan\n";
        cout << "11. Statistik Showroom\n";
        cout << "12. Simpan Data\n";
        cout << "13. Baca Data\n";
        cout << "0. Keluar\n";

        cout << "\nPilihan : ";
        cin >> pilih;

        switch(pilih)
        {
            case 1: tambahMobil(); break;
            case 2: tampilMobil(); break;
            case 3: cariKode(); break;
            case 4: cariMerk(); break;
            case 5: sortHarga(); break;
            case 6: sortTahun(); break;
            case 7: editMobil(); break;
            case 8: hapusMobil(); break;
            case 9: jualMobil(); break;
            case 10: laporanPenjualan(); break;
            case 11: statistik(); break;
            case 12: simpanMobil(); break;
            case 13: bacaMobil(); break;
            case 0: cout << "\nProgram selesai.\n"; break;
            default: cout << "\nPilihan tidak tersedia!\n";
        }

    } while(pilih != 0);

    return 0;
}
