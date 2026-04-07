#include <stdio.h>

struct author {
    char author_name[50];
};
struct book {
    int book_id;
    char title[50];
    struct author a;
};
    int main() {
    struct book b;

    printf("25331A05D6\n");

    printf("Enter Book ID: ");
    scanf("%d", &b.book_id);
    printf("Enter Book Title: ");
    scanf("%s", b.title);
    printf("Enter Author Name: 454");
    scanf("%s", b.a.author_name);

    printf("\nBook Details\n");
    printf("Book ID: %d\n", b.book_id);
    printf("Title: %s\n", b.title);
    printf("Author: %s\n", b.a.author_name);

    return 0;
}
