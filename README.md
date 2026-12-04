#include<stdio.h>
#include<conio.h>
#include<windows.h>
#include<dos.h> 
#include<string.h> 
#define p gotoxy

using namespace std;

void gotoxy(int x, int y)
{
   HANDLE col=GetStdHandle(STD_OUTPUT_HANDLE);
   COORD row;
   row.X=x;
   row.Y=y;
   SetConsoleCursorPosition(col, row);
}

 void box(int col1,int row1,int col2,int row2,char ch)
{   
	int x;
	for (x=col1;x<=col2;x++) 
	{
		gotoxy(x,row1); putchar(ch);
		gotoxy(x,row2); putchar(ch);	
	}
	for (x=row1;x<=row2;x++) 
	{
		gotoxy(col1,x); putchar(ch);
		gotoxy(col2,x); putchar(ch);
	}
}

void line1(int col1,int row1,int col2,int row2)
{
	int x;
    for (x = col1; x <= col2; x++) 
	{
        gotoxy(x, row1); putchar(196);
        gotoxy(x, row2); putchar(196);
    }
    for (x = row1; x <= row2; x++) 
	{
        gotoxy(col1, x); putchar(179);
        gotoxy(col2, x); putchar(179);
    }
    gotoxy(col1, row1); putchar(218); 
    gotoxy(col2, row2); putchar(217); 
    gotoxy(col2, row1); putchar(191); 
    gotoxy(col1, row2); putchar(192); 
}

void line2(int col1,int row1,int col2,int row2)
{
	int x;
	for (x=col1;x<=col2;x++)
	{
		gotoxy(x,row1);putchar(205);
		gotoxy(x,row2);putchar(205);
		
	}
	for (x=row1;x<=row2;x++)
	{
		gotoxy(col1,x);putchar(186);
		gotoxy(col2,x);putchar(186);
	}
	gotoxy(col1,row1);putchar(201);
	gotoxy(col2,row2);putchar(188);
	gotoxy(col2,row1);putchar(187);
	gotoxy(col1,row2);putchar(200);
}

void fillscreen(int col1,int row1,int col2,int row2,char ch)
{
	int col,row;
	for(col=col1;col<=col2;col++)
	{
		for(row=row1;row<=row2;row++)
		{
			gotoxy(col,row);putchar(ch);
		}
	}
}

void clearportion(int col1,int row1,int col2,int row2)
{
	int col,row;
	for(col=col1;col<=col2;col++)
	{
		for(row=row1;row<=row2;row++)
		{
			gotoxy(col,row);putchar(' ');
		}
	}
}

void printxy(int col, int row, char ch[])
{
	gotoxy(col,row);puts(ch);
	
}
void center(int row, char ch[])
{
	int col=(80-strlen(ch))/2+1;
	gotoxy(col,row);
	puts(ch);
}



main()
{
	FILE *fp;
	fp=fopen("grades.txt","r");
	char snum[10],lname[10],fname[10];
	float mt,fn,ave=0,sw=0;
	int page=0,lctr=0,row=13,count=0;
	line2(2,2,80,24);
	while(fscanf(fp,"%s %s %s %f %f",snum,lname,fname,&mt,&fn)!=EOF);
	{	if (sw==0)
		{   
		sw=1;
		page++;
		
		center(3,"Polytechnic University of the Phils.");
		center(4,"San Juan Campus");
		center(5,"San Juan City");
		gotoxy(5,7);printf("Page: ");
		gotoxy(5,9);printf("#    Student  Student         Midterms     Finals     Average     Remarks");
		gotoxy(5,10);printf("     Number   Name	    ");
		gotoxy(5,11);printf("=========================================================================");
		}
	
		lctr++;
		count++;
		gotoxy(5,row);printf("%d",lctr);
		gotoxy(10,row);printf("%s",snum);
		gotoxy(25,row);printf("%s %s",fname,lname);
		gotoxy(40,row);printf("%.2f",mt);
		gotoxy(53,row);printf("%.2f",fn);
		ave=(mt+fn)/2;
		gotoxy(63,row);printf("%.2f",ave);
		gotoxy(71,row);
		if (ave<=3.12)
			printf("Passed");
		else
			printf("Failed");
		row++;
		if(count==4)
		{
			gotoxy(5,18);printf("Press any key..,");
			getch();
			gotoxy(5,18);printf(" ");
			sw=0;
			count=0;
			row=13;
		}
		}
}
