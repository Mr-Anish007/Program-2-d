# Program-2-d
## C-Module 2
## EX_NO-02)d)-LOOPS
### Date: 19-10-2025
### Name: Anish D
### Register Number:25010086
## AIM:
Write a c program to find the sum of Odd digits using while loop in a Given range
## ALGORITHM:
1. Start the program.
2. Declare three integer variables: num1, num2, and sum. Initialize sum to 0.
3. Read two integer values (num1 and num2) from the user using scanf.
4. Assign the value of num1 to a variable n.
5. Use a while loop that runs as long as n is less than or equal to num2:

   a. Check if n is an odd number (n % 2 != 0).
        i. If true, add n to sum.

    b. Increment n by 1.

7. After the loop ends, print the value of sum.
8. End the program.

## PROGRAM:
```
#include<stdio.h>
int main()
{
    int num1,num2,n,sum=0;
    scanf("%d\n%d",&num1,&num2);
    n=num1;
    while(n<=num2){
        if(n%2!=0)
        {
            sum+=n;
        }
        n++;
    }
    printf("%d",sum);
}
```
## OUTPUT:
<img width="840" height="340" alt="Screenshot 2025-10-19 220159" src="https://github.com/user-attachments/assets/b7b33626-30ae-461e-958c-6594b926b0b0" />

## RESULT:
Thus the program to find the sum of Odd digits using while loop in a Given range has been executed successfully
