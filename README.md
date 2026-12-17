
import java.util.*;

class Stock {
    String name;
    double price;

    Stock(String name, double price) {
        this.name = name;
        this.price = price;
    }
}

public class StockTradingPlatform {

    static Scanner sc = new Scanner(System.in);

    static double balance = 100000;

    static Stock[] stocks = {
        new Stock("TCS", 3500),
        new Stock("INFOSYS", 1800),
        new Stock("WIPRO", 500),
        new Stock("RELIANCE", 2500)
    };

    static int[] quantity = new int[4];

    public static void main(String[] args) {

        int choice;

        System.out.println("================================");
        System.out.println("      STOCK TRADING PLATFORM");
        System.out.println("================================");

        do {
            System.out.println("\n1. View Stocks");
            System.out.println("2. Buy Stocks");
            System.out.println("3. Sell Stocks");
            System.out.println("4. View Portfolio");
            System.out.println("5. Exit");

            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    viewStocks();
                    break;

                case 2:
                    buyStocks();
                    break;

                case 3:
                    sellStocks();
                    break;

                case 4:
                    viewPortfolio();
                    break;

                case 5:
                    System.out.println("Thank you for using the platform!");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 5);

        sc.close();
    }

    static void viewStocks() {

        System.out.println("\n----- STOCK MARKET -----");

        for (int i = 0; i < stocks.length; i++) {
            System.out.println((i + 1) + ". "
                    + stocks[i].name
                    + " - Rs." + stocks[i].price);
        }
    }

    static void buyStocks() {

        viewStocks();

        System.out.print("Select stock number: ");
        int index = sc.nextInt() - 1;

        if (index < 0 || index >= stocks.length) {
            System.out.println("Invalid stock!");
            return;
        }

        System.out.print("Enter quantity: ");
        int qty = sc.nextInt();

        if (qty <= 0) {
            System.out.println("Invalid quantity!");
            return;
        }

        double cost = stocks[index].price * qty;

        if (cost <= balance) {

            balance -= cost;
            quantity[index] += qty;

            System.out.println("Stock purchased successfully!");
            System.out.println("Remaining Balance: Rs." + balance);

        } else {
            System.out.println("Insufficient balance!");
        }
    }

    static void sellStocks() {

        viewStocks();

        System.out.print("Select stock number: ");
        int index = sc.nextInt() - 1;

        if (index < 0 || index >= stocks.length) {
            System.out.println("Invalid stock!");
            return;
        }

        System.out.print("Enter quantity: ");
        int qty = sc.nextInt();

        if (qty <= 0) {
            System.out.println("Invalid quantity!");
            return;
        }

        if (qty <= quantity[index]) {

            double amount = stocks[index].price * qty;

            balance += amount;
            quantity[index] -= qty;

            System.out.println("Stock sold successfully!");
            System.out.println("Amount received: Rs." + amount);

        } else {
            System.out.println("Not enough stocks available!");
        }
    }

    static void viewPortfolio() {

        double totalValue = 0;

        System.out.println("\n----- MY PORTFOLIO -----");

        for (int i = 0; i < stocks.length; i++) {

            double value = quantity[i] * stocks[i].price;

            totalValue += value;

            System.out.println(stocks[i].name
                    + " Quantity: " + quantity[i]
                    + " Value: Rs." + value);
        }

        System.out.println("Available Balance: Rs." + balance);

        System.out.println("Total Portfolio Value: Rs."
                + (balance + totalValue));
    }
}

