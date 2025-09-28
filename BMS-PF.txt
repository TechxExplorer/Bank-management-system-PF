#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <string.h>

int count = 0, dip_amt, with_amt, trans_amt;

void createacc();
void identity_check();
void menu();
void checkDetail();
void deposit_money();
void withdraw_money();
void transfer_money();
void change_pword();
void divider();

struct BANK
{
	char name[50];
	int acno;
	float balance;
	char password[50];
};

struct BANK A1;

void divider()
{
	for (int i = 0; i < 50; i++)
	{
		printf("-");
	}
}

int main()
{
	int opt;
	int check = 0;
	printf("\nWhat do you want to do?");
	printf("\n\n1.Register an account");
	printf("\n\n2.Login to an account");
	printf("\n\nYour choice: ");
	scanf_s("%d", &opt);
	if (opt == 1)
	{
		createacc();
	}
	else if (opt == 2)
	{
		identity_check();
	}
	return 0;
}

void menu()
{
	system("cls");
	divider();
	printf("\n\t\tWelcome %s\n", A1.name);
	divider();
	printf("\n\tMENU\n");
	divider();
	printf("\n1.Deposit Money\n");
	printf("2.Withdraw Money\n");
	printf("3.Transfer Money\n");
	printf("4.Account details\n");
	printf("5.Change password\n");
	printf("6.Exit\n");
	divider();
}
void createacc()
{
	FILE* ptr;
	char filename[50];
	printf("Enter your name : ");
	scanf_s("%s", A1.name, sizeof(A1.name));
	printf("\nEnter your account no. : ");
	scanf_s("%d", &A1.acno);
	printf("\nEnter your password: ");
	scanf_s("%s", A1.password, sizeof(A1.password));
	A1.balance = 0;
	strcpy_s(filename, A1.password);
	errno_t err = fopen_s(&ptr, "Password.txt", "wb");
	if (err == 0)
	{
		fwrite(&A1, sizeof(struct BANK), 1, ptr);
		printf("\n\n***Account successfully registered*");
		divider();
	}
	else
	{
		printf("\n\nSomething went wrong...Please try again");

	}
	fclose(ptr);
}

void identity_check()
{
	system("cls");
	char yname[50];
	char pword[50];
	int ch, check = 0;
	char cont = 'y';
	FILE* ptr;
	char ch1, ch2, ch3, ch4;
	printf("\n\nVerify your identity");
	printf("\n\nEnter your name: ");
	scanf_s("%s", yname, sizeof(yname));

pin:
	printf("\nEnter your password: ");
	ch1 = _getch();
	check++;
	printf("*");
	ch2 = _getch();
	printf("*");
	ch3 = _getch();
	printf("*");
	ch4 = _getch();
	printf("*");
	pword[check - 1] = ch1;
	pword[check] = ch2;
	pword[check + 1] = ch3;
	pword[check + 2] = ch4;
	pword[check + 3] = '\0';

	errno_t err = fopen_s(&ptr, "Password.txt", "rb");

	if (err != 0)
	{
		printf("\nYour account is not registered");
	}
	else
	{
		fread(&A1, sizeof(struct BANK), 1, ptr);
		fclose(ptr);
		if (strcmp(pword, A1.password) == 0)
		{
			printf("\n\nPassword Matched");
			while (cont == 'y')
			{
				menu();
				printf("\nEnter your choice :\n");
				scanf_s("%d", &ch);
				switch (ch)
				{
				case 1:
					system("cls");
					deposit_money();
					break;
				case 2:
					system("cls");
					withdraw_money();
					break;
				case 3:
					system("cls");
					transfer_money();
					break;
				case 4:
					system("cls");
					checkDetail();
					break;
				case 5:
					system("cls");
					change_pword();
					break;
				case 6:
					system("cls");
					exit(0);
					break;
				default:
					printf("**Invalid choice**");
				}
				printf("\nDo you want to continue the transactions[y/n]: ");
				scanf_s(" %c", &cont);
			}
		}
		else
		{
			if (check == 3)
			{
				printf("\n\nSo many unsuccessful tries. Your account is blocked\n");
				exit(0);
			}
			printf("\n\nInvalid pin...Try Again\n");
			goto pin;
		}
	}
}

void checkDetail()
{
	printf("\nName : %s\n", A1.name);
	printf("\nAccount No. : %d\n", A1.acno);
	printf("\nPassword = %s\n ", A1.password);
	printf("\n%d transactions have been made from your account \n", count);
	printf("Press any key.....");
	_getch();
	printf("Your current balance is %.2f", A1.balance);
}

void deposit_money()
{
	FILE* ptr;
	errno_t err = fopen_s(&ptr, "Password.txt", "ab");
	printf("**DEPOSITING MONEY**\n");
	divider();
	printf("\nEnter the amount you want to deposit\n");
	scanf_s("%d", &dip_amt);
	if (dip_amt <= 0)
		printf("Invalid amount\n");
	else
	{
		A1.balance += dip_amt;
		printf("*Money Deposited*\n");
		printf("Now balance : %f\n", A1.balance);
		fwrite(&A1, sizeof(struct BANK), 1, ptr);
		fprintf(ptr, "\nRs%d had been deposited to your account \n", dip_amt);
		count++;
		fclose(ptr);
	}
	printf("Press any key....\n");
	_getch();
}

void withdraw_money()
{
	FILE* ptr;
	errno_t err = fopen_s(&ptr, "Password.txt", "ab");
	printf("**WITHDRAWING MONEY**\n");
	divider();
	printf("\nEnter the amount you want to withdraw\n");
	scanf_s("%d", &with_amt);
	if (A1.balance < with_amt)
	{
		printf("*Insufficient balance*\n");
	}
	else
	{
		A1.balance -= with_amt;
		printf("**Money withdrawn**\n");
		printf("Current balance : %f\n", A1.balance);
		fwrite(&A1, sizeof(struct BANK), 1, ptr);
		fprintf(ptr, "\nRs%d had been withdrawn from your account \n", with_amt);
		count++;
		fclose(ptr);
	}
	printf("Press any key....\n");
	_getch();
}

void transfer_money()
{
	int ac;
	FILE* ptr;
	errno_t err = fopen_s(&ptr, "Password.txt", "ab");
	printf("**TRANSFERRING MONEY**\n");
	divider();
	printf("\nEnter the account no. in which you want to transfer the money : ");
	scanf_s("%d", &ac);
	printf("\nEnter the amount you want to transfer\n");
	scanf_s("%d", &trans_amt);

	if (A1.balance < trans_amt)
	{
		printf("*You have not sufficient balance*\n");
	}
	else
	{
		A1.balance -= trans_amt;
		printf("*Money Transferred*\n");
		printf("Current balance : %f\n", A1.balance);
		fwrite(&A1, sizeof(struct BANK), 1, ptr);
		fprintf(ptr, "\nRs%d had been transferred from your account to %d\n", trans_amt, ac);
		count++;
	}
	fclose(ptr);
	printf("Press any key....\n");
	_getch();
}

void change_pword()
{
	FILE* ptr;
	errno_t err = fopen_s(&ptr, "Password.txt", "wb");
	char pasword[50];
	printf("Please enter your new password");
	scanf_s("%s", pasword, sizeof(pasword));
	strcpy_s(A1.password, pasword);
	fwrite(&A1, sizeof(struct BANK), 1, ptr);
	if (fwrite != 0)
		printf("Password is successfully changed");
	fclose(ptr);
	printf("Press any key....\n");
	_getch();
}