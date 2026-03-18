#include<stdio.h>

long long factorial(int );

int main()
{
int number;

printf("enter positive integer");
scanf("%d",&number);

if (number 0){
printf("error:factorial is not defined for negative numbers")
}
else {
printf("factorial of %d=%lld\n",number,factorial(number));
}

return 0;
}


long long factorial(int n0
{
if(n<=1)
{
return 1;

return n*factorial(n-1);

}











