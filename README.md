package banking;
import com.sun.jdi.connect.spi.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;


import java.util.Scanner;
import java.util.Random;

public class Main {
    public static void main(String[] args) {
        Menu menu = new Menu();
        String url ="jdbc:sqlite:my.db";

        var card ="CREATE TABLE card ("+
                "id INT," +
                "number VARCHAR(20)," +
                "pin VARCHAR(5)," +
                "balance INT" +
                ");";
        try (var conn = DriverManager.getConnection(url)) {
            if (conn != null) {
                var meta = conn.createStatement();
                meta.execute(card);

            }
        } catch (SQLException e) {
            System.err.println(e.getMessage());
        }

        Scanner sc = new Scanner(System.in);
        boolean isopen = true;
        while (isopen) {
            System.out.println("1. Create an account\n" +
                    "2. Log into account\n" +
                    "0. Exit");
            int input = sc.nextInt();
            switch (input) {
                case 1:
                    menu.cardCreated();
                    break;
                case 2:
                   menu.login();
                    break;
                case 0:
                    System.out.println("Bye!");
                    isopen = false;
                    break;
            }
        }

    }
}
__________________________________________________________________________________________________________________________
package banking;

import java.util.HashMap;
import java.util.Random;
import java.util.Scanner;

public class Menu {
   

    private final int[] startItems = {
            4, 0, 0, 0, 0, 0
    };
    String cardNumber = "";
    String pinNumber = "";
    boolean isopen = true;
    int balance = 0;
    int sum;

    HashMap<String, String> cardInfo = new HashMap<>();

    public void cardCreated() {
        int sum = 0;

        Random rd = new Random();
        int[] demo = new int[16];

        // init start symbols
        for (int i = 0; i < startItems.length; i++) {
            demo[i] = startItems[i];
        }

        for (int i = 6; i < demo.length; i++) {
            demo[i] = rd.nextInt(0, 9);
            if (i % 2 == 0) {
                demo[i] = demo[i] * 2;
            }
            if (demo[i] > 9) {
                demo[i] -= 9;
            }
            sum += demo[i];
        }
        int z = 10 - (sum % 10);
        demo[15] = z;
        int[] pin = new int[4];
        for (int i = 0; i < pin.length - 1; i++) {
            pinNumber += rd.nextInt(0, 9);
        }
        print(demo, pin);
        for (int i = 0; i < demo.length; i++) {
            cardNumber += demo[i];
        }
        cardInfo.put(cardNumber, pinNumber);
        System.out.println();
    }

    public void login() {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Enter your card number:");
        String cn = scanner.nextLine();
        System.out.println("Enter your PIN:");
        String pn = scanner.nextLine();
        if (cardInfo.containsKey(cn) && cardInfo.containsValue(pn)) {
            System.out.println("You have successfully logged in!");
            while (isopen) {
                System.out.println("1. Balance\n" +
                        "2. Log out\n" +
                        "0. Exit");
                int choise = scanner.nextInt();
                switch (choise) {
                    case 1:
                        System.out.println("Balance: " + balance);
                        break;
                    case 2:
                        System.out.println("You have successfully logged out!");
                        isopen = false;
                        break;
                    case 0:
                        isopen = false;
                        break;
                    default:
                        System.out.println("ERROR");
                        break;
                }
            }
        } else {
            System.out.println("ERROR");
        }
    }

    public void print(int[] a, int[] b) {
        System.out.println("Your card has been created\n" +
                "Your card number:");
        for (int i = 0; i < a.length; i++) {
            System.out.print(a[i]);
        }
        System.out.println();
        System.out.println("Your card PIN:");
        for (int i = 0; i < b.length; i++) {
            System.out.print(b[i]);
        }
        System.out.println();
    }
}
