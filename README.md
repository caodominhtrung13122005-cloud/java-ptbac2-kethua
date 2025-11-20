// Lớp cha: Giải phương trình bậc 1 ax + b = 0
public class PhuongTrinhBac1 {
    protected double a;  // hệ số a (có thể truy cập từ lớp con)
    protected double b;  // hệ số b

    // Constructor
    public PhuongTrinhBac1(double a, double b) {
        this.a = a;
        this.b = b;
    }

    // Phương thức giải phương trình bậc 1
    public void giai() {
        System.out.printf("Giải phương trình bậc 1: %.2fx + %.2f = 0%n", a, b);

        if (a == 0) {
            if (b == 0) {
                System.out.println("=> Phương trình vô số nghiệm.");
            } else {
                System.out.println("=> Phương trình vô nghiệm.");
            }
        } else {
            double x = -b / a;
            System.out.printf("=> Nghiệm: x = %.4f%n%n", x);
        }
    }
}

// Lớp con: Giải phương trình bậc 2 ax² + bx + c = 0 (kế thừa từ bậc 1)
class PhuongTrinhBac2 extends PhuongTrinhBac1 {
    private double c;  // hệ số tự do

    // Constructor lớp con
    public PhuongTrinhBac2(double a, double b, double c) {
        super(a, b);   // gọi constructor của lớp cha
        this.c = c;
    }

    // Ghi đè phương thức giai() để giải bậc 2
    @Override
    public void giai() {
        System.out.printf("Giải phương trình bậc 2: %.2fx² + %.2fx + %.2f = 0%n", a, b, c);

        // Nếu a = 0 → thoái hóa thành phương trình bậc 1
        if (a == 0) {
            System.out.println("Đây không còn là phương trình bậc 2 (a = 0). Giải như bậc 1:");
            super.giai();  // gọi phương thức của lớp cha
            return;
        }

        double delta = b * b - 4 * a * c;

        if (delta > 0) {
            double x1 = (-b + Math.sqrt(delta)) / (2 * a);
            double x2 = (-b - Math.sqrt(delta)) / (2 * a);
            System.out.printf("=> Phương trình có 2 nghiệm phân biệt:%n");
            System.out.printf("   x1 = %.4f%n", x1);
            System.out.printf("   x2 = %.4f%n%n", x2);
        } else if (delta == 0) {
            double x = -b / (2 * a);
            System.out.printf("=> Phương trình có nghiệm kép: x = %.4f%n%n", x);
        } else {
            System.out.println("=> Phương trình vô nghiệm (Δ < 0)%n");
        }
    }

    // Main để chạy thử chương trình
    public static void main(String[] args) {
        System.out.println("=== CHƯƠNG TRÌNH GIẢI PHƯƠNG TRÌNH BẬC 2 (OOP - KẾ THỪA) ===\n");

        // Ví dụ 1: Phương trình bậc 2 bình thường
        PhuongTrinhBac2 pt1 = new PhuongTrinhBac2(1, -5, 6);  // x² - 5x + 6 = 0
        pt1.giai();

        // Ví dụ 2: Nghiệm kép
        PhuongTrinhBac2 pt2 = new PhuongTrinhBac2(1, -4, 4);  // x² - 4x + 4 = 0
        pt2.giai();

        // Ví dụ 3: Vô nghiệm
        PhuongTrinhBac2 pt3 = new PhuongTrinhBac2(1, 1, 1);   // x² + x + 1 = 0
        pt3.giai();

        // Ví dụ 4: Thoái hóa thành bậc 1
        PhuongTrinhBac2 pt4 = new PhuongTrinhBac2(0, 8, -16); // 8x - 16 = 0
        pt4.giai();

        // Dùng luôn lớp cha để giải bậc 1 thuần
        System.out.println("--- Giải phương trình bậc 1 thuần túy ---");
        PhuongTrinhBac1 ptBac1 = new PhuongTrinhBac1(3, -9);
        ptBac1.giai();
    }
}
