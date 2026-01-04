# mad-libs-game-
Mad Libs in Java is a fun, interactive word-based game where the program asks the user to input different types of words such as a noun, verb, adjective, place, or name. These words are then inserted into a pre-written story template to generate a humorous and often unpredictable final story.  
import java.util.Scanner;

public class Lib{
    public static void main(String[]args){
        Scanner scanner = new Scanner(System.in);
        String adjective1 ;
        String noun1 ;
        String adjective2 ;
        String verb1 ;
        String adjective3 ;
        System.out.println("Enter an adjective (description):");
        adjective1 = scanner.nextLine();
        System.out.println("enter an noun (or person):");
        noun1 = scanner.nextLine();
        System.out.println("Enter an adjective (description):");
        adjective2 = scanner.nextLine();
        System.out.println("Enter a verb end with -ing (acting):");
        verb1 = scanner.nextLine();
        System.out.println("Enter an adjective (description):");
        adjective3 = scanner.nextLine();

        System.out.println("\n ******************** ");
        System.out.println(" MAD LIBS GAME");
        System.out.println("\n ******************** ");
        System.out.println("\n Today I went a " + adjective1 + " zoo .");
        System.out.println(" In an exhibits , I saw a " + noun1 + ".");
        System.out.println( noun1 + " was "  + adjective2 +  " and "  + verb1 + " !");
        System.out.println("I was " + adjective3 +  " ! ");

        scanner.close();
    }
}
