# Program-5A
C module 5
EX NO-5)A)a C program to find  smallest of Three Decimal Numbers Using Pointer
DATE:20/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:TO Write a C program to find  smallest of Three Decimal Numbers Using Pointer.
ALGORITHM:1)Take 3 numbers as input from the user.2)compare the numbers using relational operators.3)assign the smallest number to a pointer.4)print the output using printf() function.
PROGRAM:
```
#include<stdio.h>
int main()
{
    int a,b,c,*p;
    scanf("%d\n%d\n%d\n",&a,&b,&c);
    if(a<b&&a<c)
    {
        p=&a;
    }
    else if(b<a&&b<c){
        p=&b;
    }
    else{
        p=&c;
    }
    printf("smallest is: %d",*p);
}
```
OUTPUT:

<img width="559" height="308" alt="Screenshot 2025-10-20 082701" src="https://github.com/user-attachments/assets/d8ce1327-1598-4751-98a9-5bfb757c6abd" />
RESULT:
Thus,a C program to find  smallest of Three Decimal Numbers Using Pointer has been executed successfully.


