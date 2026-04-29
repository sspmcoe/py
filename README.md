Here is the exact code you provided, with proper indentation (tab spacing) added for readability. No code logic has been changed, added, or removed.

***

### 1. Insertion and Deletion in a Specific Position in an Array

```c
#include <stdio.h>
void display(int arr[], int n) {
    int i;
    for (i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
}
void main() {
    int arr[10] = {1, 2, 3, 4, 5};
    int n = 5, pos = 3, val = 10;
    int i;
    // Insertion
    for (i = n; i >= pos; i--) {
        arr[i] = arr[i - 1];
    }
    arr[pos - 1] = val;
    n++;
    printf("Array after insertion: ");
    display(arr, n);
    // Deletion
    for (i = pos - 1; i < n - 1; i++) {
        arr[i] = arr[i + 1];
    }
    n--;
    printf("Array after deletion: ");
    display(arr, n);
    getch();
}
```

**Sample Output:**
```text
Array after insertion: 1 2 10 3 4 5
Array after deletion: 1 2 3 4 5
```

---

### 2. Recursive Program (Factorial)

```c
#include <stdio.h>
int factorial(int n) {
    return (n == 0) ? 1 : n * factorial(n - 1);
}
void main() {
    int num = 5;
    int result;
    result = factorial(num);
    printf("Factorial of %d is %d\n", num, result);
    getch();
}
```

**Sample Output:**
```text
Factorial of 5 is 120

2
```

---

### 3. Array Implementation of Stack

```c
#include <stdio.h>
#define MAX 5
int stack[MAX], top = -1;
int val;
void push(int val) {
    if (top < MAX - 1) stack[++top] = val;
}
int pop() {
    if (top != -1) return stack[top--];
    return -1; // Stack underflow
}
void display() {
    int i;
    if (top == -1) printf("Stack is empty\n");
    else {
        printf("Stack: ");
        for (i = 0; i <= top; i++) printf("%d ", stack[i]);
        printf("\n");
    }
}
void main() {
    push(10);
    push(20);
    push(30);
    display();
    val = pop();
    printf("Popped: %d\n", val);
    display();
    getch();
}
```

**Sample Output:**
```text
Stack: 10 20 30
Popped: 30
Stack: 10 20
```

---

### 4. Singly Linked List Implementation

```c
#include <stdio.h>
#include <stdlib.h>
struct Node {
    int data;
    struct Node* next;
};
void display(struct Node* head) {
    struct Node* temp = head;
    while (temp != NULL) {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");

3

}
void main() {
    struct Node *head = NULL, *newNode;
    struct Node* temp;
    // Inserting first node
    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = 10;
    newNode->next = NULL;
    head = newNode;
    // Inserting second node
    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = 20;
    newNode->next = NULL;
    head->next = newNode;
    printf("Linked List: ");
    display(head);
    getch();
}
```

**Sample Output:**
```text
Linked List: 10 -> 20 -> NULL
```

---

### 5. Stack Implementation using Linked List

```c
#include <stdio.h>
#include <stdlib.h>
struct Node {
    int data;
    struct Node* next;
};
void display(struct Node* top) {
    struct Node* temp = top;
    printf("Stack: ");
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
    printf("\n");
}
void main() {
    struct Node* top = NULL, *newNode;
    struct Node* temp;
    // Push
    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = 10;
    newNode->next = top;
    top = newNode;
    // Push another element
    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = 20;
    newNode->next = top;
    top = newNode;
    display(top);
    getch();
}

4
```

**Sample Output:**
```text
Stack: 20 10
```

---

### 6. Array Implementation of Linear Queue

```c
#include <stdio.h>
#define MAX 5
int queue[MAX], front = -1, rear = -1;
int val, i;
void enqueue(int val) {
    if (rear < MAX - 1) {
        if (front == -1) front = 0;
        queue[++rear] = val;
    }
}
int dequeue() {
    if (front != -1 && front <= rear) return queue[front++];
    return -1; // Queue underflow
}
void display() {
    if (front == -1) printf("Queue is empty\n");
    else {
        printf("Queue: ");
        for (i = front; i <= rear; i++) printf("%d ", queue[i]);
        printf("\n");
    }
}
void main() {
    enqueue(10);
    enqueue(20);
    display();
    val = dequeue();
    printf("Dequeued: %d\n", val);
    display();
    getch();
}
```

**Sample Output:**
```text
Queue: 10 20
Dequeued: 10
Queue: 20 
```
