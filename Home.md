Welcome to the assignment-5 wiki!
//insert an element into a sorted array
#include<stdio.h>
int main()
{
	int i,j,temp,n,x,pos,flag;
	printf("enter the size of the array : ");
	{
	scanf("%d",&n);
	}
	printf("enter the elements : \n");
	int a[n];
	for(i=0;i<n;i++)
	{
	scanf("%d",&a[i]);
	}
	for(i=0;i<n;i++)
	{
		for(j=i+1;j<n;j++)
		{
			if(a[i]>a[j])
			{
				temp=a[i];
				a[i]=a[j];
				a[j]=temp;
			}
		}
	}
	printf("the sorted array : \n");
	for(i=0;i<n;i++)
	{
	printf("%d ",a[i]);
	}
	printf("\n\nenter the new element to be inserted : ");
	{
	scanf("%d",&x);
	}
	flag=0;
	for(i=0;i<n;i++)
	{
		if(x<a[i])
		{
			pos=i;
			flag=1;
			break;
		}
		if(flag==0)
		{
			pos=n;
		}
	}
	printf("\nthe new eleement will be inserted at position : %d",pos);
	for(i=n;i>pos;i--)	
	{
		a[i]=a[i-1];
	}
	a[pos]=x;
	n=n+1;
	printf("\n\nthe new array : \n");
	for(i=0;i<n;i++)
	{
		printf("%d ",a[i]);
	}
		return 0;
}