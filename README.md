# day6_the-smart-mobile-plan-selector
This program selects the best mobile plan based on monthly data usage and applies discounts for students or corporate users. It calculates the total bill with extra data charges and displays a detailed summary.
#include <stdio.h>

int main() {
    float dataUsed, baseCost, extraDataCost = 0, totalBill, discount = 0, finalBill;
    int isStudent, isCorporate;

    // Input section
    printf("Enter total data used (GB): ");
    scanf("%f", &dataUsed);
    printf("Are you a student? (1-Yes / 0-No): ");
    scanf("%d", &isStudent);
    printf("Corporate user? (1-Yes / 0-No): ");
    scanf("%d", &isCorporate);

    // Check for excessive usage
    if (dataUsed > 100) {
        printf("Excessive Usage – Plan Not Allowed.\n");
    } else {
        // Plan selection using nested if-else
        if (dataUsed < 30) {   // Silver plan
            baseCost = 299;
            if (dataUsed > 30) // no need but logical check
                extraDataCost = (dataUsed - 30) * 50;
        } else if (dataUsed >= 30 && dataUsed <= 60) {  // Gold plan
            baseCost = 499;
            if (dataUsed > 60)
                extraDataCost = (dataUsed - 60) * 40;
        } else {  // dataUsed > 60, Platinum plan
            baseCost = 799;
            if (dataUsed > 60)
                extraDataCost = (dataUsed - 60) * 30;
        }

        // Compute total bill before discount
        totalBill = baseCost + extraDataCost;

        // Apply discount (only one)
        if (isStudent == 1)
            discount = 15;
        else if (isCorporate == 1)
            discount = 10;
        else
            discount = 0;

        finalBill = totalBill - (totalBill * discount / 100);

        // Display bill summary
        printf("\nUser Plan Summary:\n");
        printf("Data Used: %.2f GB\n", dataUsed);

        if (dataUsed < 30)
            printf("Selected Plan: Silver\n");
        else if (dataUsed <= 60)
            printf("Selected Plan: Gold\n");
        else
            printf("Selected Plan: Platinum\n");

        printf("Base Cost: ₹%.2f\n", baseCost);
        printf("Extra Data: %.2f GB\n", (dataUsed > 60 ? dataUsed - 60 : 0));
        printf("Total (before discount): ₹%.2f\n", totalBill);
        printf("Discount Applied: %.0f%%\n", discount);
        printf("Final Bill: ₹%.2f\n", finalBill);
    }

    return 0;
}
