#include <stdio.h>

int main() {
    int n;
    printf("Nhap so phan tu: ");
    scanf("%d", &n); // Người dùng nhập vào số lượng phần tử muốn nhập

    int a[n]; // Khai báo mảng a có n phần tử

    // Nhập các giá trị cho mảng
    for (int i = 0; i < n; i++) {
        scanf("%d", &a[i]); // Nhập từng phần tử của mảng
    }

    // In các giá trị trong mảng ra màn hình
    for (int i = 0; i < n; i++) {
        printf("%d ", a[i]); // In phần tử a[i] ra, cách nhau bằng dấu cách
    }

    return 0;
}
