
# Structured Data and Unstructured Data in Oracle Cloud Infrastructure (OCI)

---

## 1. Introduction

Data is an important part of every organisation. It is generated in different formats and is stored, processed, and managed using various technologies.

Based on how information is organised, data can mainly be classified into two categories:

1. **Structured Data**
2. **Unstructured Data**

Oracle Cloud Infrastructure (OCI) provides different cloud services to store, manage, process, and analyse both types of data.

## 2. Structured Data

**Structured data** refers to information that is organised in a predefined format, usually arranged in rows and columns. It follows a fixed structure or schema, which makes it easier to store, search, retrieve, and analyse.

Structured data is generally maintained in relational databases, where information is organised into tables containing rows and columns.

### Examples of Structured Data

- Employee records, such as employee ID, name, department, and salary.
- Customer details, including customer ID, contact number, and address.
- Bank transaction records.
- Student information, such as roll number, name, class, and marks.
- Product details, including product ID, name, price, and quantity.

### Example of Structured Data

| Employee ID | Employee Name | Department | Salary |
|---|---|---|---|
| 101 | Rahul | IT | 40,000 |
| 102 | Priya | HR | 35,000 |
| 103 | Amit | Finance | 45,000 |

In this example, every record follows the same format. Each column represents a specific field, and each row contains information about an employee.

### Features of Structured Data

- Follows a predefined schema or format.
- Organised in rows and columns.
- Easy to search, filter, and retrieve.
- Can be managed using SQL (Structured Query Language).
- Suitable for relational database systems.
- Provides a consistent format for storing information.

### Structured Data Services in OCI

OCI offers several services that can be used to store and manage structured data.

**1. Oracle Autonomous Database**

A managed database service that automates database administration tasks such as provisioning, patching, backups, and performance tuning. It can be used to store and manage structured data.

**2. Oracle Base Database Service**

Provides Oracle Database environments on OCI infrastructure. It supports relational database workloads and structured information.

**3. MySQL HeatWave**

A managed MySQL database service that supports transactional and analytical workloads.

**4. Oracle NoSQL Database Cloud Service**

A managed database service designed for applications that require flexible data models, including key-value and document-based data.

## 3. Unstructured Data

**Unstructured data** refers to information that does not follow a fixed tabular format or predefined relational database structure. It may contain different types of content, making it more difficult to organise and analyse using traditional relational database methods.

Unstructured data is commonly available in the form of documents, images, videos, audio files, and other digital content.

### Examples of Unstructured Data

- Images and photographs.
- Video recordings.
- Audio files and voice recordings.
- PDF documents and text files.
- Emails and social media posts.
- Scanned documents.
- Surveillance camera recordings.

### Example of Unstructured Data

Consider a company that stores the following information:

- Employee photographs.
- Recorded training sessions.
- Interview videos.
- PDF copies of employee documents.
- Audio recordings of meetings.

These files do not follow a common row-and-column structure. Each file may have a different format and content.

### Features of Unstructured Data

- Does not follow a fixed tabular structure.
- Can exist in multiple file formats.
- May contain text, images, audio, or video.
- More difficult to analyse using traditional relational database queries.
- Often requires specialised tools for processing and analysis.
- Can require large amounts of storage capacity.

### Unstructured Data Services in OCI

OCI provides cloud services that can store and process unstructured data.

**1. OCI Object Storage**

A scalable storage service used to store large amounts of unstructured data, including images, videos, backups, documents, and log files.

**2. OCI File Storage**

A managed file storage service that provides a shared file system. It can be used by multiple compute instances to access files.

**3. OCI Archive Storage**

A low-cost storage option designed for data that is accessed infrequently but needs to be retained for long periods.

**4. OCI Data Science**

A platform for developing, training, and managing machine learning models. It can be used to work with different types of datasets, including unstructured data.

## 4. Difference Between Structured Data and Unstructured Data

| Basis | Structured Data | Unstructured Data |
|---|---|---|
| Meaning | Data arranged in a predefined format. | Data without a fixed tabular structure. |
| Organisation | Organised into rows and columns. | Stored in different formats and file types. |
| Schema | Usually follows a predefined schema. | Does not require a fixed relational schema. |
| Storage | Commonly stored in relational databases. | Commonly stored in object or file storage. |
| Searching | Easier to search using SQL queries. | May require specialised search or processing tools. |
| Analysis | Easier to analyse using traditional database tools. | May require additional processing techniques. |
| Examples | Employee records, bank details, and sales records. | Images, videos, audio, and PDF documents. |
| OCI Services | Autonomous Database, Base Database Service, MySQL HeatWave. | Object Storage, File Storage, Archive Storage. |

## 5. Real-Life Example

Consider an organisation that maintains employee information.

**Structured Data:**
- Employee ID
- Employee Name
- Department
- Salary
- Joining Date

This information can be stored in a relational database because it follows a predefined table structure.

**Unstructured Data:**
- Employee photographs
- Recorded interviews
- Training videos
- Scanned documents
- Audio recordings

These files can be stored in OCI Object Storage because they do not follow a fixed row-and-column format.

## 6. How OCI Handles Both Types of Data

An organisation can use multiple OCI services together to manage its data.

For example:

1. Employee information can be maintained in Oracle Autonomous Database.
2. Employee photographs and scanned documents can be uploaded to OCI Object Storage.
3. Shared files can be made available through OCI File Storage.
4. Older files that are rarely accessed can be moved to OCI Archive Storage.
5. Data Science services can be used to process and analyse suitable datasets.

## 7. Summary

- **Structured Data:** Information organised in a predefined format, generally using rows and columns. Example: Employee records and bank transactions.
- **Unstructured Data:** Information that does not follow a fixed tabular format. Example: Images, videos, audio files, and PDF documents.
- **OCI Structured Data Services:** Autonomous Database, Base Database Service, and MySQL HeatWave.
- **OCI Unstructured Data Services:** Object Storage, File Storage, and Archive Storage.

**Key Takeaway:** Structured data is organised and follows a defined format, whereas unstructured data does not follow a fixed tabular structure. OCI provides different cloud services to store and manage both categories efficiently.
