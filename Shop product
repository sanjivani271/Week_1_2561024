#include <stdio.h>
#include <stdlib.h>

struct product
{
    int pid;
    char name[20];
    int qty;
    float price;
    float total;
};

int main()
{
    struct product p;
    FILE *fp;
    int i, searchId, found = 0;
    float grandTotal = 0;

    /* --------- WRITE DATA TO FILE --------- */
    fp = fopen("product.txt", "w");

    if (fp == NULL)
    {
        printf("File cannot be opened\n");
        return 1;
    }

    printf("Enter details of 5 products\n");

    for (i = 0; i < 5; i++)
    {
        printf("\nProduct %d\n", i + 1);

        printf("Enter Product ID: ");
        scanf("%d", &p.pid);

        printf("Enter Product Name: ");
        scanf("%s", p.name);

        printf("Enter Quantity: ");
        scanf("%d", &p.qty);

        printf("Enter Price: ");
        scanf("%f", &p.price);

        p.total = p.qty * p.price;

        fwrite(&p, sizeof(p), 1, fp);
    }

    fclose(fp);

    /* --------- READ AND DISPLAY DATA --------- */
    fp = fopen("product.txt", "r");

    printf("\n\nProduct Details\n");
    printf("---------------------------------------------------------\n");
    printf("ID\tName\tQty\tPrice\tTotal\n");
    printf("---------------------------------------------------------\n");

    while (fread(&p, sizeof(p), 1, fp))
    {
        printf("%d\t%s\t%d\t%.2f\t%.2f\n",
               p.pid, p.name, p.qty, p.price, p.total);

        grandTotal += p.total;
    }

    printf("---------------------------------------------------------\n");
    printf("Total Bill = %.2f\n", grandTotal);

    fclose(fp);

    /* --------- SEARCH PRODUCT BY ID --------- */
    printf("\nEnter Product ID to search: ");
    scanf("%d", &searchId);

    fp = fopen("product.txt", "r");

    while (fread(&p, sizeof(p), 1, fp))
    {
        if (p.pid == searchId)
        {
            printf("\nProduct Found\n");
            printf("ID: %d\n", p.pid);
            printf("Name: %s\n", p.name);
            printf("Quantity: %d\n", p.qty);
            printf("Price: %.2f\n", p.price);
            printf("Total Price: %.2f\n", p.total);
            found = 1;
            break;
        }
    }

    if (!found)
    {
        printf("\nProduct not found\n");
    }

    fclose(fp);

    return 0;
}
