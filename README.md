# EXERCISE-ON-IMPLEMENTING-MODULES-CLASSES-AND-INSTANCES
def add(a, b):
    return a + b

def sub(a, b):
    return a - b


# Using the functions
print(add(10, 5))
print(sub(10, 5))


# Class definition
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def display(self):
        print(self.name, self.marks)


# Creating objects
s1 = Student("Ravi", 85)
s2 = Student("Anita", 92)

s1.display()
s2.display()
output:15
5
Ravi 85
Anita 92

