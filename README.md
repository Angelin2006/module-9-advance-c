EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim: 
To write a C program to display stack elements using an array. 

Algorithm:
Include Necessary Header Files
Declare Global Variables
Define the Display Function
Main Function (or Other Relevant Code)
Initialize the stack and top as needed.
Perform stack operations (push, pop, etc.).
Use the display function to visualize the stack's contents

Program:

    int stack[40],top,i;
    void display()
    {
    for(i=top;i>=0;i--)
       {
           printf("%d\n",stack[i]);
       }
    }
Output: 

<img width="366" height="472" alt="image" src="https://github.com/user-attachments/assets/46bb12db-fb8e-4e77-bcd3-08cf484f1b54" />

Result: 
Thus, the program to display stack elements using an array is verified successfully.

EXP NO:12 PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY. 

Aim: 
To create a C program to push the given element in to a stack using array.

Algorithm:
Declare global variables for the stack size, top index, and the stack itself.
Define the push function to add a floating-point number to the stack.
Initialize the stack size, top index, and the stack itself.
Call the push function as needed.

Program:

    int size=3,top=1;
    float stack[40];
    void push (float data)
    {
    if (top==size-1 )
    {
        printf("stack is full\n");      
    }
    else
    {
        top ++;
        stack[top] = data;
    }
    }
    
Output:

<img width="364" height="479" alt="image" src="https://github.com/user-attachments/assets/b2ae8527-9467-471a-b01a-9e7d478cf6a4" />

Result: 
Thus, the program to push the given element in to a stack using array is verified successfully

EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.

Aim: 
To write a C program to display queue elements using array

Algorithm:
Declare global variables for the queue, rear, front, and iteration.
Define the display function to print the elements of the queue.
Initialize the queue, rear, and front as needed.
Call the display function and perform other queue operations as needed.

Program:

    int queue[50], rear, front,i;
    void display()
    {
    if(front==-1)
    {
        printf("No elements to display");     
    }
    else
    {
        for(i=front;i<=rear;i++)
        {
            printf("%d ",queue[i]);    
        }  
    }
    }
    
Output:

<img width="697" height="485" alt="image" src="https://github.com/user-attachments/assets/c8282063-6f48-4c8c-a1a1-c87e52b4d2f9" />

Result: 
Thus, the program to display queue elements using array is verified successfully.

EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY. 

Aim: 
To write a C program to insert elements in queue using array.

Algorithm:

Declare global variables for the size, rear, front, and the queue itself.
Define the enqueue function to add a float to the queue.
Initialize the rear, front, and size of the queue as needed.
Call the enqueue function as needed.

Program:

    int size=4, rear=-1, front=-1; 
    float queue[50];
    void enqueue(float data)
    {
    if(rear<size)
    {
        if(front==-1)
        {
            front=0;
        }
        rear=rear+1;
        queue[rear]=data;
        
    }
    }
Output:

<img width="733" height="410" alt="image" src="https://github.com/user-attachments/assets/d6185772-a0e3-4811-afa4-3afb8bbb53e0" />

Result: Thus, the program to insert elements in queue using array is verified successfully.

EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

Check if the Queue is Empty o If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
Delete the Front Element o If the queue is not empty, the element at the front index is deleted. o Increment the front pointer by 1 to remove the element and point to the next element in the queue.
Check if the Queue Becomes Empty After Deletion: o After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
End the Function.
Program:

    int front, rear;
    void dequeue()
    {
    if(front==-1&&rear==-1)
    printf("Queue Underflow.");
    else if(front==rear)
    front=rear=-1;
    else{
        front=front+1;
    }
    }
    
Output: 

<img width="694" height="609" alt="image" src="https://github.com/user-attachments/assets/8229e878-a55d-41a5-8850-b5435861e956" />

Result: Thus, the function that deletes an element from a queue implemented using an array is verified successfully.

