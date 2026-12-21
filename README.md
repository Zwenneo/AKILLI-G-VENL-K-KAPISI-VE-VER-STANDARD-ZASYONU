print("===KOD ASİSTAN SİSTEMİNE HOŞGELDİNİZ===")
kullaniciAdi=input("Kulllanıcı adını giriniz")
print(f"Merhaba {kullaniciAdi}. Giriş başarılı. Lütfen Yapmak istediğininiz işlemi seçiniz")
print("1-Siber Güvenlik ve Kimlik Doğrulama Testi")
print("2-Vücut Kitle İndeksi Hesaplayıcı")
print("3-Sistem Sürüm Bilgisi ve Çıkış")
secim=input("\n Seçiminiz (1/2/3):")
if secim=="1":
    print("\n SİBER GÜVENLİK MODU AKTİF")
    kullaniciTuru=input("Kullanıcı türünü girinizi (Yönetici/Misafir)")
    if kullaniciTuru=="Yönetici":
        print("Tam yetki sağlandı")
    elif kullaniciTuru=="Misafir":
        print("Kısıtlı yetki")
    else:
        print("Tanımsız rol")
elif secim=="2":
    print("\n VÜCUT KİTLE İNDEKSİ")
    kilo=float(input("Kilonuzu giriniz"))
    boy=float(input("Boyunuzu giriniz(ör:1.75)"))
    vki=kilo/(boy**2)
    print(f"hesaplanan vücut kitle indeksi:{vki}")
    if vki<18:
        print("Standart değerin altındasınız")
    elif vki>=18 and vki<25:
        print("Standart değerdesiniz")
    else:
        print("Standart değerin üzerindesiniz")
else:
    print(f"Sistemden çıkılıyor. Güvenli günler dileriz{kullaniciAdi}")
