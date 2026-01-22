import java.io.*;
import java.util.*;

public class Solution {

    public static void main(String[] args) {
        Scanner inn = new Scanner (System.in);
        float num  = inn.nextFloat();
        System.out.printf("%.6f\n",num);
        System.out.printf("%.4f\n",num);
        System.out.printf("%.2f\n",num);
        System.out.println((int)Math.round(num));
        
        
    }
}
