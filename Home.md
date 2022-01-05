########## Welcome to the calisma wiki! ##########

# \t tab atar
# \n alt satıra geçer
# print("asdasd")
# type() #içine değer gönderiyoruz bize ne olduğunu söylüyor int mi float mı string mi
# print içine yazılan parametreler#
# print(30,35,sep="/") #herbir parametrenin arasına boşluk yerine slash at dedik
# print(30,35,sep="\n") #herbir parametreyi altalta yazdık
# print(06,04,22,sep="/") #tarih yazarken kullanılabilir
# print(*"Python") #herbir karakteri ayırarak yazar
# print(*"Python",sep"/") #hem boşluk hem de boşluğa slash atar
# formatlama kullanmak
# "{}{}{}".format(3.14,5.25,8.14) #süslü parantezlerin içinde format içine yazılan değerleri atacak
# print("{}+{}nin toplamı {}dir".format(a,b,a+b)) #birinci index birinci süslüye ikinci index ikinci süslünün içine yazılır.
# "{:.2f}{:.2f}{:.3f}".format(3.1465,3.1465,3.1465) #:.2f demek 2 decimal yaz :.3f virgülden sonra 3 decimal yaz.
# pyformat.info sitesini kullan bütün format yazım şekillerini gösteriyor.

#########liste veri tipi hakkında bilgiler#########

# liste =[3,4,5,"elma",6,7,8] #list köşeli parantez ile kullanılır 
# liste diye bir değişken tanımlayarak başlıyoruz =[] ile tanımlamayı tamamlıyoruz
# string ,float,integer gibi bir çok tipte veriyi listeye alabiliyoruz.
# len(liste) listenin uzunluğunu veriyor.
# liste[2] dersek listede bulunan 0 =1. elemanı 1=2. elemanı temsil eder liste[2] bize direkt 3. elemanın ne olduğunu söyleyecektir.
# liste[-1] bize sondaki elemanı verir 
# liste[4:] 4. elemandan itibaren parçalayıp bize yeni bir liste verir.
# liste[::2] baştan sona git ama 2 atlayarak git.
# liste[::-1] listeyi sondan başa diz ve göster.
# liste1 = birşeyler liste2= birşeyler tanımladık bunları toplayabiliriz önce 1. sonra 2.yi birbirini arka arkaya ekler bize verir.
# listeler direkt olarak değiştirilebilir.
# a= "murat"
# a[1] ="p" 1. karakteri p ile değiştir dersek python buna izin vermez 
# liste2 = [2,3,4]
# liste2[1]= 10 dersek #1. elemanı 10 ile değiştirir.
# liste =[1,2,3,4,5]
# liste[:2] = [10,11] dersek 2. elemana kadar olan değerleri 10,11 ile değiştirir.
# listelerde bir çok metod vardır mesela .append .pop gibi 
# liste.   ve taba basarsak listelerde kullanılabilir metodları gösterecektir.
# .append metodu verdiğimiz değeri listeye ekler
# liste.append("Python") dersek daha önceden liste diye tanımlanan listeye Python'u ekler.
# liste.pop() listenin son elemanını listeden atar ve ekrana basar.
# liste.pop(0)   0 yazdık çünkü index numarasını verdik yani 1. elemanı listeden atar.
# liste.sort()   listede sort metodunu çalıştırırsak küçükten büyüğe sıralama yapar.
# liste.sort(reverse = true) listeyi tersten sıralar
# stringleri yazar ve liste.sort yazarsak sözlük sıralaması yapar yani alfabetik sıralama yapar.
# listelerin içinde elemanları tutmak gibi listelerin içinde başka listeleri de barındırabiliriz.
# [[1,2],[3,4],[5,6]] dış listenin 3 elemanı var 1. listenin 2 elemanı var.
# liste[1][1] birinci 2. listenin 2. elemanı

###### demetler = tuple #########

# demet = (1,2,3,4,5,6,7)
# type(demet) dersek python bize tuple diyecek
# demetlerin sadece 2 fonksiyonu vardır liste gibi dilediğimiz şekilde değiştirme yapamayız.
# count fonksiyonu var 
# demet2.count() parantez içine ne verirsek demetin içinde kaç defa geçtiğini bize söyler.
# olmayan bir şeyi sayarsak bize sıfır değerini verecek
# demet3=("Python","Php","c","Java")
# demet3.index("Python") dersek bu verilen stringin bize kaçıncı index olduğunu söylüyor mesela 0. index yani 1. değer.
# demetler listeler gibi kompleks değildir bu yüzden daha hızlıdır. Hız istenilen yerlerde kullanılabilir.

############ sözlükler ###########

# sözlüklerin elemanları süslü parantez ile yazılır 
# anahtar verip iki noktayla tanımlarız
# sözlükler type kısmında dictionary olarak geçer 'dict'
# sözlük1 = {"bir":1,"iki":2,"üç":3} gibi tanımlanır
# sözlük1["bir"] şeklinde yazarak anahtar aratabiliriz
# sözlük1["beş"] = 5 ,sözlüğümüze beş anahtar kelimesini 5 diye tanımlayarak ekleme metodu bu şekilde.
# sözlüklerde indexlere erişmiyoruz anahtar kelimelere ulaşıyoruz bu yüzden beş diye tanımladığımız 
# değer başa eklenmiş sona eklenmiş bir önemi yok
# sözlük1["beş"]=10 , yaparsak önceden "beş":5ti artık 10 olacak
# sözlük1["beş"] += 1 , en son beş ile tanımlanan değere 1 ekleme komutu.
# sözlük içinde index içinde değerlere ulaşmak için a["ssayılar"]["iki"]["asal"] gibi iç içe ilerleyebiliriz.
# sözlük1 i ekrana bastırınca anahtar değer olarak karşımıza çıkar. sözlük1.keys() karşımıza anahtarları verir.
# sözlük1.values() bize sadece değerleri verir 
# sözlük1.items() bize hem keysleri hem values değerlerini verir.
# for k,v sözlük1.items():

#   print(k,v)  bize altalta sözlük1.items değerlerini verecek k,v keys and values demek #
############# input() kullanıcıdan girdi alma - input()###############

# input("lütfen bir sayı giriniz:") ekrana bu yazı çıkacak ve bizden girdi bekleyecek.
# ama üsttekli şekilde girilen sayıya bir değer atamadığımız için input fonksiyonu bir işimize yaramaz
# girilen değer bir şeye tanımlanmalı bu şekilde kullanabiliriz.
# a=input("lütfen bir sayı giriniz:") gibi
# a=int(input("lütfen bir sayı giriniz:")) diye girersek girilen sayı değeri string olarak çıktı vermeyecek
# int(input()) tanımladığımız için girilen değer ve çıktı integer olmak zorunda. Alfabetik karakterler girilirse hata verir.

# try:
#       a=a=int(input("a:"))
#       print(a)
# except ValueError:
#       print("Lütfen inputu doğru formatta girin.")

####### Mantıksal Bağlaçlar ########

# a = None dersek şimdilik içine bir değer atamadık sonradan atamak istiyoruz
#      a=4 print(a) diyerek sonradan atayabiliyoruz.
# == iki değer birbrine eşitse True Değilse False
# != iki değer birbirine eşit değilse True Değilse False
# < , > , <= , >= soldaki değerin sağdakine göre karşılaştırması .
# and ;T and T sadece T verir, geri kalan hepsi F verir. Hepsi F ise F
# or ; F or F sadece F verir, geri kalan hepsi T verir. Sadece bir tane T yeterli T olması için.
# not False ise True ,True ise False yapıyor. not 2==2, true olan sonucu false yaptı.
#
























    










































