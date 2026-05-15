#include<stdio.h>
int main()
{
    int n,i,s=0;
    printf("ENTER YOUR LAST NUMBER TO COUNT: ");
    scanf("%d",&n);

    for(i=1;i<=n;i++)
    {
        s=s+i;
    }
    printf("sum= %d", s);
    return 0;
}
