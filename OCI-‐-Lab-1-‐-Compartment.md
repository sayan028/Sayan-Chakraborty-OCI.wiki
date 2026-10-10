## **Meaning of Compartment in OCI**

In Oracle Cloud Infrastructure (OCI), a Compartment is a logical container used to organize and manage cloud resources within a tenancy.

Think of a compartment like a folder inside our OCI tenancy. We can place related resources together and control who can access and manage those resources.

Simple Example

Suppose ABC Technologies has one OCI tenancy:

               OCI TENANCY/ROOT
                      │
            APPLICATION COMPARTMENT
          ┌───────────┼───────────┐
          │           │           │
      Development  Production   Testing
      Compartment  Compartment  Compartment

## **Why do we use Compartments?**

1. Organization - Helps us organize resources based on projects, departments, or environments.

2. Access Control - We can use policies to control which users or groups can access resources in a compartment.

3. Resource Management - Makes it easier to manage related resources together.

4. Cost Tracking - Resources can be grouped into compartments to help with tracking and managing usage and costs.

## **How many layers can be created in a compartment?**

We can create seven layers of compartments, including the root compartment.

## **How to create a Compartment in OCI**

### **Click on the Burger menu/Nevegation menue**

<img width="1929" height="851" alt="image" src="https://github.com/user-attachments/assets/fdffede1-54fd-46d6-8e2f-45e319e4d399" />

## **Click on Identity & Security**

<img width="1924" height="832" alt="image" src="https://github.com/user-attachments/assets/af8beb83-c626-4246-842e-8cd288ebddbb" />

## **Click on Compartments**

<img width="1900" height="767" alt="image" src="https://github.com/user-attachments/assets/c5dcdb1e-8d32-46cb-88d6-763e02f944e3" />

## **Click on the Root Name**

<img width="1905" height="867" alt="image" src="https://github.com/user-attachments/assets/9216d0f4-ebe9-4031-878e-2a49aecc8ba2" />

## **Click on Create Compartments**

<img width="1911" height="826" alt="image" src="https://github.com/user-attachments/assets/84167ba5-6787-4a23-a17f-2f66a1dd98ec" />

## **Write the application name in the Name field and the company details in the Description field**

<img width="1895" height="821" alt="image" src="https://github.com/user-attachments/assets/009d1add-e27b-4de7-86f7-281243250e20" />

## **Click on Create Compartment**

<img width="1907" height="832" alt="image" src="https://github.com/user-attachments/assets/61bcd2a3-bda5-45d7-b9a4-e6110b82554c" />

## **Create two child compartments in the application compartment**

<img width="1520" height="696" alt="image" src="https://github.com/user-attachments/assets/7a1ccdf0-f7cb-4683-9368-473df069adac" />

## **Explanation of Child Compartments in OCI**

In Oracle Cloud Infrastructure (OCI), child compartments are compartments created inside a parent compartment. They help you organize and manage cloud resources such as Compute Instances, Virtual Cloud Networks (VCNs), storage, and databases.

<img width="1222" height="382" alt="image" src="https://github.com/user-attachments/assets/329c81ce-609b-4914-a231-b6fed542838b" />
