package randomnumbersproject;

import java.util.Random;
import java.util.Scanner;

/**
 *
 * @author pdiltz2027
 */
public class RandomNumbersProject {

    public static void main(String[] args) {

        Scanner scan = new Scanner(System.in);
        Random generator = new Random();

        String input = "";

        while (!input.equals("-1")) {

            System.out.println("Press p for a phone number.");
            System.out.println("Press r to roll a 6-sided die.");
            System.out.println("Enter -1 to stop.");

            input = scan.next();

            // Part 1 - Phone Number Generator
            if (input.equals("p")) {

                // First 3 digits: each digit can only be 0-7
                int num1 = generator.nextInt(8);
                int num2 = generator.nextInt(8);
                int num3 = generator.nextInt(8);

                // Second 3 digits: 000-655
                int middle = generator.nextInt(656);

                // Last 4 digits: 0000-9999
                int last = generator.nextInt(10000);

                System.out.printf("%d%d%d-%03d-%04d%n",
                        num1, num2, num3, middle, last);
            }

            // Part 2 - 6-sided Die Generator
            else if (input.equals("r")) {

                int die = generator.nextInt(6) + 1;

                System.out.println("You rolled a " + die);
            }
        }

        System.out.println("Program ended.");
    }
}
