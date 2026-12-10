# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age

class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)

class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

emp_name = input("Enter employee name: ")
emp_age = int(input("Enter employee age: "))
emp_id = input("Enter employee ID: ")
emp_dept = input("Enter department: ")

pat_name = input("Enter patient name: ")
pat_age = int(input("Enter patient age: "))
pat_id = input("Enter patient ID: ")
pat_disease = input("Enter disease: ")

emp = Employee(emp_name, emp_age, emp_id, emp_dept)
pat = Patient(pat_name, pat_age, pat_id, pat_disease)

print("\nEmployee Details:")
emp.getEmployeeDetails()
print("\nPatient Details:")
pat.getPatientDetails()
```

## Sample Output
```text
Enter employee name: Arun
Enter employee age: 30
Enter employee ID: EMP101
Enter department: CSE
Enter patient name: Ravi
Enter patient age: 45
Enter patient ID: PAT202
Enter disease: Fever

Employee Details:
Name: Arun
Age: 30
Employee ID: EMP101
Department: CSE

Patient Details:
Name: Ravi
Age: 45
Patient ID: PAT202
Disease: Fever
```

![Output Screenshot](screenshots/Question-5.png)

## Result
Thus, the Python program demonstrating hierarchical inheritance was written and executed successfully.

