class Hewan {
    void suara() {
        System.out.println("Hewan mengeluarkan suara");
    }
}

class Kucing extends Hewan {
    void suara() {
        System.out.println("Meong!");
    }
}

class Anjing extends Hewan {
    void suara() {
        System.out.println("Guk guk!");
    }
}

public class PolymorphismExample {
    public static void main(String[] args) {
        Hewan h1 = new Kucing();
        Hewan h2 = new Anjing();
        Hewan h3 = new Hewan();

        h1.suara(); // output: Meong!
        h2.suara(); // output: Guk guk!
        h3.suara(); // output: Hewan mengeluarkan suara
    }
}
