Java Serialimzation

Serileştirme oluşturulan nesnenin veri tipi ve sırası bozulmadan depolama alanında saklanılmasını ve kullanılmasını saglar. Veri depolama alanında byte olarak saklandıgından bozulma olmaz.

Eğer serileştirdiğiniz sınıfta bağımlılık varsa bağımlı olunan sınıfta serileştirmek gerekir.

Eğer serileştirmek istediğiniz veriler varsa transient kelimesini kullanmanız gerekmektedir.

Ör:

private transient String isim

private transient subdeneme sdeneme

Bazen transient kodunu kullanamadıgımız alanlar vardır([Mesela](http://stackoverflow.com/questions/95181/java-serialization-with-non-serializable-parts?noredirect=1&lq=1)).Bu gibi durumlarda Externalizable implementasyonunu kullanırız. Bu implement bize writeExternal() ve readExternal() metodlarını doldurmamızı ıster bu metodlara serileştirmek istediğimiz verileri bu metodlara yazarırız. [Örnek Kullanımı](http://stackoverflow.com/a/15518194) Daha fazla kod yazmaktasınız ama sadece istediginiz veriyi siz sectiginizden performans olarak daha iyidir.

Eğer kodunuzda bir değişiklik ekleme yaptıgınızda kod hata verecektır ve verileri alamıcaktır. Bu durumda serialVersionUID adlı veri tanımlamanız gerekiyor bu veri sizin nesnenizin versiyon numarasını tutuyor bu veri sayesinde kodunuza ekleme yaptıgınızda hata vermeden verinizi cekmeye yaramaktadır.Eğer kodunuzda bir değişkli yaptıgınızda ornegın ınt olan veriyi string yaptıgınızda bu durumda serialVersionUID değiştirmeniz(1l -> 2l) gerekmektedir. serialVersionUID  tanımlamadığızda jvm otamatik kendi üretecektir.

Örnek Kullanım: private static final long serialVersionUID = 1L;

import java.io.Serializable;

public class Deneme implements Serializable {

private static final long serialVersionUID = 1L;

private String yazi;
 
    public Deneme(String yazi) {
        this.yazi= yazi;
    }
 
    public String getyazi() {
        return yazi;
    }
 
    public void setyazi(String yazi) {
        this.yazi= yazi;
    }
 
    @Override
    public String toString() {
        return "Deneme =" + "yazi=" + yazi ;
    }
}