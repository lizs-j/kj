#include <stdio.h>

int fun1(float a) 
{
	return sqrt(a);
	 
}
int main()
{
	float x=10;
	float y;
	y=fun1(x);
	printf("%.2f\n",y); 
	  return 0;
}
    
